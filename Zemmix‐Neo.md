### Core Zemmix Neo 3.9.2 de KDL

* Funciona con cualquier *OCM-BIOS.DAT* aunque se recomienda el último.
* PSG, SCC+, MSX-MUSIC (OPLL) y MSX-AUDIO (OPL3 sin ADPCM)
* Imagen de disco .VHD o SD MSX (deben contener *ocm-bios.dat*).

### Configuración

```sh
        CPU Clock:         Standard
        Scandoubler:            VGA
        VGA Output:             CRT                        // PixelPerfect!! (CRT o LCD)
        Slot 1:        MegaSCC+ 2MB
        Slot 2:            External
        RAM:                 2048kB
        internal MegaSD:         on                        // En off, arranca el BASIC directamente
```

### Commands

```sh
A:\> BASIC                                  // Va a Basic

25319 Bytes free
Disk BASIC version 2.01
Ok
CALL SYSTEM                                 // Vuelve al MSXDOS
```

* Some keys and their functions:
```sh
         Print Screen:         Toggle VGA mode;
         Scroll Lock:          Toggle Scanlines mode;
         Pause/Break:          Toggle 50/60 Hz Vertical frequency
         F11:                  Toggle Turbo mode;
         CTRL+ALT+DEL:         Soft Reset;
         CTRL+ALT+F12:         Hard Reset;
         CTRL+ALT+BACKSPACE:   For ZX-Uno based boards only: reload FPGA;
         Left ALT:             MSX GRAPH key;
         Right ALT:            MSX CODE key;
         Page Up:              MSX SELECT key;
         END:                  MSX STOP key.
```

### Teclas y sus funciones
```sh
        END              - Tecla STOP del MSX.
        ALT              - Tecla GRAPH del MSX.
        WIN              - Tecla SPACE del MSX.
        F6               - Tecla GRAPH del MSX.
        F7               - Tecla CODE del MSX.
        F8               - Tecla SELECT del MSX.
        F9               - Aumenta el volumen del PSG.
        SHIFT + F9       - Baja el volumen del PSG.
        F10              - Aumenta el volumen del SCC.
        SHIFT + F10      - Baja el volumen del SCC.
        F11              - Aumenta el volumen del OPL.
        SHIFT + F11      - Baja el volumen del OPL.
        PAGE UP          - Aumenta el volumen general.
        PAGE DOWN        - Baja el volumen general.
        SHIFT + PAGE UP  - Aumenta el volumen general rápido.
        SHIFT + DOWN     - Baja el volumen general rápido.
```
```sh
        F12                    -Modifica el clock de la CPU entre 3 valores:
                                  3,58MHz, 5,37MHz, o Personalizado 8MHz.
        PRINTSCREEN            -Modifica el tipo de salída de vídeo según la sequencia:
                                  CVBS/S-Video, SCART, VGA 31KHz, VGA+ 31KHz.
        SHIFT + PRINTSCREEN    -Modifica el tipo de salída de vídeo según la sequencia:
                                  VGA+ 31KHz , VGA 31KHz, SCART, CVBS/SVideo.
        SCROLL LOCK            -Activa o desactiva el modo Cassette.
        SHIFT + F12            -Modifica la configuración del SLOT 1:
                                  externo/SCC+.
        SHIFT + SCROLL LOCK    -Modifica la configuración del SLOT 2:
                                  externo/ASCII8/SCC+/ASCII16.
```

### MSX2PACK v3.0

* Versión para MSX2 (según el OCM)
* Arranca el *autoexec.bat* que lanza el menú (m2.bat). Para salir, tecla *M*.

### MSX1PACK v3.0

* Versión del OCM para MSX1

### SCC Music

* Desde el *mm* y dentro de la carpeta MUSICDSK
* picturedisk 3 o, Fuzzy Logic SCC Music disk ([SCCFUZZY.DSK](https://www.msx.org/downloads/music/disks/scc-musix-disk))
* Fac Music ([FACMUS1.dsk](https://www.msx.org/downloads/music/disks/fm-pac-library-1))

### Ianna ROM
```sh
# You have to launch the game with MGLOCM command:
mglocm ianna.rom

# Setup:
SLOT1 MegaSCC+
SLOT2 MegaRam 2MB
```

### Tools

#### [SofaRUN](https://www.louthrax.net/mgr/sofarun.html)

* *AUTOEXEC.BAT* Example:
```sh
     ver
     FAT16.COM
     rem set expert=on
     set HELP=\HELP
     set TIME=24
     set path=A:\ A:\COMPRESS A:\MGS A:\PLAYERS A:\SCSAVERS A:\TEXT A:\TOOLS A:\UTILS A:\VIEWERS
     rem SR.BAT
```
 > · Remove the line FAT16.COM if you only have FAT12 partitions or if you use Nextor.

 > · The line with "set path" allows you to indicate the folders that contain your main command files. Thus these commands can be entered without indicating the path. Change the paths of this line according to your configuration.

 > ·  Remove "rem " to the last line if you prefer an auto execution of SofaRun.

* *SR.BAT* Example:
```sh
     path + A:\SOFARUN
     SR.COM /S /I
```

### ROMs

* [MSX2+ DSK](https://download.file-hunter.com/Games/MSX2%2B/DSK/)
