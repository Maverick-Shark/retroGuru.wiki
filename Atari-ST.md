## Atari Falcon (68030)

* [Falcon Core for MiSTer by @apolkosnik](https://misterfpga.org/viewtopic.php?t=10916&start=30)

- [TOS 4.06+](https://blogatari.blogspot.com/2026/01/tos-406-falcon-030.html)
- [Atari 68k TOS](https://warpclassic68k.blogspot.com/p/dl_30.html)

### HowTo
1. Copy releases/**Falcon_< date >.rbf** to _Computer/ on the SD card.
2. Copy MiSTer_falcon_updated.bin to **/media/fat/MiSTer_falcon** and put it on at **MiSTer.ini**
3. TOS: put a 512 KB **TOS 4.0x** or EmuTOS image in **games/Falcon/boot.rom**
   (loaded at every start), or load one from the OSD ("Load TOS").  EmuTOS
   (etos512*.img) is free and boots from IDE and SCSI without a driver.
4. Disks from the OSD: floppy A/B (.ST), IDE master/slave and SCSI 0/1
   (.vhd, .img, .hdf), SCSI 2 CD-ROM (.iso, .cue/.bin).
5. Monitor: OSD "Monitor" (VGA, RGB, TV, mono) is what TOS sees in $FF8006.

## Spectre - Mac Emulation

* Here is the patched version of spectre 2.6.5 and a bootable System 6.0.4 mac image.

* The image is an ICD partition image with 1 partition.  This will appear as an ACK type if you look at this in the ICDFMT program.

* If you are using an ultrasatan, the image for the mac will need to be dd'ed to an SD card or if you are using an acsi2stm based unit, format the card as extfat.

* Place the image named as hd0.img  (that is a zero) in a folder called acsi2stm.

* Run the spectre.prg program (Spectre 2.6.5). Make sure there are no ACC's loaded and you have at least 2MB RAM:

![memory_image](https://github.com/Maverick-Shark/retro/assets/10196716/632de679-b806-442b-86f4-9770e57950c5)

![cache_image](https://github.com/Maverick-Shark/retro/assets/10196716/6442c52b-f203-49b8-8dfb-089d3ce0aa5c)

* In the HD... Devices menu, select SCSI 0 or 1 whichever has the mac image on it (on the ultra Satan the first SD is SCSI 0 and the second is SCSI 1):

![hd_image](https://github.com/Maverick-Shark/retro/assets/10196716/10e91991-0631-4bca-a4b5-ab15a42ec104)

* Spectre should see the partition and image named.

* Select Boot from HD and Auto Mount:

![scsi_image](https://github.com/Maverick-Shark/retro/assets/10196716/4fc4f85c-1ff6-4412-a3c4-b8ccab4421bb)


**Note:**  This version of spectre will work on the ST running on the MiSTer, an ST, and an STE with TOS 1.0.4, 1.6.2 or 2.0.6.

* It will NOT run under hatari due to the Mac performing a page zero write (which is 100% normal for the mac) but it kills hatari.




## Links

* https://forums.atariage.com/topic/300778-spectre-disks/page/5/
* [Atari ST Ultrasatan Spectre Mac](https://obsolescenceguaranteed.blogspot.com/2013/04/atari-st-ultrasatan-spectre-mac.html)

