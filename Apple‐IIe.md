### Cores
* [MiSTer](https://github.com/MiSTer-devel/Apple-II_MiSTer)  
* [MiSTer Unstable](https://github.com/MiSTer-unstable-nightlies/Apple-II_MiSTer)  
* [MiSTer by @newsdee](https://github.com/Newsdee/Apple-II_MiSTer)  
* [MiSTer w/ SoftDisk by @jsmolina](https://github.com/jsmolina/Apple-II_MiSTer/tree/feat-Softdisk)  

- [MiST](https://github.com/gyurco/apple2efpga)
- [Poseidon](https://github.com/retrocrypta/apple2efpga_poseidon)

* [a2e128 w/Z-80 (by Jesus Arias)](https://www.ele.uva.es/~jesus/a2e128.tgz)
* [NeoApple2 (PYNQ-Z1 - Xilinx)](https://github.com/zf3/neoapple2)

- [OpenCores Project](https://opencores.org/projects/cpu6502_true_cycle)

### Forums
* [MiSTer Forum](https://misterfpga.org/viewtopic.php?t=141&start=270)
* [MiST Forum](https://www.atari-forum.com/viewtopic.php?t=26839)

### CP/M - Z80 SoftCard

* Doc (section 3.7 The Z80 SoftCard)
  * https://www.ele.uva.es/~jesus/a2.pdf

- Sources (with z80 softcard implemented)
  - https://www.ele.uva.es/~jesus/a2.pdf
  - https://www.ele.uva.es/~jesus/a2.tgz
  - https://www.ele.uva.es/~jesus/a2e128.tgz

#### Create CP/M disk files

* Install cpmtools (WSL - Ubuntu):
```
$ sudo apt install cpmtools
```

* Copy, list and remove (Ubuntu):
```
$ cpmcp -f apple-do CPM-tetris.dsk TETRIS.PAS 0:TETRIS.PAS
$ cpmls -f apple-do -l CPM-tetris.dsk
$ cpmrm -f apple-do CPM-tetris.dsk *.PAS
```
* [cpmtools](https://www.cpm8680.com/cpmtools/cpmcp.htm)

#### CP/M Commands
```
```

### CFFA board
* [CFFA3000_CFv1.5.zip](https://web.archive.org/web/20230916003336/https://dreher.net/projects/CFforAppleII/downloads/CFFA3000/CFFA3000_CFv1.5.zip)

### Two-Line Beagle Bros
* [Two-Line Beagle Bros code](https://www.reddit.com/r/apple2/comments/g4vtgj/twoline_beagle_bros/?rdt=36300)

<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/2d1f1a55-fbe8-4c07-bb30-e1edbe57a809" width="700" title="Mockingboard">
</p>

* [FaceBook](https://www.facebook.com/groups/418327412201896/permalink/420023238698980/)

### Hi-res 10 PRINT (Random figure like c64)
* [Apple II Hi-res 10 PRINT *or* Robin vs. Applesoft BASIC](https://www.youtube.com/watch?v=P17ej57-B9w) (YouTube)

<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/bd4c12a6-abfb-4c1a-8a30-b52e9e60a4ed" width="550" title="Mockingboard">
</p>

### Emuladores
* [URL - scullinsteel.com](https://www.scullinsteel.com/)
* [Apple //e Online](https://www.scullinsteel.com/apple//e#)
* [CiderPress](https://a2ciderpress.com/)

### Books
* [Books repo](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Books/)

### Games collections - Woz-a-day
* [Woz-a-day selection games](https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/games/collections/woz-a-day/)

### Sources
* [Apple // sources](https://apple2online.com/)

## .hdv files
* How to convert .2mg floppy image to Hard drive image (.hdv)

Example:

    dd if="Ancient Legends - 800k version.2mg" of="Ancient Legends - 800k version.hdv" bs=64 skip=1

[Ancient Legends (Disk images)](https://github.com/badvision/lawless-legends/tree/master/Example%20Content/Ancient%20Legends/Disk%20images)

### BASIC programs
* [Importing Applesoft BASIC programs on the Apple IIe](https://scruss.com/blog/2017/09/18/importing-applesoft-basic-programs-on-the-apple-iie/)
* [Storing BASIC programs in a virtual floppy with Apple II emulators](https://www.youtube.com/watch?v=mjZDe5nqi7k)
* [Transferring BASIC code between laptop and Apple IIe](https://www.reddit.com/r/apple2/comments/11efppy/transferring_basic_code_between_laptop_and_apple/)

### AppleCommander
* [Installation](https://applecommander.github.io/install/)
* [Releases](https://github.com/AppleCommander/AppleCommander/releases)
* [Download](https://applecommander.sourceforge.net/index.html#download)

GNU bash script for Linux or Mac OS X (ac.sh):

    #!/bin/sh
    java -jar ~/bin/ac.jar "${@}"


MS DOS batch file (ac.bat):

    @echo off
    java -jar AppleCommander-ac-1.9.0.jar %*


### Maze gen

    1 S = 10:L = 9: GOSUB 20:S = 9
    2 GOSUB 20:S = 8: GOSUB 20:S = 7: GOSUB 20
    3 S = 6:L = 7:GOSUB 20:S = 5:L = 5: GOSUB 20
    10 PRINT : PRINT "MAX LEVEL REACHED": END
    20 HOME : HGR : HCOLOR= 7
    30 FOR Y = 0 TO 150 STEP S:FOR X = 0 TO 270 STEP S
    40 A = 0:B = L:IF RND (1) > .5 THEN A = L:B= 0
    50 HPLOT X,Y + A TO X + L,Y + B
    60 NEXT : NEXT : VTAB 24
    70 PRINT "NEXT MAZE ";:GET A$: RETURN


Horizontal/vertical lines

    50 HPLOT X,Y TO X + A,Y + B


### Beagle

    0 REM BEAGLE -- BY ROBY SHERMAN
    1 GR :P = 1:A$ = "DF!CBEBJF!BBHAHAFA!AAKAFAAFAA!AADGAADAADAAGBA!EIAABAAHCA!EACACAAAAABHCA!EBBABBAAAAABBABBCA!AABFACAAAAABABCA!AAAGACAAAAAHAB!ABBCCCAAAAABBF!BAEAAACACAEDBA!CAEACAKCAA!DAFBGDBABA!EAEAFBADBB!FEIADB!UD!A!":S = LEN (A$): FOR U = = 10 to 26:X = 4
    2 C = 1: FOR R = 5 TO 50:Q = ASC ( MID$ (A$,P,1)):P = P + 1:C = C <  > 1: COLOR = C * 15:K = 1:C = C - (Q = 33) * C:J = J + (Q = 33) * 99 - (Q = 33) * J:R = R + (Q = 33) * 51 - (Q = 33) * R:C = C - (P = S) * C:K = K + (P = S) * 99 - (P = S) * K:R = R + (P = S) * 51 - (P = S) * R:U = U + (P = S) *23 - (P - S) * U: FOR J = K TO Q -64: PLOT X,U : X = X + 1: NEXT : NEXT : NEXT


### Commands
* Operations on Whole Programs

| Command | Function |
| --- | --- |
| NEW | Erases the current program and clears all variables. |
| CLEAR | Resets all variables. |
| LIST | Displays the entire current program. |
| LIST 11-12 | Displays the lines from 11 to 12. |
| RUN | Executes the current program. |
| RUN n | Executes the current program from line n. |
| LOAD | Loads a program from the cassette I/O port. |
| SAVE | Saves a program to the cassette I/O port. |
| CATALOG | Shows .dsk contents from to the cassette I/O port. |
| EXEC | Checks and loads a program from to the cassette I/O port. |
| BRUN | RUNs compiled programs from to the cassette I/O port. |

* [Apple // reference](https://www.landsnail.com/a2ref.htm)

### Games
* [Puyo Puyo for Apple II](https://www.sunbug.net/5)

- [Mockingboard test](https://www.sunbug.net/6) (NOTE: Select CPU: 65c02 and Slot 4 then BRUN GOONIES)

      ]BRUN GOONIES
      ]BRUN KNIGHTMARE1
      ]CATALOG


<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/0a831565-9bb8-4225-bf74-95804d4ece26" " width="450" title="Mockingboard">
</p>

### Links

* [Set of Apple II Hard Drive Images (archive.org)](https://archive.org/details/apple_ii_hard_drive_set_2017)
* [Apple DOS Disk Image](https://discmaster.textfiles.com/browse/16568)

- [Games Collection (apple2.org.za)](https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/games/collections/)
- [Pitch Dark, frontend to play Games (archive.org)](https://archive.org/details/PitchDark)

* [HDV images (apple2.org.za)](https://mirrors.apple2.org.za/ftp.apple.asimov.net/images/misc/hdv_images/)

- [Apple II DeskTop (GitHub - a2d)](https://github.com/a2stuff/a2d)

