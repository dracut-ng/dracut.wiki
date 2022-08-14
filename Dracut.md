'''dracut''' is an event driven initramfs infrastructure. <tt>dracut</tt> (the tool) is used to create an initramfs image by copying tools and files from an installed system and combining it with the dracut framework, usually found in <tt>/usr/lib/dracut/modules.d</tt>.

Unlike existing initramfs's, dracut's framework attempts at having as little as possible hard-coded into the initramfs as possible. The initramfs has (basically) one purpose in life -- getting the rootfs mounted so that we can transition to the real rootfs. This is all driven off of device availability. Therefore, instead of scripts hard-coded to do various things, dracut's initramfs depends on udev to create symbolic links to device nodes and then when the rootfs's device node appears, it is mounted and root is switched to it. This helps to keep the time required in the initramfs as little as possible so that things like a 5 second boot aren't made impossible as a result of the very existence of an initramfs.

Most of the initramfs generation functionality in dracut is provided by a bunch of generator modules that are sourced by the main dracut tool to install specific functionality into the initramfs. They live in the modules subdirectory, and use functionality provided by dracut-functions to do their work.

Start by reading the [README](https://github.com/dracutdevs/dracut/blob/master/README.md).

See the [NEWS](https://github.com/dracutdevs/dracut/blob/master/NEWS.md) for information about changes in the releases.

GITTER
: https://gitter.im/dracutdevs/Lobby

Download
: https://github.com/dracutdevs/dracut/releases

== Origin and Pronunciation of the name Dracut ==

Some people inside Red Hat started to name their projects after cities and villages around the developer headquarters of Red Hat in Westford, Massachusetts.

So, dracut is named after the town [Dracut](https://www.google.com/maps/place/Dracut,+MA,+USA), similar to [Wayland](https://www.google.com/maps/place/Wayland,+MA,+USA) and [Weston](https://www.google.com/maps/place/Weston,+MA,+USA).

According to [Wikipedia](http://en.wikipedia.org/wiki/Dracut,_Massachusetts), dracut it is pronounced: /ˈdreɪkət/

== Development ==

## Participate
See the github issue tracker for things which still need to be done and [Hacking](https://github.com/dracutdevs/dracut/blob/docs/HACKING.md) for some instructions on how to get started.

## GIT
: [https://github.com/dracutdevs/dracut git@github.com:dracutdevs/dracut.git]
: [https://github.com/dracutdevs/dracut https://github.com/dracutdevs/dracut.git]

[Some general rules for writing modules](https://github.com/dracutdevs/dracut/blob/master/docs/HACKING.md#writing-modules)

[http://www.kernel.org/pub/linux/utils/boot/dracut/dracut.html#dracut.kernel] [http://www.kernel.org/pub/linux/utils/boot/dracut/dracut.html#id482827]

## Running tests with docker

`sudo docker run --privileged --ipc=host --net=host --pid=host --tty --interactive --volume $PWD:/dracut --rm ghcr.io/dracutdevs/fedora:latest /dracut/tools/test-github.sh "TEST-04" 04`