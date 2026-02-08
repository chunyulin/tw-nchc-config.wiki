# Note on ZFS installation
Experiment RaidZ that is beyond block-level raid.

## Install package
```
# yum update
# dnf install https://zfsonlinux.org/epel/zfs-release-3-0$(rpm --eval "%{dist}").noarch.rpm
# yum install zfs kernel-devel

# modprobe zfs
```

## Upgrade kernel
```
# dkms status
zfs/2.2.9, 5.14.0-611.24.1.el9_7.x86_64, x86_64: installed
zfs/2.2.9, 5.14.0-611.26.1.el9_7.x86_64, x86_64: installed
```

## Check HDDs
```
# ls -l /dev/disk/by-id | grep scsi-35000 | awk '{print $9, $11}'
scsi-35000c50094407107 ../../sdd
...
```

## Wipe out old partitions
```
ALLDISKS=`ls -l /dev/disk/by-id | grep scsi-35000 | awk '{print $9}'`
for d in ${ALLDISKS}; do echo -e "g\nw" | fdisk /dev/disk/by-id/${d}; done
```

## Create pool
```
zpool create pool -m none -o ashift=12 \
  -O compression=lz4 -O atime=off -O xattr=sa \
  raidz2 /dev/disk/by-id/scsi-SSEAGATE_ST8000NM0185_ZA18CYRB ... 
  raidz2 /dev/disk/by-id/scsi-SSEAGATE_ST8000NM0185_ZA18D3D8 ...
```

## Create/Destroy dateset
```
zfs create/destroy pool/dcahce
zfs set mountpoint=/pool/dcache pool/dcache
zfs (un)mount pool/dcache
```

## Quota
```
zfs set quota=50G  pool/dcache
zfs set quota=none pool/dcache
```

# Enable autotrim and health checks
```
zpool set autotrim=on bulk  ## for SSD maybe
zpool status bulk
```

# Tool
```
systemctl status zfs-mount.service
zfs get mountpoint,canmount
zfs get mountpoint,canmount
zfs get mountpoint,canmount
zfs set canmount=off pool
systemctl restart zfs-mount.service
```


