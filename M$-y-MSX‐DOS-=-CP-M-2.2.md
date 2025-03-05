## M$ y MSX-DOS = CP/M 2.2
* [Link](https://telegra.ph/M-y-MSX-DOS--CPM-22-05-22)

### MSXDOS

1. En MiSTer, cargar el core [MSX1](https://github.com/MiSTer-devel/MSX1_MiSTer/blob/MSX2/releases/MSX1_20230203.rbf) de Fabio Belavenuto (23.02.03) portado por Molekula.

2. Configurar como:

       MSX type: MSX2
       SLOT A: ROM
       Mapper type: ASCII16
       SRAM size: 16kb
       SLOT B: ROM
       Mapper type: AUTO

3. Dentro de Advanced Settings, en la Main ROM, meter la del Philips:

       vg8240_basic-bios2.rom

4. En la Ext (sub): vg8240_msx2sub.rom

5. Y en la del disk: vg8240_disk.rom

6. Cargar la rom msxdos22.rom en el SLOT A

7. Cargar el discom msxdos24.dsk en el drive A:


### CP/M 3 (PLUS)

1. Dejar el slot A como ROM, y cambiar el Mapper tape a Linear (aunque no es necesario).

2. Mantener las 3 ROMs del Philips VG8240. Arrancará con el Basic v.2 y la ROM del Disk v1.0

3. Montar en el unidad A: CPM3.DSK (Puede que sea necesario hacerle un reset).

4. CP/M Plus de Digital (RVS Alemán - Oficial), MASTER.DSK o DEVTOOLS.DSK:

Opción: Subir la RAM a 512 (en el OSD de la MiSTer)


### Commandos

       set prompt on
       mode 80

* Crear unidad virtual

       ramdisk 128
       h:

* Ir a BASIC (desde MSX-DOS)

       basic

* Ir a MSX-DOS (desde BASIC)

       call system

* Desde BASIC

       call mkdir ("dir_name")


### Links

* Core oficial (1chipmsx) - https://github.com/MiSTer-devel/MSX1_MiSTer/blob/MSX2/releases/MSX1_20230203.rbf
* Core Molekula (devel test) - https://github.com/MiSTer-devel/MSX1_MiSTer/tree/MSX2test/releases
* Core Fabio Belavenuto - https://github.com/fbelavenuto/msx1fpga

### Biblioteca MSX2
* http://msx2.org/Biblioteca/Programas%20MSX/
* http://msx2.org/Biblioteca/Programas%20MSX/MSX-DOS/
* http://msx2.org/Biblioteca/Programas%20MSX/CPM/
* http://msx2.org/Biblioteca/Juegos%20MSX/MSX-2/_Juegos%20DSK/

### Enlaces RetroWiki
* RetroWiki MSX-DOS - http://retrowiki.es/viewtopic.php?f=106&t=200039388
* RetroWiki CP/M3 - http://www.retrowiki.es/viewtopic.php?f=58&t=200032530
* RetroWiki MSX y CP/M - http://www.retrowiki.es/viewtopic.php?f=58&t=200028666
* RetroWiki MSX y CP/M - http://retrowiki.es/viewtopic.php?f=58&t=100034930
* RetroWiki TurboPascal - http://retrowiki.es/viewtopic.php?t=20002026

### MSX-DOS y TURBO PASCAL
* [https://download.file-hunter.com/OS/MSXDOS/MSX-DOS%201%20original%20versions/](https://download.file-hunter.com/OS/MSXDOS/MSX-DOS%201%20original%20versions/msxdos103-111tp%20clean.zip)
* https://download.file-hunter.com/OS/MSXDOS/MSX-DOS%201%20original%20versions/msxdos103-111tp%20clean.zip

* Core MSX1 by Fabio Belavenuto ported to MiSTer by Yo_Me and Benitoss - https://misterfpga.org/viewtopic.php?t=820

* https://www.zxuno.com/forum/viewtopic.php?t=2080

### Tool E.A.S.E. (Desktop w/Mouse)

       E.A.S.E. - Philips Desktop (1988)(Philips)(M5)[mouse]


### Como montar imagenes VHD (último core de Molekula, test del 14 de Junio 2023)

       1. SLOT A: MegaFlashROM SCC+ SD
       2. SLOT B: Nothing
       3. Load FW PACK *.MSX: CART_FW_EN.MSX
       4. Load ROM PACK *.MSX: Philips_NMS_8245.MSX (o Philips_VG_8240.MSX)
       5. Load SD card *.VHD: Seleccionar la imagen .VHD (la modificada para MiSTer)
       6. Reset (si fuera necesario) o Save settings.

* Una vez arranque 'MSX One Chip SD Card Image Ready to use (DrWh0)', aparecerá el MultiMente, dar a la letra L, e indicar que quieres ir a la unidad B, y ya saldrá el contenido del VHD.

* Imagen: MSX_OneChip_SD_Card_Image_Ready_to_use_DrWh0_MiSTer (FAT16 06)

       $ fdisk -l ./MSX_One_Chip_SD_card_drWh0.vhd

La salida mostrará que la imagen está en el formato de FAT16

       06 FAT16!!!


### ROMs
* https://www.patreon.com/posts/msx1-and-msx2-84442453
* Last Core by N.Abril - https://www.patreon.com/posts/msx1-msx2-alpha-84607866
* Last Posts - https://www.patreon.com/noemiabril


### VHDs Links
* https://archive.org/download/direct-boot-vhd
* https://archive.org/details/bootVBS