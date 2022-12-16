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
 
# Other wikis/docs
 * [Arch](https://wiki.archlinux.org/title/Dracut)
 * [Fedora](https://fedoraproject.org/wiki/Dracut)
 * [FedoraDebug](http://fedoraproject.org/wiki/How_to_debug_Dracut_problems)
 * [Gentoo](https://wiki.gentoo.org/wiki/Dracut)
 * [Wikipedia](https://en.wikipedia.org/wiki/Dracut_(software))
 * [DracutNotes](https://wwoods.fedorapeople.org/doc/dracut-notes.html)
 * [Repology](https://repology.org/project/dracut)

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
 * [Fedora CoreOS](https://github.com/coreos/fedora-coreos-config/tree/testing-devel/overlay.d/05core/usr/lib/dracut/modules.d)
 * [dracut-iguana](https://github.com/aaannz/dracut-iguana)
 * [mkinitcpio-ykfde](https://github.com/eworm-de/mkinitcpio-ykfde/tree/master/dracut)
 * [dracut-ntfsloop](https://github.com/genosse-einhorn/dracut-ntfsloop)
 * [constellation](https://github.com/edgelesssys/constellation/tree/main/image/mkosi.skeleton/usr/lib/dracut/modules.d)
 * [iguana](https://github.com/openSUSE/iguana/tree/main/dracut-iguana)
 * [kairos-io](https://github.com/kairos-io/packages/tree/main/packages/system/dracut/immutable-rootfs/30cos-immutable-rootfs)
 * [KaOS](https://github.com/KaOSx/core/blob/master/dracut)

# OSS search
 * [dracut on Github](https://github.com/topics/dracut)
 * [dracut-module on Github](https://github.com/topics/dracut-module)

# Other notable projects using dracut
 * [livecd-tools](https://github.com/livecd-tools/livecd-tools)
 * [lorax](https://github.com/weldr/lorax)
 * [mkosi](https://github.com/systemd/mkosi)
 * [rear](https://github.com/rear/rear)
 * [calamares](https://github.com/calamares/calamares)
 * [voidvault](https://github.com/atweiden/voidvault)

# Running tests with docker 

Current directory should be at your local dracut directory. The following command executes tests 04 and 01 inside a fedora container (yes, the 0 is significant).

`$ cd <DRACUT_SOURCE>`

`$ docker run -ti --rm --privileged -v /dev:/dev -v $PWD:/w ghcr.io/dracutdevs/fedora /w/tools/test-github.sh w "04,01"`

Containers from dracutdevs available for testing: arch, debian, fedora, gentoo, opensuse (alphabetical and not priority order).

Tests "03" should pass on all of the containers.

Tests that are NOT included in the integration test suite (CI): "50 51 60 61 (runs a long time)". Skipped tests: "62 63 99".

# Github Manual tests
https://github.com/dracutdevs/dracut/actions/workflows/manualtest.yml
