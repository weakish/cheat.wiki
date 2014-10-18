# Auto mount ntfs file system:

``tsv
UUID=uuid /mnt/windows ntfs-3g rw,uid=1000,gid=1000,dmask=0002,fmask=0003 0 0
``

You can get UUID of disk partition via `sudo blkid`.
