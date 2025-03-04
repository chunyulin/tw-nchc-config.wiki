## Replace raid
```
#yum install gdisk ledmon
cat /proc/mdstat
# ==== Before ====================
mdadm --manage /dev/md126 --remove /dev/sdc1
ledctl locate=/dev/sdc

# ==== After ====================
sgdisk -R /dev/sdc /dev/sdd   ### copy partition info
sgdisk -G /dev/sdc            ### set unique UUID

mdadm --manage /dev/md126 --add /dev/sdc1
ledctl off
```