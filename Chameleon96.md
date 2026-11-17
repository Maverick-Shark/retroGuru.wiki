
### Cores
* [@teiram GitHub](https://github.com/teiram)

### Links
* [SoCFPGA-learning Chameleon96 by @somhi](https://github.com/SoCFPGA-learning/Chameleon96)

### How To backup a2 partition and copy sfp file

* Identify partition 3 as 'a2' type
```
lsblk -o NAME,SIZE,TYPE,PARTTYPE,FSTYPE,MOUNTPOINT
sudo fdisk -l /dev/sdX                 # sdX3, ID should be "a2"
```
* Define environment variables
```
A2=/dev/sdX3                           # /dev/mmcblk0p3
SFP=u-boot-with-spl.sfp                # .sfp
BK=a2-backup-$(date +%F).img
```
* a2 backup
```
sudo dd if=$A2 of=$BK bs=64k status=progress
sudo cmp $A2 $BK && echo "backup OK"
```
* Copy new .sfp to a2
```
sudo dd if=/dev/zero of=$A2 bs=64k      # Will show "No space left on device" as expected
sudo dd if=$SFP of=$A2 bs=64k conv=fsync && sync
```