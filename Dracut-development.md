# Participate

Start by reading the [Home](https://github.com/dracut-ng/dracut-ng/wiki).

See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracut-ng/dracut-ng/blob/main/docs/HACKING.md) for some instructions on how to get started.

If you need help with your PR and move this project forward, here are the people you can contact:

Admins: [Laszlo Gombos](https://github.com/LaszloGombos), [Neal Gompa](https://github.com/Conan-Kudo)

# Modules
[Some general rules for writing modules](https://github.com/dracut-ng/dracut-ng/blob/main/docs/HACKING.md#writing-modules)

# Compatibility

Expect compatibility preserved for
 - [documented](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.8.asc) dracut command line options
 - [documented](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.cmdline.7.asc) kernel command line options
 - [documented](https://github.com/dracut-ng/dracut-ng/wiki/modules) dracut module names
 - [documented](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.modules.7.asc) dracut module interface

Do not expect compatibility preserved for
 - undocumented filenames and function names for dracut module implementations
 - very old dependent binary versions (including udev and systemd)

Changes impacting compatibility are explained in commit messages and in [NEWS.md](https://github.com/dracut-ng/dracut-ng/blob/main/NEWS.md). When possible dracut will follow a depreciation process, whereby for one releases (and one releases only) dracut will preserve compatibility to allow for migration.

The compatibility promise is primary towards end users and not towards Linux distributions packaging dracut. Distribution packaging will need changes time-to-time between dracut releases (e.g. as files gets added and removed).

# Reviews
How to give feedback and review distribution specific changes ?

Most people using Dracut has some sort of preference or biast towards a specific Linux distribution. It is common for a contributor to only test a PR on one Linux distribution and not consider other distributions.

**Reviewers and maintainers are expected to challenge PR's that are not distribution agonistic.** Expect longer discussions on those PRs. This however does not mean that distribution specific PRs are automatically rejected. The project has a long history of maintaining modules for specific [distributions](https://github.com/dracut-ng/dracut-ng/tree/main/modules.d/45ifcfg), [architectures](https://github.com/dracut-ng/dracut-ng/blob/main/modules.d/95znet/module-setup.sh#L6), [package managers](https://github.com/dracut-ng/dracut-ng/blob/main/modules.d/80cms/module-setup.sh#L31) and [HW configurations](https://github.com/dracut-ng/dracut-ng/blob/main/modules.d/90ppcmac/module-setup.sh#L3).

Do
 - **Consider the benefit of the PR** even if the PR is distribution specific ! Would the PR lead to a lot more people using Dracut/dracut module or the PR just benefits a handful of people? Remind yourself during the review that **more Dracut users will lead to eventually more Dracut testing and more Dracut PRs and higher quality software for _all_ Linux distributions** - including *your* preferred distribution. This happens more often than you think and it tends to be underestimated during reviews.

 - **Consider the cost of the PR**. Is the PR in an isolated dracut module that can be simply removed later if maintenance is a problem or the PR is adding changes in core components all over the place that is not easy to remove later ? Is the code from the PR covered by tests that would significantly reduce the maintenance cost ? Can the PR changed in a way that reduces cost even if it stays distribution specific ? 


Don't
- No need to guess or assume things that are outside of the scope of a given PR under review. The job is not to predict the future beyond the next release. Consider if the PR would be useful for the current release or not.
Comments like "If we allow this PR, that when will we stop including similar PRs" or "we do not want this PR because of some future plans that are not yet agreed by the project" are not specific and confusing and just invites further comments that are not in scope for the PR. **We have a process where we consider each PR review in isolation.** If the PR improves code that is currently in the upstream tree, it should be strongly considered. 

- Do not consider if the PR is useful for you personally or not. Spend time understand the benefit and the cost. You are reviewing a PR that somebody spend time to prepare for the project that is over 10 years old used by millions of users with thousands of commits from about 300 contributors. **Try to make a decision based on data and not based on emotions.** If you need more data, just ask.

# Dependencies
Dependencies for the generated initramfs:
 * glibc or musl
 * shell (bash and/or dash). Some features are only supported with bash.
 * udev. Forks of systemd's udev and related tools are unsupported.
 * switch_root, mount, blkid, kmod 

# Minimal versions of notable dependencies in test containers
 * udev, systemd - v252
 * linux-kernel - v6.1
 * bash - v5.1
 * glibc - v2.36
 * musl - 1.2.5
 * eudev - 3.2.14
 * busybox - 1.34
 * qemu - 7.2

# Max versions of notable dependencies in test containers
 * udev, systemd, ukify - v256
 * linux-kernel - v6.9
 * bash - v5.2
 * glibc - v2.39

# Running tests with docker

This is how you can have CI environment locally. Current directory should be at your local dracut directory. The following command executes tests 04 and 01 inside a fedora container (yes, the 0 is significant).

`$ cd <DRACUT_SOURCE>`

`$ docker run -ti --rm --privileged -v /dev:/dev -v $PWD:/w ghcr.io/dracut-ng/fedora /w/tools/test-github.sh w "04,01"`

# Github Manual tests
https://github.com/dracut-ng/dracut-ng/actions/workflows/manualtest.yml

# Test containers 
 * arch (rolling) - newest version of systemd, systemd-networkd
 * debian (v12) - arm64 and amd64, deb packages, oldest versions of software
 * fedora (v40) - arm64 and amd64, NetworkManager 
 * gentoo (rolling) - systemd-networkd (intentionally no NetworkManager)
 * opensuse (rolling) - network-legacy and NetworkManager
 * ubuntu (v24.04) - deb packages, usually newer than Debian, NetworkManager and systemd-networkd both installed
 * alpine (v3.20) - musl, openrc, eudev
 * void (rolling) - runit, eudev 
