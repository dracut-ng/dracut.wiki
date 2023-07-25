# Local modules

| Module       | Description     |
|--------------|-----------|
| bash |
| dash |
| mksh |
| warpclock | Sets kernel's timezone and reset the system time if adjtime is set to LOCAL
| fips | Enforces FIPS security standard regulations
| caps | Supports dropping capabilities before init
| modsign | Adds signing kernel modules support
| rescue | Includes various utilities for rescue mode (such as ping, ssh, vi, fsck.*)
| watchdog-modules | Includes watchdog kernel modules to be loaded early in booting
| watchdog | Includes watchdog devices management; works only if systemd not in use
| busybox |
| dbus-broker |
| dbus-daemon |
| rngd | Starts random generator serive on early boot
| dbus | Virtual module for dbus-broker or dbus-daemon
| i18n | Includes keymaps, console fonts, etc.
| convertfs |
| drm | Includes kernel modules that provides DRM support
| plymouth | Includes boot splash support via plymouth
| bluetooth | Includes bluetooth devices support
| cms | Includes support for mounting z/VM CMS disks
| lvmmerge | Merges lvm snapshots
| lvmthinpool-monitor | Monitor LVM thinpool service
| btrfs | Adds BTRFS support
| crypt | Adds support for encrypted with LUKS filesystems
| dm | Adds support of device-mapper
| dmraid | Adds support for DMRAID arrays
| dmsquash-live-ntfs | Includes support for SquashFS images located in NTFS filesystems
| dmsquash-live | Includes support for SquashFS images
| kernel-modules-extra | Includes and loads extra out-of-tree kernel modules
| kernel-modules | Includes and loads kernel modules for root filesystems and other boot-time devices
| lvm | Supports LVM devices
| mdraid | Adds support for mdadm arrays
| multipath | Adds support for multipath devices
| nvdimm | Adds support for non-volatile DIMM devices
| crypt-gpg | Adds support GPG for crypto operations and SmartCards (may requires GPG keys)
| crypt-loop | Adds support for encrypted loopback devices (symmetric key)
| pcsc | Adds support for PCSC Smart cards
| pkcs11 | Includes PKCS#11 libraries
| tpm2-tss | Adds support for TPM2 devices
| debug | Enable debug features
| fstab-sys | Arranges for arbitrary partitions to be mounted before rootfs.
| resume | Allows initramfs to resume from low-power state
| rootfs-block | Arranges for the block device containing the rootfs to be mounted
| terminfo | Includes a terminfo file
| udev-rules | Includes udev and some basic rules
| virtfs | Adds virtual filesystems (9p) support
| virtiofs | Adds virtiofs filesystems support
| securityfs | Arranges for the securityfs to be mounted early
| biosdevname | Enables BIOS network device renaming.
| masterkey | Includes masterkey that can be used to decrypt other keys
| ecryptfs | Adds ecryptfs filesystems support
| integrity | Adds support for Extended Verification Module
| pollcdrom | Enables CD-ROM polling
| selinux | Arranges for the selinux policy to be loaded
| syslog | Includes syslog capabilites to initramfs
| usrmount |
| base | Base module with required utilities
| fs-lib | Includes filesystem tools (including fsck.* and mount)
| img-lib | Includes various tools for decompressing images
| memstrack | Includes memstrack for memory usage monitoring
| shutdown | Sets up hooks to run on shutdown
| squash | Builds SquashFS initramfs
| uefi-lib | Includes UEFI tools


# Network modules

| Module       | Description     |
|--------------|-----------|
| connman |
| network-legacy | Includes legacy networking tools support
| network-manager |
| network | Virtual module for network service providers
| ifcfg | Includes /etc/sysconfig/network-scripts/* network scripts for network autogeneration
| url-lib | Includes curl and SSL certs.
| kernel-modules-network | Includes and loads kernel modules for network devices
| livenet | Fetch live updates for SquashFS images
| qemu-net | Includes network kernel modules for QEMU environment
| cifs | Adds CIFS filesystem support
| fcoe-uefi | Adds support for Fibre Channel over Ethernet (FCoE) in EFI mode
| fcoe | Adds support for Fibre Channel over Ethernet (FCoE)
| iscsi | Adds support for iSCSI devices
| lunmask | Masks LUN devices to select only ones which required to boot
| nbd | Adds support for network block device devices
| nfs | Adds support for NFS
| nvmef | Adds support for NVMe over Fabrics devices
| ssh-client | Includes ssh and scp clients

# Systemd modules

| Module       | Description     |
|--------------|-----------|
| dracut-systemd
| systemd | Adds systemd as early init initialization system
| systemd-ac-power
| systemd-ask-password
| systemd-coredump
| systemd-creds
| systemd-hostnamed
| systemd-initrd
| systemd-integritysetup
| systemd-journald
| systemd-ldconfig
| systemd-modules-load
| systemd-networkd
| systemd-network-management | Adds network management for systemd
| systemd-pcrphase
| systemd-portabled
| systemd-pstore
| systemd-repart
| systemd-resolved
| systemd-sysctl
| systemd-sysext
| systemd-sysusers
| systemd-timedated
| systemd-timesyncd
| systemd-tmpfiles
| systemd-udevd
| systemd-veritysetup