## Fujitsu FMTOWNS

### MiSTer Forum
* [MiSTer Forum](https://misterfpga.org/viewtopic.php?p=62676#p62676)

### MiSTer Core
* [Core puu - 1st version](http://fpga8801.seesaa.net/article/493007356.html)
* [Core puu](http://fpga8801.seesaa.net/article/502956059.html)

* [FMTOWNS CD Collection](https://archive.org/details/fmtownscdcollection)
* [FMTOWNS TOSEC](https://archive.org/details/Fujitsu_FM_Towns_TOSEC_2012_04_23)
* [FMTOWNS Neo Kobe](https://archive.org/details/Neo_Kobe_Fujitsu_FM_Towns_2016-02-25)
* [FMTOWNS Neo Kobe Repack](https://archive.org/details/neo_kobe_fujitsu_fm_towns_2016-02-25-repack_20200803)

### ROM (Bios)

* [TOWNSROM](https://github.com/captainys/TOWNSROM)
```sh
  copy /b fmt_dos.rom+fmt_dic.rom+fmt_fnt.rom+fmt_f20.rom+fmt_sys.rom boot.rom
```

- First you have to find the files I mentioned above, usually a zip file or 7z file which contains them for example [BIOS] FM Towns [ROM] [Set 1].7z.
- Once unzipped you will get several files like:
```sh
  fmt_dic.rom
  fmt_dos.rom
  fmt_f20.rom
  fmt_fnt.rom
  fmt_sys.rom
```

- To create the bios.rom:
```sh
  copy /b fmt_dos.rom+fmt_dic.rom+fmt_fnt.rom+fmt_f20.rom+fmt_sys.rom bios.rom
```

- I used fmtownsa.zip from the mame rom set to get the fmt_* files...
and while I didn't do any indepth testing/playing around with the core,
it does boot and searches for floppy/harddrive...
which I haven't gotten that far yet...
other events keep taking me away...

### UNQAR (python)
* [unqar](https://github.com/makigumo/unqar/tree/master)

- Simple QAR (Quartus Archive) unpacker
```sh
  > python unqar.py release-TOWNS_240409.qar
```
```sh
$ ./unqar.py 
Usage: unqar [-l] <qar file> [<output path>]
-l     list files in qar file
```