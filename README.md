# packer-unattended_distrib_files

Answer files of the automatic installations: preseed (Debian), kickstart (Oracle Linux, Red Hat, Rocky Linux),
autoinstall (Ubuntu) and autounattend (Windows).

These files are templates: Packer gives them their variables. They are made for
[packer-vsphere_template](https://github.com/lotusnoir/packer-vsphere_template) and
[packer-proxmox_template](https://github.com/lotusnoir/packer-proxmox_template), which send all the variables used by the Linux files.
They only install a minimal system that Packer can reach: the rest is the job of the provisioning.

The files and these two modules must be updated together: a template which uses a variable that the module does not send stops with an error.

## Choose a file

| System | Firmware | File | ISO |
| --- | --- | --- | --- |
| Debian 11, 12, 13 | BIOS, EFI | `linux/debian/preseed.pkrtpl` | netinst, or the DVD with `internet_install = false` |
| Ubuntu | BIOS, EFI | `linux/ubuntu/user-data.pkrtpl` and `linux/ubuntu/meta-data` | live-server |
| Rocky Linux 9, 10 | BIOS, EFI | `linux/rocky/ks.pkrtpl` | boot |
| Oracle Linux 8, 9, 10 | BIOS, EFI | `linux/oraclelinux/ks.pkrtpl` | boot |
| Red Hat 8, 9, 10 | BIOS, EFI | `linux/redhat/ks.pkrtpl` | DVD |
| Windows Server 2019 | BIOS | `windows/server2019/autounattend.pkrtpl` (vSphere), `autounattend_proxmox.pkrtpl` | |
| Windows Server 2025 | BIOS | `windows/server2025/autounattend_vsphere.pkrtpl`, `autounattend_proxmox.pkrtpl` | |
| Windows Server 2025 | EFI | `windows/server2025/autounattend_vsphere_efi.pkrtpl` | |

## Variables

| Variable | Debian | Ubuntu | Kickstart | Windows |
| --- | --- | --- | --- | --- |
| `net_ip`, `net_netmask`, `net_gateway`, `net_dns` | yes | no: `ip=` in the boot command | yes | yes, the netmask of 2019 is always 255.255.255.240 |
| `root_password` | yes | no: root is locked | yes | no |
| `ssh_username`, `ssh_password` | yes | yes, the password is a hash | yes | no: `winrm_username`, `winrm_password` |
| `http_proxy` | yes | yes | yes | no |
| `internet_install` | yes | no | yes | no |
| `timezone`, `locales`, `keyboard_layout` | yes | yes | yes | no: `windows_language`, `windows_input_language` (2025) |
| `disk_name` | no: chosen by the installer | yes | yes, except in BIOS for Oracle Linux 8, 9 and Red Hat: every disk is erased | no |
| `disk_swap_size` (MB) | yes | yes | yes | no |
| `disk_boot_size` (MB) | no: 746 | yes | yes | no |
| `filesystem_type` | yes | no: ext4 | no: ext4 in BIOS, xfs in EFI (`/boot` is always ext4) | no |
| `major_version` | yes | no | yes, always set it: `8`, `9` or `10` | no |
| `kernel_uek` | no | no | Oracle Linux: `true` for the Oracle kernel (UEK), `false` by default | no |
| `firmware` (`bios`, `efi` or `efi-secure`) | yes: partitions | yes | yes: partitions | no: one file for each |
| `vm_name` | no | yes | no | no |
| `windows_edition` | | | | 2025 |
| `driver_version`, `drive_letter` | | | | 2025 on Proxmox, for the virtio drivers (2019 always reads `D:\2k19`) |

`disk_name` is the name seen by the installer: `sda` on vSphere (pvscsi) and with the scsi disks of Proxmox, `vda` with virtio.

## Use cases

### Give the answer file: on a CD or over HTTP

On a CD, the VM does not need to reach the computer which runs Packer, and no port has to be opened.
Over HTTP, the network must work before the answer file is read: without DHCP, the address is also in the boot command.

With `packer-vsphere_template`:

    # CD
    cd_label                 = "supportfiles"
    cd_content_filename      = "ks10.cfg"
    cd_content_filename_path = "../packer-unattended_distrib_files/linux/rocky/ks.pkrtpl"

    # HTTP
    http_content_filename      = "ks10.cfg"
    http_content_filename_path = "../packer-unattended_distrib_files/linux/rocky/ks.pkrtpl"

With `packer-proxmox_template`:

    # CD
    unattended_content = {
      "ks10.cfg" = { template = "../packer-unattended_distrib_files/linux/rocky/ks.pkrtpl" }
    }

    # HTTP
    http_content = {
      "/ks10.cfg" = { template = "../packer-unattended_distrib_files/linux/rocky/ks.pkrtpl" }
    }

The examples below use the variables of `packer-vsphere_template`.

### Static address or DHCP

Static:

    net_ip      = "10.4.255.3"
    net_netmask = "255.255.255.240"
    net_gateway = "10.4.255.1"
    net_dns     = "10.1.80.155"

DHCP: do not set these variables. This is not tested on Windows.

For Debian the four values are needed, otherwise the installer uses DHCP. `packer-proxmox_template` has default values for
`net_netmask` (255.255.255.0) and `net_dns` (8.8.8.8): give yours with `net_ip`.

Several DNS servers are separated by commas: `net_dns = "10.1.80.155,10.1.80.156"`, except for Windows.

### Install from the Internet, or only from the ISO

    internet_install = true   # default: a small boot or netinst ISO is enough
    http_proxy       = "http://10.1.80.5:80"

    internet_install = false  # a DVD ISO is needed, nothing is downloaded

- Debian: `open-vm-tools` is not on the first DVD of Debian 12 and 13, so it is not installed in this mode. vSphere then does not know
  the address of the VM and cannot stop its system: set `ssh_host` to the value of `net_ip`, `disable_ip_wait = true` and
  `shutdown_command = "sudo -n poweroff"`, as in
  [debian12_cdrom.pkrvars.hcl](https://github.com/lotusnoir/packer-vsphere_template/blob/main/exemples/debian12_cdrom.pkrvars.hcl).
- Rocky Linux and Oracle Linux: the proxy must accept `download.rockylinux.org` or `yum.oracle.com` for the address of the VM (`net_ip`).
- Red Hat: the packages of the Internet need a subscription, use a DVD.
- Ubuntu: the ISO has everything, this variable is not used.

## Debian

### Preseed on a CD

The installer does not mount this CD by itself: the boot command does it, with the label of the CD.

    cd_label                 = "preseed"
    cd_content_filename      = "preseed.cfg"
    cd_content_filename_path = "../packer-unattended_distrib_files/linux/debian/preseed.pkrtpl"

BIOS (isolinux):

    boot_command = [
      "<esc><wait>",
      "auto ",
      "preseed/early_command=\"until mount -t iso9660 /dev/disk/by-label/preseed /media; do sleep 1; done\" preseed/file=/media/preseed.cfg",
      "<enter>"
    ]

EFI (grub):

    boot_command = [
      "c<wait>",
      "linux /install.amd/vmlinuz auto=true priority=critical vga=788 ",
      "preseed/early_command=\"until mount -t iso9660 /dev/disk/by-label/preseed /media; do sleep 1; done\" preseed/file=/media/preseed.cfg ",
      "--- quiet<enter><wait>",
      "initrd /install.amd/initrd.gz<enter><wait>",
      "boot<enter>"
    ]

The preseed then removes this CD drive from the installer: apt would stop on a CD without packages.

### Preseed over HTTP

    http_content_filename      = "preseed.cfg"
    http_content_filename_path = "../packer-unattended_distrib_files/linux/debian/preseed.pkrtpl"

BIOS (isolinux), with a static address:

    boot_command = [
      "<esc><wait>",
      "auto <wait>",
      "netcfg/disable_autoconfig=true ",
      "netcfg/use_autoconfig=false ",
      "netcfg/get_ipaddress=10.4.255.3 ",
      "netcfg/get_netmask=255.255.255.240 ",
      "netcfg/get_gateway=10.4.255.1 ",
      "netcfg/get_nameservers=10.1.80.155 ",
      "netcfg/confirm_static=true <wait>",
      "url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/preseed.cfg <wait>",
      "<enter><wait>"
    ]

When the four `net_*` variables are set, they replace the values of the boot command once the preseed is read: give the same ones.

### Without any mirror, from the DVD

The same preseed and boot commands as above, with:

    iso_url          = "https://cdimage.debian.org/debian-cd/current/amd64/iso-dvd/debian-13.8.0-amd64-DVD-1.iso"
    internet_install = false

It replaces `preseed_standalone.pkrtpl`, which is removed.

## Ubuntu

The CD must have the label `cidata`, and a `meta-data` file, even empty:

    cd_label                 = "cidata"
    cd_content_filename      = "user-data"
    cd_content_filename_path = "../packer-unattended_distrib_files/linux/ubuntu/user-data.pkrtpl"
    cd_content_extra         = { "/meta-data" = "" }

    boot_command = [
      "c<wait>",
      "linux /casper/vmlinuz autoinstall ip=10.4.255.3::10.4.255.1:255.255.255.240::::10.1.80.155 ds=nocloud ---<enter><wait>",
      "initrd /casper/initrd<enter><wait5>",
      "boot<enter>"
    ]

- Remove `ip=...` to use DHCP: the network of the installed system is the one of the installer, `net_*` are not used.
- With `packer-proxmox_template`, set `unattended_label = "cidata"`.
- Over HTTP, serve the same two files and replace `ds=nocloud` with `ds=\"nocloud;s=http://{{ .HTTPIP }}:{{ .HTTPPort }}/\"`.
- The answer file must be named `user-data`: the modules then replace `ssh_password` with its hash.

## Oracle Linux, Rocky Linux, Red Hat

Each distribution has one file for all its versions. It follows two variables, plus a third one for Oracle Linux:

    major_version = "10"   # always set it: the default value of the module is not the version of your ISO
    firmware      = "efi"  # partitions; packer-proxmox_template finds it with vm_bios
    kernel_uek    = true   # Oracle Linux only, false by default

The installer finds the kickstart by itself on the CD, with `inst.ks=cdrom:/<file>`.

If the installation fails, the installer stops and its error stays on the console of the VM. Packer waits until its timeout, then deletes the VM.

EFI, and BIOS since the version 10 (grub):

    boot_command = [
      "e<wait>",
      "<down><down><end>",
      " inst.ks=cdrom:/ks10.cfg inst.text",
      "<f10>"
    ]

BIOS, versions 8 and 9 (isolinux):

    boot_command = ["<tab> inst.text inst.ks=cdrom:/ks9.cfg <enter><wait>"]

Over HTTP without DHCP, the address is needed in the boot command (`ip=<ip>::<gateway>:<netmask>:<name>:<interface>:none`):

    boot_command = ["<tab> ip=10.4.255.4::10.4.255.1:255.255.255.240:ora9:ens192:none nameserver=10.1.80.155 inst.text inst.ks=http://{{ .HTTPIP }}:{{ .HTTPPort }}/ks9.cfg<enter>"]

## Windows

vSphere, with the answer file and the scripts on a floppy disk (`a:`), and the ISO of the VMware tools:

    iso_paths                    = ["[] /vmimages/tools-isoimages/windows.iso"]
    floppy_content_filename      = "autounattend.xml"
    floppy_content_filename_path = "../packer-unattended_distrib_files/windows/server2025/autounattend_vsphere.pkrtpl"
    floppy_files = [
      "../packer-unattended_distrib_files/windows/scripts/Enable-Winrm.ps1",
      "../packer-unattended_distrib_files/windows/scripts/vmtools.ps1"
    ]
    boot_command = ["<spacebar>"]
    communicator = "winrm"

    winrm_username         = "Administrator" # name of the existing account: Administrateur on a French ISO
    winrm_password         = "strongpass"
    windows_edition        = "Windows Server 2025 SERVERSTANDARD"
    windows_language       = "en-US"
    windows_input_language = "fr-FR"

Proxmox: the installer needs the ISO of the virtio drivers. `packer-proxmox_template` does not send the Windows variables by itself,
they are given with the file:

    communicator   = "winrm"
    winrm_username = "Administrator"
    winrm_password = "strongpass"
    unattended_content = {
      "autounattend.xml" = {
        template = "../packer-unattended_distrib_files/windows/server2025/autounattend_proxmox.pkrtpl"
        vars = {
          drive_letter           = "E"    # drive of the virtio ISO
          driver_version         = "2k25" # folder of the drivers on this ISO
          windows_edition        = "Windows Server 2025 SERVERSTANDARD"
          windows_language       = "en-US"
          windows_input_language = "fr-FR"
        }
      }
    }

The timezone is always `Romance Standard Time` (Paris).

## Use your own file or your own variables

The path of the template is free: copy a file, change it, and give its path. To add a variable to it:

    # packer-vsphere_template
    answer_file_variables_extra = { ntp_server = "10.0.0.1" }

    # packer-proxmox_template, for each file
    http_content = {
      "/ks.cfg" = { template = "my-ks.pkrtpl", vars = { ntp_server = "10.0.0.1" } }
    }

These values also replace the ones of the module which have the same name.

In a template, `${name}` is replaced by Packer: write `$${name}` for a variable of the shell.

## Tests

`packer-vsphere_template` and `packer-proxmox_template` have Molecule scenarios which install Debian 13 and Rocky Linux 10 in QEMU with
the files of this repository, cloned next to them. Run them after a change here:

    cd ../packer-vsphere_template
    molecule test -s debian13_install
    molecule test -s rocky10_install
