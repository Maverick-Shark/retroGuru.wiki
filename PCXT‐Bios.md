
### IBM PCXT BIOS

* [BIOS ROM's](http://minuszerodegrees.net/rom/misc/ROM%20-%20BIOS%20expansion%20ROM.jpg)  
* [**IBM PC BIOS source code reconstruction**](https://pcdosretro.gitlab.io/IBMPCBIOS.htm)  
* [IBM 5150 BIOS dumps](http://www.vintagecomputer.net/ibm/5150/BIOS_dumps/)  

* **5160V3 Notes (from PC DOS Retro):**
```sh
IBM PC XT BIOS dated 05/09/86 based on the BIOS listings in the IBM PC XT Technical Reference dated March 1986 and code disassembly.
The BIOS was originally built using IBM MASM 2.0.

Notes:
- FILL.ASM was added to properly link the BIOS, this defines the area between the end of the main BIOS code and the ORGS data at E000.

Additional files:
FILL.ASM - see above
XTLINK - linker response file
EXE2BIN - DEBUG script to convert the EXE file to a BIN file

Steps to build the PC XT BIOS:
for %a in (*.asm) do masm %a;
link @xtlink
debug < exe2bin
```

**GitHub**
* [Super PC/XT Turbo BIOS by @virtualxt](https://github.com/virtualxt/pcxtbios)  
* [Super PC/XT Turbo BIOS (Downloads)](https://www.phatcode.net/downloads.php?id=101)  
* [8088 BIOS by @skiselev](https://github.com/skiselev/8088_bios)  
* [IBM PC BIOS by @gawlas](https://github.com/gawlas/IBM-PC-BIOS)

**PC BIOS**  

* [XT Clone Bios](https://www.minuszerodegrees.net/xt_clone_bios/xt_clone_bios.htm)  

* [ALL ROMs (WD BIOS included)](https://www.minuszerodegrees.net/rom/rom.htm)  

* [Find BIOS](https://theretroweb.com/bios/?chipsetId=942)  
* [PC BIOS](https://www.dosdays.co.uk/topics/pc_bios.php)  
* [BIOSDump](https://www.dosdays.co.uk/topics/bios_downloads.php#BIOSDump)  

* [**MAME PC BIOS**](https://gitlab.com/mamedev/mame/-/tree/master/src/mame/pc)  

* [**ROM BASIC on XT clones**](https://www.vogons.org/viewtopic.php?t=45610)  

**Note:** You can use MS-DOS' own _DEBUG_ command to dump any block of memory to a file. Here's an example that saves 32 KB starting at F000 to a file called MYF000.bin:  

```sh
C:\> DEBUG
-N MYF000.BIN (resulting file will be named MYF000.BIN)
-R BX (set BX=0000H/CX=8000H as count of bytes to write, 00008000H = 32K)
BX 0000
:0000
-R CX
CX 0000
:8000
-M F000:0 8000 0100 (copy 32K bytes from F000:0 to offset 0100 in local segment)
-W 0100 (write from offset 0100 in local segment)
Writing 8000 bytes
-Q
```

* [GETBIOS.COM](https://forum.classic-computing.de/forum/index.php?thread/25112-bios-roms-auslesen/&l=2)  
* [Atari PC1 BIOS Dumps](https://forum.classic-computing.de/forum/index.php?thread/25152-atari-pc1-pc2-pc3-rom-unterschiede/)

### Debug

https://forum.vcfed.org/index.php?threads/xt-ide-equipped-pc-xt-will-not-boot-or-recognize-mfm-drive.71080/  

<img width="800" height="353" alt="image" src="https://github.com/user-attachments/assets/02a651f2-3b46-4ad8-b6e9-5c8b0bd7fcfe" />


### RTC

https://github.com/spark2k06/RTC8088  
https://github.com/spark2k06/RTC_MiSTer_PCXT  

[dsclock.asm#L513](https://github.com/spark2k06/RTC8088/blob/d079aeb5708618c9863c003e600007ed7e2ec619/software/dsclock.asm#L513)  
[rtc.inc#L87](https://github.com/spark2k06/PCXT_MiSTer/blob/26f185fdf459bc513af083be3f9898f3c0296f0d/SW/8088_bios/src/rtc.inc#L87)  

```sh
;=========================================================================
; rtc_read - Read byte from RTC or CMOS memory
; Input:
;	AL - address of byte to read
; Output:
;	AL - byte from RTC
;-------------------------------------------------------------------------
rtc_read:
	push	dx
	mov	dx,cs:[rtc_io_port]
	cli
	out	dx,al
	jmp	$+2			; I/O delay
	jmp	$+2
	jmp	$+2
	jmp	$+2
	inc	dx			; DX = RTC data register
	in	al,dx
	sti
	pop	dx
	ret
```

### Atari PC1
https://www.ataripc.net/biosrom-images/  
https://forum.classic-computing.de/forum/index.php?thread/25152-atari-pc1-pc2-pc3-rom-unterschiede/  
https://dfarq.homeip.net/atari-pc1-the-atari-ibm-compatible/  
https://www.tietokonemuseo.net/tietokoneita/atari-pc1/  