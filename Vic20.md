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


## Prince of Persia

* [PoP v1.3](https://sleepingelephant.com/ipw-web/bulletin/bb/viewtopic.php?p=120870#p120870)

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
