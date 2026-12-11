## Cores

* [MiST (by gyurco)](https://github.com/mist-devel/VIC20_MiST)
* [MiST port (by rampa069)](https://github.com/rampa069/VIC20_MiST)
* [MiSTer](https://github.com/MiSTer-devel/VIC20_MiSTer)
* [Atlas (by Somhic)](https://github.com/AtlasFPGA/VIC20_MiST)

## RAM

**RAM map:**
* 3k Extension: $0400
* 8k+ Extensions: $2000, $4000, $6000
* 8k ROM/RAM: $a000

If the Mega-Cart is used, then managing the RAM expansion configuration is done in its menu.

## ROM

* A VIC20.ROM file is mandatory at the root of the SD Card.
* The file format is: c1541 (16k) + Kernal PAL (8k) + Kernal NTSC (8k) + Basic (8k) + Char (4k).
```sh
   > copy /b copy /b dos1541.bin + kernal.901486-07.bin + kernal.901486-04.bin + basic.901486-01.bin + characters.901460-03.bin Vic20.rom
```

###  JiffyDOS

- Create JiffyDOS ROM:
```sh
   > copy /b dos1541.bin + JiffyDOS_VIC-20.bin + basic.901486-01.bin + characters.901460-03.bin Vic20-JiffyDOS.rom
```

### Links
* [Vic20 ROMs](https://www.zimmers.net/anonftp/pub/cbm/firmware/computers/vic20/index.html)
* [c1541 ROMs](https://www.zimmers.net/anonftp/pub/cbm/firmware/drives/new/1541/)

- Files:
  - 1541-II.251968-03.bin (16KB)
  - kernal.901486-07.bin (PAL) (8KB)
  - kernal.901486-04.bin (NTSC) (8KB)
  - basic.901486-01.bin (8KB)
  - characters.901460-03.bin (4KB)


## Hotkeys

* F9 - Tape start/stop
* F10 - Reset
* RShift + F10 - Reset with cart unload
* F11 - Restore

## How To play games

**NOTE:** `Left Ctrl` + `Left Alt` + `Right Alt` will reboot the VIC-20.  

* .PRG files (program files that will just be directly injected into memory)  
```
Select/load via OSD 
Type RUN from BASIC to execute 
```
* .TAP files (cassette tapes)  
```
From BASIC type LOAD 
Select the .TAP file to load from the OSD 
```
* .DSK files (disk images)  
```
Select .DSK file from the OSD  
From BASIC type LOAD “*”,8,1 
```
* .CRT/CTx files (cartridges)  
```
Select .CRT file from the OSD 
Then, press CTRL+F11
```

## Games

* TOSEC
* https://archive.org/details/Commodore_VIC20_TOSEC_2012_04_23
* https://fastrom.net/commodore-vic-20/

- https://itch.io/games/tag-vic-20

* Games database
* https://retrocollector.org/index.php

- 20 Great Homebrew games
- https://ramokromok.com/20-great-vic-20-homebrew-games

* https://ramokromok.com/tag/128tagvic-20tag_urlvic-20

### Load Multifile games and D64 games

* https://www.lemon64.com/forum/viewtopic.php?t=55694&sid=285a6de57b80133f12a7913dd05ce4ae

```sh
game-2000.prg 1997-05-10 8194
game-6000.prg 1997-05-10 8194
game-a000.prg 1997-05-10 8194
```

```sh
0 IF A = 0 THEN A = 1 : LOAD"game-2000",8,1
1 IF A = 1 THEN A = 2 : LOAD"game-6000",8,1
2 IF A = 2 THEN A = 3 : LOAD"game-a000",8,1
3 IF A = 3 THEN SYS64802
```

The cold start vector on 6502 based computers is stored at 65532-65533, so:
```sh
  SYS PEEK(65532)+PEEK(65533)*256
```
would reset the computer.


### Prince of Persia

* [PoP v1.5](https://sleepingelephant.com/ipw-web/bulletin/bb/viewtopic.php?p=120870#p120870)

![image](https://github.com/Maverick-Shark/retro/assets/10196716/7f31345e-b0fc-4ec8-91cb-a8dce93e4501)

- Select all ExtRAM, +32k (28k free)
- Mount .d64 file to disk unit #8
- LOAD "*",8
- RUN

* LOAD "LOADER.PRG",8,1

- Controls
```sh
   'O' / 'P' - Left / Right
   'Q' / 'A' - Up / Down
   'SPACE BAR' - 'Special' movement
```


### Hero

* [H.E.R.O (.d64)](https://kollektivet.nu/hero/), Current version 1.3 ()

- Select all ExtRAM, +32k (28k free), OSD:
  - Cartridge: RAM
  - CRT with load address: No
  - 3K RAM Cartridge: On
  - 8K+ RAM Cartridge: 24K
- Mount .d64 file to disk unit #8
- LOAD "*",8
- RUN

* Controls
```sh
   Up - Fly (takes a short while before take-off)
   Down - Place dynamite
   Left/Right - Run/Fly
   Fire - Microlaser beam
```

* Here are some POKEs for H.E.R.O.:

```sh
>26DD A9 ► infinite dynamite
>5F37 A9 ► infinite time
>6011 A9 ► infinite lives
```

Enter these in the VICE monitor after the intro, while the game is in demo mode.

On real hardware:

```sh
LOAD"HERO",8

POKE8641,34:POKE8642,253:RUN
```

After the intro, you will end up in the BASIC start-up message once again, but H.E.R.O. has now been decompressed.

Enter the POKEs above like this:

```sh
POKE 9949,169 (dynamite)
POKE 24375,169 (time)
POKE 24593,169 (lives)
```
... and (re-)start the game with SYS 7424