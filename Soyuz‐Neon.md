**Soyuz Neon PK-11/16**

PDP-11 soviet clone!!

### MiSTer

* [UNEON MiSTer (by Xolod79)](https://github.com/xolod79/UNEON)

* Install on MiSTer: For work with IDE HDD you need copy MiSTer_Uneon on root Fat SDCard and add the following lines to Mister.ini:
```
[BK0011M]
video_mode=9

[Uneon]
video_mode=9
main=MiSTer_Uneon

[Spectrum]
video_mode=9
```

* Mounting UNEON.VHD, it boots with RT-11 filesystem

* Commands
```
.sh mem

.dir .sav
.dir .stm

.dir fd0:
.fd0:

.run <.sav file>
.r <.sav file>

.bolde3
.colum
```

* Test
```
.r vdtest
.vdtest

.run fd0:vdtest
```

* Run demo:
```
.@dem
.r demo
```
```
.videm
.videm2
.ppt3
.kosne
```

* Pics:
```
.lenna
```

* Music:
```
.stm intro.stm
```

### Links

* [PK11-16 (by troosh)](https://github.com/troosh/pk11-16)

- [Soyuz Neoun FPGA (zx-pk.ru forum)](https://zx-pk.ru/threads/35482-soyuz-neon-pk-11-16-na-fgpa.html)

* [Some Soviet PDP-11s port games](https://wiki.mamedev.org/index.php/Driver:Soviet_PDP-11s)

## UKNC

* [UKNC core for TANG FPGA](https://github.com/lordamot/tang-uknc/tree/main)

