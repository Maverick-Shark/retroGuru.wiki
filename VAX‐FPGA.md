### VAX-11/780 FPGA Implementation

* [DEC-VAX by @ragge0](https://github.com/ragge0/dec_vax)  

- [VAX by @glennwest](https://github.com/glennswest/vax)
- [Comet-trl - DEC VAX-11/750 CPU RTL Model by @peterbjornx](https://github.com/peterbjornx/comet-rtl  )

* [ DEC-VAX port to Arty-s7 by @ito5588](https://github.com/itoh5588/dec_vax)
* [ branch fix-brv-wait](https://github.com/itoh5588/dec_vax/tree/fix-brv-wait)

- An Implementation of a Dual-Processor System on FPGA: [Nios-II](https://www.researchgate.net/figure/A-Typical-Nios-II-Processor-Block-Diagram-14_fig1_368572645)

* [Simple VAX Kernel (SVK) by @javimunhoz](https://github.com/javimunhoz/vax-kernel/tree/master)  
* [VAX virtual baremetal programming](http://javiermunhoz.com/blog/2013/09/10/vax-virtual-bare-metal-programming.html)  

### Forums

* [MiSTer FPGA forum](https://misterfpga.org/viewtopic.php?t=9769)
* [VCFED Forum](https://forum.vcfed.org/index.php?threads/vax-in-an-fpga.1215827/)

#### DEC-VAX (by Anders "ragge" Magnusson)
- [First new vax in ...30 years? :-)](https://mail-index.netbsd.org/port-vax/2021/07/03/msg003899.html)
- Photo of the "vax": https://www.ludd.ltu.se/~ragge/pics/IMG_0837.jpg 
- [New vax - implementation :-)](https://mail-index.netbsd.org/port-vax/2021/07/03/msg003900.html)
- [New Vax - future directions](https://mail-index.netbsd.org/port-vax/2021/11/24/msg004077.html)
- [Thoughts about IEEE floating point (-ish) on vax](https://mail-index.netbsd.org/port-vax/2026/06/13/msg005465.html)

* [EVKAA.EXE v8.0 (@simh)](https://github.com/simh/simh/raw/master/VAX/tests/evkaa.exe)  
* [EVKAA.EXE v10.4 (@ragge0 repo)](http://ludd.ltu.se/~ragge/diags/evkaa.exe)  
```
>FR00000000 200
>G
EVKAA V10.4 Hardcore Instruction Test

Hit any key to continue
EVKAA   V10.4 pass # 1(X) done!
EVKAA   V10.4 pass # 19(X) done!
EVKAA   V10.4 pass # 32(X) done!
EVKAA   V10.4 pass # 4B(X) done!
EVKAA   V10.4 pass # 64(X) done!
EVKAA   V10.4 pass # 7D(X) done!
EVKAA   V10.4 pass # 96(X) done!
EVKAA   V10.4 pass # AF(X) done!
EVKAA   V10.4 pass # C8(X) done!
EVKAA   V10.4 pass # E1(X) done!^C
Input breakpoint: 000000001
>
```

* To run .EXE programs:
```
>FR00000000 200
>G
```
* To run .BIN programs:
```
>FR00000000 1000
>G
```

### Diagnostics

* mmutest.bin, bench.bin (Load 0x1000, Start: Load Address)

* fptest.bin (Load 0x1000, Start: Load Address)

* evkaa_v8.0.exe (Load 0x0, Start 0x200)

* evkae_ds.bin (Load 0x0, Start 0x200)
```
DS> START/TEST:1:2
DS> START/TEST:4
DS> START/TEST:4:11
DS> START
```

* evkab_ds.bin (Load 0x0, Start 0x200)
```
DS> SET FLAGS TRACE
DS> START
```
* evkac_ds.bin (Load 0x0, Start 0x200)
```
DS> SET FLAGS TRACE,QUICK
DS> START
```
### Hardware Documentation
* [VAX Hardware Documentation (vaxhaven.com](https://www.vaxhaven.com/EK-)  
* [UNIBUS](https://gunkies.org/wiki/UNIBUS)  
* [MASSBUS](https://gunkies.org/wiki/MASSBUS)  
 
- [VAX DS - Diagnostic Supervisor](https://gunkies.org/wiki/VAX_Diagnostic_Supervisor)  
```
DS> LOAD EVSBA
DS> START/SECTION=MANUAL

DS> LOAD <diagnostic-name>
DS> SHOW TESTS
DS> RUN <diagnostic-name>/PASSES=1
``` 

#### Mount DIAGS disk

- Mount VAX_MINIMUM_DIAGS.dsk at RP07 Unit 0  
- On the OSD, select:  
    "RP07 Unit 0" -> VAX_MINIMUM_DIAGS.dsk  
    "Boot Device" -> DBA0  
    "Boot Flags"  -> 10 Diagnostics  
    "VMB Memory Test" -> Off (fast load, no mem test)  
    "Boot (VMB.EXE)" -> vmb.exe  
- On the screen should display the R0–R5, SP and PC registers, the letter ‘G’ and, after about 10 seconds, the Diagnostic Supervisor banner and prompt ‘DS>’. Then put the following commands:
```
   ATTACH KA86 ABUS KA0 yes yes 0 0
   ATTACH RH780 ABUS RH0 8 5
   ATTACH RP07 RH0 DRA0
   SET LOAD DRA0:[SYSMAINT]
   SELECT KA0
   LOAD EVKAE
   START/TEST:1:2
   START/TEST:4:11
```

**NOTE:** Now EVKAE loads from disk, not from a memory image.

```
   LOAD EVKAE
   START/TEST:1:2
   START/TEST:4:11
   LOAD EVKAB
   START
   LOAD EVKAC
   START
```

#### Run EDSAA supervisor (vax8600)
* edsaa_ds.bin (Load Address 0x0, Start Address 0x200 and Autostart Yes)  

- Mount VAX_MINIMUM_DIAGS.dsk at RP07 Unit 0 and attach it:
```
   ATTACH KA86 ABUS KA0 yes yes 0 0
   ATTACH RH780 ABUS RH0 8 5
   ATTACH RP07 RH0 DRA0
   SET LOAD DRA0:[SYSMAINT]
   SELECT KA0
```

```
DS> DIRECTORY
DS> LOAD EVKAE
DS> SET FLAGS TRACE
DS> START
```
```
DS> SET FLAGS TRACE,QUICK
DS> SET FLAGS QUICK
```
```
DS> SHOW DEVICE
_CSA0   console HUB     00000000    
DS> SHOW MEMORY
DS> EXIT
```

Other commands:  
```
1. EXIT  
   In on-line mode, this command will execute a VMS $EXIT system  
   service to terminate the VDS image. In standalone, it will do a  
   HALT after re-initializing the machine (a console CONTINUE will  
   return to VDS command mode, however).  
2. SHOW BASE  
   Displays the current base value. (as in "SET BASE").  
3. SHOW DEFAULT  
   Displays the current default radix and data size.  
4. SHOW SECTIONS  
   Lists the SECTION names supported by the current diagnostic. An  
   error results if no diagnostic is loaded.  
5. SHOW STATUS  
   Prints the name, revision, current time, error count, section,  
   pass count, test, subtest, and PC for a CNTRL/C'd diagnostic. If  
   there is not a running diagnostic, an error is typed.  
6. SHOW SUPPORT  
   Prints the list of devices supported by the current diagnostic.  
   An error results if no diagnostic is loaded.  
```
#### vax8600 Diagnostics
Restart the supervisor (edsaa_ds.bin or using VMB from diag86.dsk, it doesn't matter) and use the 8600's ATTACH commands, with SBIA set to 0 and the adapters connected to it:  
```
DS> ATTACH KA86 HUB KA0 YES YES 0 0
DS> ATTACH SBIA HUB SI0
DS> ATTACH RH780 SI0 RH0 8 5
DS> ATTACH RP07 RH0 DRA0
DS> ATTACH DW780 SI0 DW0 3 4
DS> SET LOAD DRA0:[SYSMAINT]
DS> SHOW DEVICE
```
SHOW DEVICE must return (RH0 and DW0 hanging from _SI0):  
```
_CSA0   console HUB     00000000
_KA0    KA86    HUB     00000000  G-floating instructions=Yes ...
_SI0    SBIA    HUB     60080000
_RH0    RH780   _SI0    60010000  TR=8. BR=5.
_DRA0   RP07    _RH0    60010400
_DW0    DW780   _SI0    60006000  TR=3. BR=4.
```
And then:  
```
DS> SELECT KA0
DS> SELECT SI0
DS> LOAD EDKAX
DS> START/TEST:16:16   -> "Testing: _KA0 _SI0" and "0 errors detected"
```
```
DS> SELECT ALL
DS> LOAD EDCLA
DS> START              -> "Testing: _RH0 _DW0" and "0 errors detected"
                          (If you use SET FLAGS TRACE before START,
                          you'll see the 8 tests for each adapter)
```

### VAX/VMS v4.7 "Turnkey"  

* [VAX/VMS v4.7 “Turnkey” Distribution](https://cmg.telegraphics.net/classiccmp/vms/vms_tk.html)

### Install VMS on an emulated VAX (simh)  

* [Running VMS 4.4 on an emulated VAX 11/780](https://write.as/nonspecialist/running-vms-4-4-on-an-emulated-vax-11-780)  *****  
NOTE: Select MS0: as DDCU  

* [Installing MicroVMS V4.6 on SIMH](https://gunkies.org/wiki/Installing,_Configuring,_and_Testing_A_VMS_V4.7_Local_Area_VAXcluster_on_SIMH)  

### Install OpenVMS v7.1 on VAX simh (vax8600) ***

* [Build VAX Simulator & Install OpenVMS](https://www.openvmshobby.com/vax-vms/openvms-on-vax-simh/)
* [OpenVMS on VAX - simh (archive.org)](https://web.archive.org/web/20260622180117/https://www.openvmshobby.com/vax-vms/openvms-on-vax-simh/)

### Boot 43BSD

OSD select:  
1. RP07 Unit 0 = 43bsd-rp07.dsk  
2. Terminal = 7 bits  
3. Load Address = 0x00010000, Start Address = Load address, Autostart = Yes  
4. Load Program -> boot43.bin (multiuser), boot43_single.bin (monouser) or boot43_ask.bin (ask about the file (hp(0,0)vmunix) and root (hp0)).
5. User root no password.  
To shutdown: /etc/halt (or shutdown -h now). It finishes with "halting (in tight loop); hit ^P HALT", then Ctrl+P.  

### Boot VAX/VMS 4.6

OSD select:  
1. RP07 Unit 0 = vms46-rp07.dsk  
2. Boot Device DBA0  
3. Boot Flags 0  
4. VMB Memory Test Off  
5. Boot (VMB.EXE)  
6. When finish boot, press Enter and put username SYSTEM and password VAXMISTER.  

To shutdown:             @SYS$SYSTEM:SHUTDOWN  
To show ethernet device: SHOW DEVICE XE and should show "XEA0: Online".  

#### VMS V4.6 with CSA1

- Mount vms46-rp07.dsk at RP07 Unit 0  
- Mount conspack.dsk (Console Pack) at Console RL02 (CSA1)  
- Console RL02 Write Protect = On  
- Boot VMS: Boot Device DBA0, Boot Flags 0 with user SYSTEM.
- And write:
 ```
   $ RUN SYS$SYSTEM:SYSGEN
   SYSGEN> CONNECT CONSOLE
   SYSGEN> EXIT
   $ SHOW DEVICE CSA1:
   $ MOUNT/FOREIGN CSA1:
   $ EXCHANGE DIRECTORY CSA1:
   $ EXCHANGE COPY CSA1:NOTICE.TXT NOTICE.TXT
   $ TYPE NOTICE.TXT
   $ DISMOUNT CSA1:
```

SHOW DEVICE shows CSA1.  
DIRECTORY lists 503 files (SWAP.SYS, RT11FB.SYS, DL.SYS, ... EVRMC.HLP).  
TYPE shows the pack ("VAX 8600/8650 CNSL/DIAG RL02 BC-FI18J-DE V9.0").  

NOTE: If EXCHANGE shows a format error, try "EXCHANGE DIRECTORY/VOLUME_FORMAT=RT11 CSA1:".  

#### Backup

- Copy rl02_blank.dsk to the SD as rl02_kit.dsk.  
- Boot VMS V4.6 with CSA1:  
- DISMOUNT CSA1: if conspack.dsk was mounted.  
- Mount rl02_kit.dsk at "Console RL02 (CSA1)".  
- Select Console RL02 Write Protect = Off.  
- Write:
 ```
   $ @SYS$UPDATE:STABACKIT CSA1:
 ```
 
STABACKIT do CONNECT CONSOLE by itself and it knows RL02 from 8600 ("large console devices (e.g. the RL02 on the VAX8600)".  
Then ask Yes to the proposed questions, it will start the volume and will make the backup (standalone).  
When finish, mount conspack.dsk (Console Pack) again (it will mount as /NOWRITE).  
- Shutdown @SYS$SYSTEM:SHUTDOWN (or Ctrl+P).  
- Mount rl02_kit.dsk at Console RL02 (CSA1).  
- Select Boot Device = CSA1.  
- Select Boot Flags = 0.  
- Select VMB Memory Test = Off
- And boot with Boot (vmb.exe).  
- VMB shows "Please remove the volume "..." from the console device" and  
   "Insert the first standalone system volume and enter "YES" when ready:".  
- If rl02_kit.dsk is mounted write: YES.  
- Expected will be: "Resuming load operation on volume ..." and
- Booting: Standalone BACKUP de VMS V4.6 (VMS banner with the date/time and BACKUP "$" prompt).

### Simh

* [Simh Simulator](https://www.9track.net/simh/)

### Downloads

* [RetroLIB](https://retrolib.info/)
* [OS VMS](https://tenox.pdp-11.net/os/vms/)

- [VAX SW (FTP)](ftp://ftp.informatik.uni-stuttgart.de/pub/cm/dec/vax/sw/) ** **magtapes** **  
  VAX/VMS 5.3 is listed there as AQ-JP22E-BE and AQ-NH24B-BE (tk50)  
  VAX PASCAL V3.8 is listed there as BB-Z912M-BE  

* [TK50 Image Archive (vaxhaven)](https://vaxhaven.com/TK50_Image_Archive)  
* [CD Image Archive](https://vaxhaven.com/CD_Image_Archive)  

### Terminal VT-100

* [FPGA VT-100](https://github.com/aap/fpga-vt)  
* [FPGA VT-52](https://github.com/howardjones/fpga-vt)  

- [FPGA virtual console (vt-220)](https://github.com/Harry-Chen/fpga-virtual-console)  
- [Virtual Console (WIP)](https://github.com/davewoo999/Virtual-Console)  

### Tetris game on OpenVMS 7.3 with PASCAL and VT420 terminal

Tested on VAX and Alpha VMS 7.3 with VT420 terminal and in DecTerm Windows.  

* [Link Facebook - OpenVMS Group](https://www.facebook.com/groups/308062552560462/posts/7894254757274499/)
* [Source](https://github.com/royedmund/VMS-Tetris)

<img width="512" alt="image" src="https://github.com/user-attachments/assets/d97dcff1-d9d0-4f5e-bebd-dde5e83e497f" />

### VAX games (DECUS)

* [VAX Games in PASCAL](https://github.com/mtklr/decus-vax-games)

### VAXPAX Diagnostics

* VAXBARN Folder  
https://vaxbarn.com/pub/bits/digital/vax  

VAXBARN DEC Field Service tapes:  

1. Field Service Update Tape 44 – 1991 (9.9 MB)
   [Download BB-FI20Y-YE](https://vaxbarn.com/pub/bits/digital/vax/bb-fi20y-ye_me176755_fld_svc_upd_tape_44_prt_1_2_1991.tap)  

2. Field Service Update Tape 32 – Part 1 (1988, 13.7 MB)
   [Download BB-FI20J-YE](https://vaxbarn.com/pub/bits/digital/vax/bb-fi20j-ye_me6676_fld_svc_upd_tape_32_prt_1_3_1988.tap)  

3. Field Service Update Tape 32 – Part 3 (1988, 4.5 MB)
   [Download BB-FJ56D-YE](https://vaxbarn.com/pub/bits/digital/vax/bb-fj56d-ye_me6677_fld_svc_upd_tape_32_prt_3_3_1988.tap)  

4. Field Service Update Tape 32 – Part 2 (11.5 MB)
   [Download BB-T988K-YE](https://vaxbarn.com/pub/bits/digital/vax/bb-t988k-ye_me6682_fld_svc_update_tape_32_2_3.tap)  

## EDSAA v10.11
* BB-T988K-YE - VAXPAX Field Service Update Tape 32 – Part 2 (1988)  
EDSAA.EXE	10.11  
```
Property		Value  
Version			10.11  
Release date		21 March 1988  
Size			162,816 bytes  
Tape file sequence	360  
Format			DECFILE11A  
SHA-256			f67047b24093fd506b10a0538290b9a81097d3c9ff7addda459cd1cc39d18d17  
```

## EVKAA.EXE v10.4
* BB-FI20J-YE – Field Service Update Tape 32, Part 1 (1988)  
```
Property		Value  
Source			VAXPAX Tape 32, Part 1  
Tape file sequence	273  
Original file		EVKAA.EXE  
File date field		1987, day 049  
Extracted size		60,928 bytes  
Internal version	10.4  
```

## EVKAA.EXE v11.1
* BB-FI20Y-YE - Field Service Update Tape 44 (1991)  
```
Field			Extracted information  
Volume label		VAXPAX  
Tape			Field Service Update Tape 44  
Archive date		1991  
Filesystem		DECFILE11A  
EVKAA file		EVKAA.EXE  
VMS generation		;8  
File date		3 January 1991  
Description		VAX HARDCORE INST TEST  
```
EVKAA.EXE  
VAX/VMS executable · 60 KB  
```
Extraction details  
- Source: VAXPAX Field Service Update Tape 44  
- File date: 3 January 1991  
- Tape file sequence: 107  
- Extracted size: 61,440 bytes  
- SHA-256: 7da5a6b86966c6eb727b2260967a094a32c61060fb3325ed757ed7a26f181301  
```

* [HECnet] Looking for VAX 8600 Diagnostic Supervisor (EDSAA.EXE)  
https://lists.dfupdate.se/hyperkitty/list/hecnet%40lists.dfupdate.se/message/WPSKOV5I6RMSIADYGPIQUS5Z5C5D4STT/

* First new vax in ...30 years? :-) by @ragge
https://mail-index.netbsd.org/port-vax/2021/07/03/msg003899.html
```
>FR00000000 200
>G
EVKAA V10.4 Hardcore Instruction Test

Hit any key to continue
EVKAA   V10.4 pass # 1(X) done!
EVKAA   V10.4 pass # 19(X) done!
EVKAA   V10.4 pass # 32(X) done!
EVKAA   V10.4 pass # 4B(X) done!
EVKAA   V10.4 pass # 64(X) done!
EVKAA   V10.4 pass # 7D(X) done!
EVKAA   V10.4 pass # 96(X) done!
EVKAA   V10.4 pass # AF(X) done!
EVKAA   V10.4 pass # C8(X) done!
EVKAA   V10.4 pass # E1(X) done!^C
Input breakpoint: 000000001
>
```
