# Participate

Start by reading the [Home](https://github.com/dracutdevs/dracut/wiki).

See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md) for some instructions on how to get started.

# Modules
[Some general rules for writing modules](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md#writing-modules)

# Dependencies
Dependencies for the generated initramfs:
 * glibc or musl
 * shell (bash and/or dash). Some features are only supported with bash.
 * udev. Forks of systemd's udev and related tools are unsupported.
 * switch_root, mount, blkid, kmod 

# Running tests with docker 

Current directory should be at your local dracut directory. The following command executes tests 04 and 01 inside a fedora container (yes, the 0 is significant).

`$ cd <DRACUT_SOURCE>`

`$ docker run -ti --rm --privileged -v /dev:/dev -v $PWD:/w ghcr.io/dracutdevs/gentoo /w/tools/test-github.sh w "01,03,11,15,16,62,98"`

# Test containers 
 * arch - upstream regressions (e.g. systemd) usually show up here first
 * debian - deb packages
 * fedora - most complete (e.g. systemd-networkd is only installed here, some tests only run on this) 
 * gentoo - musl, openrc
 * opensuse 

# Github Manual tests
https://github.com/dracutdevs/dracut/actions/workflows/manualtest.yml
