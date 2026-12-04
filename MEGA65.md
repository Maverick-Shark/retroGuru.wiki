### Core
* [Mega65 (Altera) by @benitoss](https://github.com/benitoss/Mega65_Altera)

- [MEGA65](https://github.com/MEGA65/mega65-core)
- [Mega65 by @benitoss](https://github.com/benitoss/mega65-core)

* [MEGA65 for MiSTer by @shaeon](https://github.com/shaeon/MEGA65_MiSTer_ch96)
* [MEGA65 for Chameleon96 by @shaeon](https://github.com/shaeon/MEGA65_MiSTer_ch96) 

- [Yo_Me repo (naeloob)](https://github.com/naeloob?tab=repositories)

### MEGA65 Filehost
* [MEGA65 Filehots](https://files.mega65.org/html/main.php)

### ZXTress++ - Primer arranque

 1. Usad una microSD limpia (en mi caso, de 4GB y formateada en fat32).
 2. Copiad la raiz el fichero **core.bit** (MiST).
 3. Cread el dir mist y dentro copiad el core del **MEGA65** y el fichero **mist.ini**.
 4. Al arrancar, sale el menu OSD, cargad el core del MEGA65 manteniendo la tecla **ALT GR** apretada.
 5. Arranca con el menu de opciones para formartear al microSD, seleccionad la opción 2.
 6. Una vez terminado el formateo, sacad la tarjeta microSD y copiad el contenido del MEGA65 (rom, d81, etc...) en la raiz de la tarjeta.
 7. Copiad también el core.bit y cread la carpeta mist con el core del MEGA65 y el fichero mist.ini cómo antes.
 8. Arrancad la ZXTres con la microSD puesta.
 9. Arrancará automáticamente con el menú de configuración, aceptad la configuración por defecto con la tecla **RETURN**.
10. Finalmente, bootea con el menu de selección de los discos.

* **NOTA:** Seleccionad el disco 1 y la demo A y flipareis !!!


### NeptUNO+ - Primer arranque

 1. Descargad este [archivo](https://t.me/neptuno_plus/1/3981). No lo copies a ningún sitio (de la microSD) aún.
 2. Meted una SD en blanco con solo el core de Mega65 y renombrar el core como "core.rbf".
 3. Al encender la NeptUNO+, el core arrancara automáticamente, antes de que llegue a arrancar, mantened pulsado en el teclado la tecla ALT izquierda.
    - Aparecerá esta pantalla:
<p align="left">
  <img src="https://github.com/user-attachments/assets/379ca400-2cd2-42d1-b87f-8d190d76a99d" width="450" alt="Mega65" title="Start">
</p>

 4. Pulsad la tecla 2. Vereis que en la SD1 aparecen datos.
 5. Seleccionad 1 para la SD1 para formatearla.
    - Y para formatear teclear "DELETE EVERYTHING" y pulsar ENTER.
    - La SD se formateara, el core formatea la SD en 2 particiones, la primera es oculta y es donde se salva la configuracion del core.
    - La segunda particion es visible desde Windows  y MAC.
 6. Cuando termine sacais la SD y apagais la NepTUNO
 7. Meted la SD en vuestro PC o MAC
    - Copiad todos los archivos del fichero SD_Mega65_files_without_ROM.zip (descargado anteriormente) en la raiz de la SD y copiad de nuevo el core renombrándolo como "core.rbf".
 8. Cuando hayais metido todos esos archivos meteis la SD en la NeptUNO+, al encender la NeptUNO+, voala !! ya esta!!!
<p align="left">
  <img src="https://github.com/user-attachments/assets/1416bc72-b965-4249-a492-78090c22d271" width="450" alt="Mega65" title="READY.">
</p>

**NOTAS:** Sólo funciona con un teclado PS2. Es necesario copiar el fichero de la ROM del Mega65 (MEGA65.ROM) en la raiz de la microSD. 


### Demos
* 256 colores: TUTTER, en disco 1, letra F
* BadApple: En disco 3, demo 1, opción 3, MEGapple.

- [MEGApple](https://files.mega65.org?id=2b32fbaf-f78b-47db-b919-564eba9ddab1)

- Demos INTRO Disk #03:
  - MEGAJuggler (es el Juggler de Amiga)
  - Megapoly
  - Megatornado
  - LARVAE - Screen save PET (se mueve con los cursores)
  - Matrix Demo (es Matrix!!!)

### Modo c64
* Demos de 256 colores en modo c64 y con sonido: PANORAMA1.D81 y IMAGETST.D81 (la 3)

1. Desde el MEGA65, MOUNT "PANORAMA1.D81"
2. GO64
3. Are you sure? Le decimos que Y. Salta al modo c64
4. LOAD "*"
5. RUN

* [Getting 256 colour images](https://groups.google.com/g/c65gs-development/c/3oCNm27ulrg)
* [256 colour images](https://c65gs.blogspot.com/2018/01/displaying-256-colour-images-and-16.html)
   
- Volver al modo c65
```sh
  SYS58552
```

### Keys (Key mapping)

| PC Key      | SP Key  | MEGA65    | Function    |
| ----------- | ------- | --------- | ----------- |
| PAGE UP     | RePág   | RESTORE   | Freeze Menu |
|             | -       | \         |             |
|             | ESC     | RUN/STOP  |             |
| WINDOWS     | WINDOWS | C= / MEGA |             |
| ALT R       | Alt GR  |           | Config Menu |
| F1          | | | 40/80 Column Mode
| F3          | | | Directory
| Shift-F3    | | | DIR “*=PRG”
| F5          | | | Forward a Word
| F7          | | | Back a Word
| Shift-F7    | | | Monitor
| F12         | | | Delete
| NUM Lock    | | | Activate WASD Joystick Mode
| @ | ”
| ^ | &
| & | ’
| * | (
| ( | )
| = | -
| [ | @
| ] | *
| \ | =
| ; | :
| ’ | ;
| DEL | ↑
| INS | £

* [Key Mapping](https://github.com/lgblgblgb/xemu/blob/dev/xemu/c64_kbd_mapping.c)

- RESET (MiST): CTRL + ALT + ALT GR 

* Notes:
```sh
Help is F15/16 acts like a function key so on M65 it puts help to screen potentially as a command.

NO SCROLL
Freezes on list - all but C64

Run/Stop RESTORE
As standard

LONG RESTORE (only in which modes)
M65 only (1 second)

Keys in a mode to get all 512 chars on screen at once?
M65 can. 16 bit text mode, 13 bits for char number. Not implemented.

ALT Key
Software only - no functions.

Mega Tab / Control * - matrix mode debugger, machine mode monitor that runs independent of the CPU.

Mega Key + <, > , /, : , ; = gives other chars in M65 only.

Note: International keyboard support for the future.
``` 

### Steps to Copy an SD Card Disk Image to a 3.5” Floppy Disk

* Below are the succinct steps:

1. Insert a 3.5” floppy disk into the MEGA65 floppy drive bay. The disk does not need to be formatted.
2. Use the MOUNT command to mount the 3.5” floppy disk to unit/drive 8 (the default)
3. Insert an SD Card into the MEGA65 that contains the disk image you want to copy to the 3.5” floppy disk.
4. Use the DIR U12 command to list the contents of the SD Card on the MEGA65.
5. Use the MOUNT <FILENAME>,U9 command to mount a disk image from the SD Card to unit/drive 9.
6. Use the BACKUP U9 TO U8 command to copy the SD card disk image contents to the 3.5” floppy disk. This process will take a long time and there’s no visual sign. Be patient.
7. Verify the contents on the 3.5” floppy disk using the DIR command.


### Commands
* Extended COPY command:
```sh
  COPY U8 TO U11         :REM COPY ALL FILES
  COPY “T*”,U9 TO U8     :REM COPY FILES STARTING WITH ‘T’
  COPY “FROG”,U8 TO U9   :REM COPY SINGLE FILE
```
* Wide mode for CATALOG, DIR, $
```sh
  CATALOG W
  DIR W
  $ W
```
* List
```sh
  LIST P            : Lista el programa en Basic por tramos
```
* Mode 40/80 columns
```sh
  MODE 40           :switches to 40 column mode
  MODE 80           :switches to 80 column mode
```
*  SPEED
```sh
  SPEED 1           : Cambia la velocidad de la CPU a 1 MHz
  SPEED 3           : Cambia la velocidad de la CPU a 3.5 MHz
```
* Test
```sh
  TEXT x,y,value[,flag]
```
Set character at x,y to value (if flag == 1 or flag is missing)
Set color attribute at x,y, to value (if flag == 2)

```sh
  RTEXT(x,y,flag)
```
Returns char value at position x,y (if flag == 1)
Returns color attribute at position x,y (if flag == 2)


### Games
* [Hibernated 1](https://8bitgames.itch.io/hibernated1)
* [Hibernated 1 Director Cut](https://www.polyplay.xyz/Hibernated-1-Directors-Cut-MEGA65_1)


### Links
* [Mega65 Public ROM](https://github.com/MEGA65/mega65-rom-public/blob/main/CHANGELOG.md)

- [Files Mega65](https://files.mega65.org/)
- [Mega65 Welcome Guide (PDF)](https://files.mega65.org/files/m/mega65welcomeguide_nTGQcU.pdf)
- [Welcome Guide (PDF)](https://files.mega65.org/files/m/mega65welcomeguide_RKhnNO.pdf)

* [Copy Disk Images](https://retrocombs.com/copy-mega65-disk-image-to-floppy)

- [Using Disk](https://dansanderson.com/mega65/welcome/using-disks.html)
- [Disk Images](https://dansanderson.com/mega65/welcome/try-this-first.html#disk-images)
- [c65 disk (lha)](https://www.commodore.ca/manuals/funet/cbm/c65/index.html)
- [c65 Zimmers (demos)](https://www.zimmers.net/anonftp/pub/cbm/c65/index.html)

* [cbmconvert](https://dansanderson.com/mega65/welcome/using-disks.html)
* [Commodore Software - Disk Tools](https://commodore.software/index.php/downloads/category/80-disk-file-transfer-tools)

- [MEGA65 ROM History (versions)](https://www.m-e-g-a.org/mega65-rom-history/)

* [archive.org](https://archive.org/download/mega65)
* [mega65r6](https://web.archive.org/web/*/https://files.mega65.org/*)