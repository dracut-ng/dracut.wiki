# Participate

Start by reading the [Home](https://github.com/dracutdevs/dracut/wiki).

See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md) for some instructions on how to get started.

# Modules
[Some general rules for writing modules](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md#writing-modules)

# Dependencies
Dependencies for the generated initramfs:
 * glibc or musl
 * shell (bash and/or dash), some features are only supported with bash
 * udev, forks of systemd's udev and related tools are unsupported
 * switch_root, mount, blkid, kmod
 
# Other wikis/docs
 * [Arch](https://wiki.archlinux.org/title/Dracut)
 * [Fedora](https://fedoraproject.org/wiki/Dracut)
 * [FedoraDebug](http://fedoraproject.org/wiki/How_to_debug_Dracut_problems)
 * [Gentoo](https://wiki.gentoo.org/wiki/Dracut)
 * [Wikipedia](https://en.wikipedia.org/wiki/Dracut_(software))
 * [DracutNotes](https://wwoods.fedorapeople.org/doc/dracut-notes.html)
 * [Repology](https://repology.org/project/dracut)

# Active committers
 * [johannbg](https://github.com/johannbg)
 * [haraldh](https://github.com/haraldh)
 * [Conan-Kudo](https://github.com/Conan-Kudo)

# Notable forks
 * [openSUSE](https://github.com/openSUSE/dracut)
 * [Debian](https://salsa.debian.org/debian/dracut)

# Projects with out-of-tree dracut modules
 * [brltty](https://github.com/brltty/brltty/tree/master/Initramfs/Dracut)
 * [fai](https://github.com/faiproject/fai/tree/master/lib/dracut/80fai-autodiscover)
 * [kiwi](https://github.com/OSInside/kiwi/tree/master/dracut/modules.d)
 * [dracut-sshd](https://github.com/gsauthof/dracut-sshd)
 * [dracut-crypt-ssh](https://github.com/dracut-crypt-ssh/dracut-crypt-ssh)
 * [openzfs](https://github.com/openzfs/zfs/tree/master/contrib/dracut)
 * [clevis](https://github.com/latchset/clevis/tree/master/src/luks/systemd/dracut)
 * [ignition](https://github.com/coreos/ignition/tree/main/dracut)
 * [stratisd](https://github.com/stratis-storage/stratisd/tree/master/dracut)
 * [tpm2-totp](https://github.com/tpm2-software/tpm2-totp/tree/master/dist/dracut)
 * [anaconda](https://github.com/rhinstaller/anaconda/tree/master/dracut)
 * [transactional-updates](https://github.com/openSUSE/transactional-update)
 * [afterburn](https://github.com/coreos/afterburn/tree/main/dracut/30afterburn)
 * [qubes-antievilmaid](https://github.com/QubesOS/qubes-antievilmaid/tree/master/90anti-evil-maid)
 * [dracut-encryptrootfs](https://github.com/Symantec/dracut-encryptrootfs)

# Other notable projects using dracut
 * [livecd-tools](https://github.com/livecd-tools/livecd-tools)
 * [lorax](https://github.com/weldr/lorax)
 * [mkosi](https://github.com/systemd/mkosi)

# Running tests with docker 

Current directory should be at your local dracut directory. The following command executes tests 04 and 01 inside a fedora container (yes, the 0 is significant).

`$ cd <DRACUT_SOURCE>`

`$ docker run -ti --rm --privileged -v /dev:/dev -v $PWD:/w ghcr.io/dracutdevs/fedora /w/tools/test-github.sh w "04,01"`

Containers from dracutdevs available for testing: arch, debian, fedora, opensuse (alphabetical and not priority order).

gentoo container image for testing is being worked on as https://github.com/dracutdevs/dracut/pull/1812 . For the time being you can run tests locally using the the docker.io/0gombi0/dracut:gentoo container image (tests "03" would pass).
