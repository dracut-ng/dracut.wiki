Welcome to the dracut-ng wiki! Dracut-NG is an event driven initramfs infrastructure.

# Dracut

### [DOCUMENTATION](https://dracut-ng.github.io/)

The dracut (the tool) is used to create an initramfs image by copying tools and files from an installed system and combining it with the dracut framework, usually found in /usr/lib/dracut/modules.d.

Unlike existing initramfs's, dracut's framework attempts at having as little as possible hard-coded into the initramfs as possible. 

The initramfs has (basically) one purpose in life -- getting the rootfs mounted so that we can transition to the real rootfs. 

This is all driven off of device availability. 

Therefore, instead of scripts hard-coded to do various things, dracut's initramfs depends on udev to create symbolic links to device nodes and then when the rootfs's device node appears, it is mounted and root is switched to it. 

This helps to keep the time required in the initramfs as little as possible so that things like a 5 second boot aren't made impossible as a result of the very existence of an initramfs.

Most of the initramfs generation functionality in dracut is provided by a bunch of generator modules that are sourced by the main dracut tool to install specific functionality into the initramfs. 

They live in the modules subdirectory, and use functionality provided by dracut-functions to do their work. 

Start by reading the [README](https://github.com/dracut-ng/dracut-ng/blob/main/README.md).

See the [News](https://github.com/dracut-ng/dracut-ng/blob/main/NEWS.md) for information about changes in the releases.

# Communication
[Discussions](https://github.com/dracut-ng/dracut-ng/discussions)

[Chat (Matrix)](https://matrix.to/#/#dracut-ng:matrix.org)

# Development
[Repository](https://github.com/dracut-ng/dracut-ng.git)

[Download](https://github.com/dracut-ng/dracut-ng/releases)

# Participate

Start by reading the [Home](https://github.com/dracut-ng/dracut-ng/wiki).

See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracut-ng/dracut-ng/blob/main/docs/HACKING.md) for some instructions on how to get started.

If you need help with your PR and move this project forward, here are the people you can contact:

Admins: [Laszlo Gombos](https://github.com/LaszloGombos), [Neal Gompa](https://github.com/Conan-Kudo)
nt)

