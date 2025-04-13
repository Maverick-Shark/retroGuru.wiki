
## Notes

### TZX Tape controller

* Kyp added to EACA EG-2000 Colour Genie TZX tape controller created by by György Szombathelyi:
```sh
---------------------------------------------------------------------------------
-- TZX player
-- by György Szombathelyi
-- basic idea for the structure based on c1530 tap player by darfpga
--
---------------------------------------------------------------------------------
```

* [Amstrad MiST (by Sorgelig)](https://github.com/sorgelig/Amstrad_MiST/blob/master/tzxplayer.vhd] has the same TZX.
* Turri21 added it to his Sord M5 core (for Poseidon FPGA).


### Apple II core

* Mouse code : [Apple-II-Verilog for MiSTer](https://github.com/alanswx/Apple-II-Verilog_MiSTer) & [Apple-II (MiSTer)](https://github.com/alanswx/Apple-II_MiSTer) by AlanSWX based on Gyurco code.

* Softcard:

      https://www.ele.uva.es/~jesus/a2.pdf


      https://www.applefritter.com/content/revisting-alex-freed-z80-card
      http://apple2.guidero.us/doku.php/mg_notes/cpm/cpm_combos


### ESPectrum

* [ESPeccy, fork de ESPectrum - ESP32](https://retrowiki.es/viewtopic.php?t=200040822)

- [Game and Watch - Retro-Go](https://github.com/sylverb/game-and-watch-retro-go)
- [Retro-GO](https://github.com/ducalex/retro-go)


### How to create a RAM Drive in MS-DOS

Since version 3.2, Microsoft included the file RAMDRIVE.SYS in MS-DOS (released in 1986).

Did you ever wonder why Microsoft invested effort and resources into providing a tool for creating RAM drives during a time when memory was a pricey commodity? Back in the mid-80s, your typical personal computer boasted a mere 1 or 2 MBs of system memory. Perhaps Microsoft felt compelled to compete with IBM’s PC DOS (version 3.0, released in 1984), which included RAM drive capabilities via VDISK.SYS. While it’s uncertain if this was the sole motive behind Microsoft’s addition of this feature to MS-DOS, it’s certainly something worth exploring. After all, it gives us an intriguing avenue for experimentation.

Setting up a RAM drive in MS-DOS is fairly easy. We just need to add a reference to our CONFIG.SYS file like so:

      DEVICE=C:\DOS\HIMEM.SYS /TESTMEM:OFF
      DEVICE=C:\DOS\RAMDRIVE.SYS 25600 512 1024 /E

The commands above will create a 25 MB RAM drive configured with a sector size of 512 KB and a maximum of 1024 root entries. By specifying the /E parameter, the space required for the RAM drive is allocated in extended memory. However, to utilize extended memory, it is essential to place HIMEM.SYS before RAMDRIVE.SYS.


