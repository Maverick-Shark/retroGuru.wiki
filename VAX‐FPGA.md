### VAX-11/780 FPGA Implementation

* [DEC-VAX by @ragge0](https://github.com/ragge0/dec_vax)  

- [VAX by @glennwest](https://github.com/glennswest/vax)
- [Comet-trl - DEC VAX-11/750 CPU RTL Model by @peterbjornx](https://github.com/peterbjornx/comet-rtl  )

* An Implementation of a Dual-Processor System on FPGA: [Nios-II](https://www.researchgate.net/figure/A-Typical-Nios-II-Processor-Block-Diagram-14_fig1_368572645)

- [Simple VAX Kernel (SVK) by @javimunhoz](https://github.com/javimunhoz/vax-kernel/tree/master)  
- [VAX virtual baremetal programming](http://javiermunhoz.com/blog/2013/09/10/vax-virtual-bare-metal-programming.html)  

### Forums

* [MiSTer FPGA forum](https://misterfpga.org/viewtopic.php?t=9769)
* [VCFED Forum](https://forum.vcfed.org/index.php?threads/vax-in-an-fpga.1215827/)

#### DEC-VAX (by Anders "ragge" Magnusson)
- [First new vax in ...30 years? :-)](https://mail-index.netbsd.org/port-vax/2021/07/03/msg003899.html)
- Photo of the "vax": https://www.ludd.ltu.se/~ragge/pics/IMG_0837.jpg 
- [New vax - implementation :-)](https://mail-index.netbsd.org/port-vax/2021/07/03/msg003900.html)
- [New Vax - future directions](https://mail-index.netbsd.org/port-vax/2021/11/24/msg004077.html)
- [Thoughts about IEEE floating point (-ish) on vax](https://mail-index.netbsd.org/port-vax/2026/06/13/msg005465.html)

* [EVKAA.EXE (v8.0)](https://github.com/simh/simh/raw/master/VAX/tests/evkaa.exe)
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