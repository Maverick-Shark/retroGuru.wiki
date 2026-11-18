
### Cores
* [@teiram GitHub](https://github.com/teiram)

### Links
* [SoCFPGA-learning Chameleon96 by @somhi](https://github.com/SoCFPGA-learning/Chameleon96)

### Chameleon96 Workbench (WSL2)
```
sudo mkdir -p /ch96
sudo mount --bind "/mnt/c/Warehouse/fpga/chameleon96" /ch96
```  
```
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
cd /ch96
git clone Maverick-Shark/chameleon96-workbench
cd chameleon96-workbench
git clone https://gitlab.com/buildroot.org/buildroot.git
sudo build.sh
```

### How To backup a2 partition and copy sfp file
```
# Identify partition 3 as 'a2' type
lsblk -o NAME,SIZE,TYPE,PARTTYPE,FSTYPE,MOUNTPOINT
sudo fdisk -l /dev/sdX                 # sdX3, ID should be "a2"

# Define environment variables
A2=/dev/sdX3                           # /dev/mmcblk0p3
SFP=u-boot-with-spl.sfp                # .sfp
BK=a2-backup-$(date +%F).img

# a2 backup
sudo dd if=$A2 of=$BK bs=64k status=progress
sudo cmp $A2 $BK && echo "backup OK"

# Copy new .sfp to a2
sudo dd if=/dev/zero of=$A2 bs=64k      # Will show "No space left on device" as expected
sudo dd if=$SFP of=$A2 bs=64k conv=fsync && sync
```

### Ports

https://github.com/teiram

https://github.com/shaeon/chameleon96-psram

https://github.com/shaeon/TS2068_MiSTer  
https://github.com/Kyp069/ts2068  

https://github.com/aitorgomez-net/PCAT-286_MiSTer  
https://github.com/MiSTer-devel/PCAT-286_MiSTer  
https://github.com/zxtres/PCAT-286_ZXTres  
https://misterfpga.org/viewtopic.php?p=117945&hilit=pcat#p117945  

https://github.com/raparici/BigMig-Emu68A9  

https://github.com/rampa069/MinimigAGA-MiST-TC64/tree/m68k-apollo  

https://github.com/danifunker/DECAlphaStation200_MiSTer  

https://github.com/meathax/Mistery  
