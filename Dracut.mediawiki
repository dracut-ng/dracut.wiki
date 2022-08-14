'''dracut''' is an event driven initramfs infrastructure. <tt>dracut</tt> (the tool) is used to create an initramfs image by copying tools and files from an installed system and combining it with the dracut framework, usually found in <tt>/usr/lib/dracut/modules.d</tt>.

Unlike existing initramfs's, dracut's framework attempts at having as little as possible hard-coded into the initramfs as possible. The initramfs has (basically) one purpose in life -- getting the rootfs mounted so that we can transition to the real rootfs. This is all driven off of device availability. Therefore, instead of scripts hard-coded to do various things, dracut's initramfs depends on udev to create symbolic links to device nodes and then when the rootfs's device node appears, it is mounted and root is switched to it. This helps to keep the time required in the initramfs as little as possible so that things like a 5 second boot aren't made impossible as a result of the very existence of an initramfs.

Most of the initramfs generation functionality in dracut is provided by a bunch of generator modules that are sourced by the main dracut tool to install specific functionality into the initramfs. They live in the modules subdirectory, and use functionality provided by dracut-functions to do their work.

See the [https://github.com/dracutdevs/dracut/blob/master/NEWS.md NEWS] for information about changes in the releases.

;GITTER
: https://gitter.im/dracutdevs/Lobby

;Download
: https://github.com/dracutdevs/dracut/releases


== Origin and Pronunciation of the name Dracut ==

Some people inside Red Hat started to name their projects after cities and villages around the developer headquarters of Red Hat in Westford, Massachusetts.

So, dracut is named after the town [https://www.google.com/maps/place/Dracut,+MA,+USA Dracut], similar to [https://www.google.com/maps/place/Wayland,+MA,+USA Wayland] and [https://www.google.com/maps/place/Weston,+MA,+USA Weston].

According to [http://en.wikipedia.org/wiki/Dracut,_Massachusetts Wikipedia], dracut it is pronounced: /ˈdreɪkət/

== Development ==

;Participate
: See the [wiki:TODO] document for things which still need to be done and [wiki:HACKING] for some instructions on how to get started.  

;GIT
: [https://github.com/dracutdevs/dracut git@github.com:dracutdevs/dracut.git]
: [https://github.com/dracutdevs/dracut https://github.com/dracutdevs/dracut.git]

Some general rules for writing modules:
* Use one of the inst family of functions to actually install files on to the initrd.  They handle mangling the pathnames and (for binaries, scripts, and kernel modules) installing dependencies as appropriate so you do not have to.
* Scripts that end up on the initrd should be POSIX compliant. dracut will try to use /bin/dash as /bin/sh for the initrd if it is available, so you should install it on your system -- dash aims for strict POSIX compliance to the extent possible.
* Hooks MUST be POSIX compliant -- they are sourced by the init script, and having a bashism break your user's ability to boot really sucks.
* Generator modules should have a two digit numeric prefix -- they run in ascending sort order. Anything in the 90-99 range is stuff that dracut relies on, so try not to break those hooks.
* Generator modules and hooks must have a .sh extension.
* We have some breakpoints for debugging your hooks.  If you pass 'rd.break rd.shell' as a boot option on the kernel command line, the initramfs will drop to a shell just before switching to a new root. You can pass 'rd.break=hookpoint', and the initramfs will break just before hooks in that hookpoint run. [http://www.kernel.org/pub/linux/utils/boot/dracut/dracut.html#dracut.kernel] [http://www.kernel.org/pub/linux/utils/boot/dracut/dracut.html#id482827]


Also, there is an attempt to keep things as distribution-agnostic as possible.  Every distribution has their own tool here and it's not something which is really interesting to have separate across them. So contributions to help decrease the distro dependencies are welcome.

;Running tests with docker
                                                                                                                                                                                     sudo docker run --privileged --ipc=host --net=host --pid=host --tty --interactive --volume $PWD:/dracut --rm ghcr.io/dracutdevs/fedora:latest /dracut/tools/test-github.sh "TEST-04" 04                                                                                                                                                                       
