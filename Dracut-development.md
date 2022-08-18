# Participate

Start by reading the [Home](https://github.com/dracutdevs/dracut/wiki).

See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md) for some instructions on how to get started.

# Modules
[Some general rules for writing modules](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md#writing-modules)

Module naming conventions
 * "-lib" for library modules
 * "systemd-" for modules dependent on the "systemd" module (except dracut-systemd). lvmmerge does not follow this convention
 * _rules" - for udev rules 

# Dependencies
Dependencies for the generated initramfs:
 * shell (bash, dash, mksh) - some features are only supported with bash
 * glibc or musl
 * udevadm - some features are only supported with systemd-udevd 
 * switch_root, mount, blkid, kmod
 * systemd is optional

# Distro wikis/docs
 * [Arch](https://wiki.archlinux.org/title/Dracut)
 * [Fedora](https://fedoraproject.org/wiki/Dracut)
 * [Gentoo](https://wiki.gentoo.org/wiki/Dracut)

# Running tests with docker 

Current directory should be at your local dracut directory. The following command executes tests 04 and 01 inside a fedora container (yes, the 0 is significant).

`docker run -ti --rm --privileged -v /dev:/dev -v $PWD:/w ghcr.io/dracutdevs/fedora /w/tools/test-github.sh w "04,01"`

Containers from dracutdevs available for testing: arch, debian, fedora, opensuse (alphabetical and not priority order).

gentoo container image for testing is being worked on as https://github.com/dracutdevs/dracut/pull/1812 . For the time being you can run tests locally using the the docker.io/0gombi0/dracut:gentoo container image (tests "03" would pass).
