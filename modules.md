# local dracut modules

| Module               | Description                                                                        |
| -------------------- | ---------------------------------------------------------------------------------- |
| base                 | Base module with required utilities                                                |
| bash                 | Adds [bash](https://repology.org/project/bash) (bash is preferred interpreter if there more of them available)
| biosdevname          | Enables BIOS network device renaming                                               |
| btrfs                | Adds BTRFS support                                                                 |
| busybox              | Adds [busybox](https://repology.org/project/busybox/)
| caps                 | Supports dropping capabilities before init                                         |
| cms                  | Includes support for mounting z/VM CMS disks on s390                               |
| convertfs            |
| crypt                | Adds support for encrypted with LUKS filesystems and [cryptsetup](https://repology.org/project/cryptsetup)                                  |
| crypt-gpg            | Adds support [GPG](https://repology.org/project/gnupg) for crypto operations and SmartCards (may requires GPG keys)      |
| crypt-loop           | Adds support for encrypted loopback devices (symmetric key)                        |
| dash                 | Adds [dash](https://repology.org/project/dash-shell/)
| debug                | Enable debug features                                                              |
| dm                   | Adds support of device-mapper                                                      |
| dmraid               | Adds support for DMRAID arrays                                                     |
| dmsquash-live        | Includes support for SquashFS images                                               |
| dmsquash-live-autooverlay ||
| dmsquash-live-ntfs   | Includes support for SquashFS images located in NTFS filesystems                   |
| drm                  | Includes kernel modules that provides DRM support                                  |
| ecryptfs             | Adds ecryptfs filesystems support                                                  |
| fips                 | Enforces FIPS security standard regulations                                        |
| fs-lib               | Includes filesystem tools (including fsck.* and mount)                             |
| fstab-sys            | Arranges for arbitrary partitions to be mounted before rootfs                      |
| i18n                 | Includes keymaps, console fonts, etc.                                              |
| img-lib              | Includes various tools for decompressing images                                    |
| integrity            | Adds support for Extended Verification Module                                      |
| kernel-modules       | Includes and loads kernel modules for root filesystems and other boot-time devices |
| kernel-modules-extra | Includes and loads extra out-of-tree kernel modules                                |
| lvm                  | Supports LVM devices                                                               |
| lvmthinpool-monitor  | Monitor LVM thinpool service                                                       |
| masterkey            | Includes masterkey that can be used to decrypt other keys                          |
| mdraid               | Adds support for mdadm arrays                                                      |
| mksh                 | Adds [mksh](https://repology.org/project/mksh)
| modsign              | Adds signing kernel modules support                                                |
| multipath            | Adds support for multipath devices                                                 |
| nvdimm               | Adds support for non-volatile DIMM devices                                         |
| overlayfs ||
| ppcmac ||
| qemu ||
| lunmask                | Masks LUN devices to select only ones which required to boot                         |
| plymouth             | Includes boot splash support via plymouth                                          |
| pollcdrom            | Enables CD-ROM polling                                                             |
| rescue               | Includes various utilities for rescue mode (such as ping, ssh, vi, fsck.*)         |
| resume               | Allows initramfs to resume from low-power state                                    |
| rootfs-block         | Arranges for the block device containing the rootfs to be mounted                  |
| securityfs           | Arranges for the securityfs to be mounted early                                    |
| selinux              | Arranges for the selinux policy to be loaded                                       |
| shutdown             | Sets up hooks to run on shutdown                                                   |
| syslog               | Includes syslog capabilites to initramfs                                           |
| terminfo             | Includes a terminfo file                                                           |
| udev-rules           | Includes udev and some basic rules                                                 |
| uefi-lib             | Includes UEFI tools                                                                |
| usrmount             |
| virtfs               | Adds virtual filesystems (9p) support                                              |
| virtiofs             | Adds virtiofs filesystems support                                                  |
| warpclock            | Sets kernel's timezone and reset the system time if adjtime is set to LOCAL        |
| watchdog             | Includes watchdog devices management; works only if systemd not in use             |
| watchdog-modules     | Includes watchdog kernel modules to be loaded early in booting                     |

# network modules (with or without systemd in initramfs)

| Module                 | Description                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------ |
| cifs                   | Adds CIFS filesystem support                                                         |
| fcoe                   | Adds support for Fibre Channel over Ethernet (FCoE)                                  |
| fcoe-uefi              | Adds support for Fibre Channel over Ethernet (FCoE) in EFI mode                      |
| ifcfg                  | Includes /etc/sysconfig/network-scripts/* network scripts for network autogeneration |
| iscsi                  | Adds support for iSCSI devices                                                       |
| kernel-network-modules | Includes and loads kernel modules for network devices                                |
| livenet                | Fetch live updates for SquashFS images                                               |
| nbd                    | Adds support for network block device devices                                        |
| network                | Virtual module for network service providers                                         |
| network-legacy         | Includes legacy networking tools support                                             |
| nfs                    | Adds support for [NFS](https://repology.org/project/nfs-utils)                       |
| nvmf                   | Adds support for NVMe over Fabrics devices                                           |
| qemu-net               | Includes network kernel modules for QEMU environment                                 |
| ssh-client             | Includes [ssh and scp](https://repology.org/project/openssh) clients                                                         |
| url-lib                | Includes [curl](https://repology.org/project/curl) and SSL certs                                                          |

# systemd dependent modules

| Module                 | Description                                      |
| ---------------------- | ------------------------------------------------ |
| bluetooth              | Includes bluetooth devices support               |
| dbus                   | Virtual module for dbus-broker or dbus-daemon    |
| dbus-broker            |
| dbus-daemon            |
| dracut-systemd         |
| fido2                  |
| lvmmerge               | Merges lvm snapshots                             |
| memstrack              | Includes memstrack for memory usage monitoring   |
| pcsc                   | Adds support for PCSC Smart cards                |
| pkcs11                 | Includes PKCS#11 libraries                       |
| rngd                   | Starts random generator serive on early boot     |
| squash                 | Builds SquashFS initramfs                        |
| systemd                | Adds systemd as early init initialization system |
| systemd-ac-power       |
| systemd-ask-password   |
| systemd-coredump       |
| systemd-creds          |
| systemd-hostnamed      |
| systemd-initrd         |
| systemd-integritysetup |
| systemd-journald       |
| systemd-ldconfig       |
| systemd-modules-load   |
| systemd-pcrphase       |
| systemd-portabled      |
| systemd-pstore         |
| systemd-repart         |
| systemd-resolved       |
| systemd-sysctl         |
| systemd-sysext         |
| systemd-sysusers       |
| systemd-timedated      |
| systemd-timesyncd      |
| systemd-tmpfiles       |
| systemd-udevd          |
| systemd-veritysetup    |
| tpm2-tss               | Adds support for TPM2 devices                    |

# systemd dependent network modules

| Module                     | Description                                      |
| -------------------------- | ------------------------------------------------ |
| systemd-network-management | Adds network management for systemd              |
| systemd-networkd           |
| connman                | Adds [connman](https://repology.org/project/connman)
| network-manager        | Adds [NetworkManager](https://repology.org/project/networkmanager)

# modules for s390(x) 

| Module     | Description |
| ---------- | ----------- |
| cio_ignore |
| cms        |
| dasd       |
| dasd_mod   |
| dasd_rules |
| dcssblk    |
| qeth_rules |
| zfcp       | networking
| zfcp_rules |
| zipl       |
| znet       | networking

# test dracut modules

| Module                     | Description                                      |
| -------------------------- | ------------------------------------------------ |
| test |               |
| test-makeroot                |
| test-root        |

