# udev-rules (udev)

# base (init)
* rd.break
* rd.shell
* rd.debug
* rd.retry

# rootfs-block (block device)
* `root=/dev`
* `root=LABEL `
* `root=UUID `
* `root=PARTUUID `
* `root=PARTLABEL    `

* `ro`
* `rw`
* `root.journaldev`
* `root.skipfsck`
* `rootfstype`
* `rootflags`
* `rootfallback`

# virtiofs
* `root=<tag>`

# nfs
* `root=nfs`

# cifs
* root=cifs

# iscsi
* root=iscsi

# nbd
* root=nbd

# livenet
* root=live