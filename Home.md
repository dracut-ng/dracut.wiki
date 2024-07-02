Welcome to the dracut-ng wiki! Dracut-NG is an event driven initramfs infrastructure.

# Dracut

### [[Documentaion](https://dracut-ng.github.io/dracut.html)
### [INTRODUCTION](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.asc)
### [USAGE](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.usage.asc)
### [DRACUT(8)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.8.asc)
### [DRACUT.CONF(5)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.conf.5.asc)
### [DRACUT.CMDLINE(7)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.cmdline.7.asc)
### [LSINITRD(1)](https://github.com/dracut-ng/dracut-ng/blob/main/man/lsinitrd.1.asc)
### [DRACUT.MODULES(7)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.modules.7.asc)
### [DRACUT.BOOTUP(7)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut.bootup.7.asc)
### [DRACUT-CATIMAGES(8)](https://github.com/dracut-ng/dracut-ng/blob/main/man/dracut-catimages.8.asc)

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

# Origin and history

dracut ( pronounced: /ˈdreɪkət/ ) was the initial brainchild born out of late night scheme of Farce Majeure, [Jeremy Katz](https://github.com/katzj) and [Dave Jones](https://lwn.net/Articles/317874/) who also did the initial implementation until [Harald Hoyer](https://github.com/haraldh) took it under his care in [2009](https://github.com/dracut-ng/dracut-ng/commit/65381749c8ed7afb60bc75a4e3e28ee534fbc56b) and continued its development from there [on](https://github.com/dracut-ng/dracut-ng/commit/9371dcaba3c58377428eee44bd702fae7b2ab20e).

The project [started](https://github.com/dracut-ng/dracut-ng/commit/ec9315e56222d38fdbfca5f8e47f05c156ce4927) and [announced](https://lkml.org/lkml/2008/12/17/318) in 2008.

Some people inside Red Hat started to name their projects after cities and villages around the developer headquarters of Red Hat in Westford, Massachusetts.

So, dracut is named after the town [Dracut](https://www.google.com/maps/place/Dracut,+MA,+USA), similar to [Wayland](https://www.google.com/maps/place/Wayland,+MA,+USA) and [Weston](https://www.google.com/maps/place/Weston,+MA,+USA).

According to [Wikipedia](http://en.wikipedia.org/wiki/Dracut,_Massachusetts), dracut it is pronounced: /ˈdreɪkət/

# Communication
[Discussions](https://github.com/dracut-ng/dracut-ng/discussions)

[Chat (Matrix)](https://matrix.to/#/#dracut-ng:matrix.org)

# Presentations
[Plumbers 2009 slides](https://blog.linuxplumbersconf.org/2009/slides/Harald-Hoyer-dracut.pdf)

[Talk at FOSDEM 2010](http://laotzu.ftp.acc.umu.se/pub/debian-meetings/2010/fosdem10/high/Dracut_a_generic_modular_initramfs_generation_tool.ogv)

# Development
[Hacking](https://github.com/dracut-ng/dracut-ng/blob/main/docs/HACKING.md)

[Repository](https://github.com/dracut-ng/dracut-ng.git)

[Download](https://github.com/dracut-ng/dracut-ng/releases)

[Development wiki](https://github.com/dracut-ng/dracut-ng/wiki/Dracut-development)

