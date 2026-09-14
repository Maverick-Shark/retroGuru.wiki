## ZXTRES++
<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/d9697362-44ba-44ff-8009-ea7d111254d4" width="450" title="ZXTres++">
</p>

## Modo ZXTRES
* BIOS - Desde el modo MiST, seleccionar el core ZXTRES y seguidamente mantener apretado la tecla F2
* Menu ESXDOS - Desde el modo MiST, seleccionar el core ZXTRES y una vez arrancado el core por defecto, apretar la tecla F5. Aparecera el navegador del ESXDOS.

- NOTA: Para arrancar cores .zx3 y .bit, lanzarlos desde el navegador del ESXDOS seleccionando el fichero .zx3 o .bit y Enter.

* Teclas de función:

| PC Key | ZX |
| --- | --- |
| F2 | BIOS |
| F5 | Menu ESXDOS |
| F10 | GRAPH |
| ESC | BREAK |
| Bloq Despl | 15 KHz |

* SOFT RESET: CTRL + ALT + SUPR
* HARD RESET: CTRL + ALT + Back SPACE
* NMI CALL:   CTRL + ALT + F5
 
### Keyboard (Key mapping)

<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/bee05a8d-e48e-4644-93fa-a04e6b2ed881" width="700" title="Keyboard">
</p>

## Firmware
* [MiddleBoard r11](https://github.com/zxtres/cores/blob/main/_MiddleBoardFirmware/rp2mb-r11upg.zip)
* [MiddleBoard r12](https://github.com/zxtres/cores/blob/main/_MiddleBoardFirmware/rp2mb-r12upg.zip)

- [Releases](https://github.com/ZXMicroJack/mist-firmware-rp2040/releases)

### Cómo actualizar la Middle Board (0202)

* Para la Middle Board dual (mb2):
<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/f0abee25-e21c-475b-9bf1-0a9602bd0322" width="350" alt="MB2" title="MiddleBoard dual">
</p>

```sh
1. Descomprimir el .rar en la raiz de la microSD copiando el directorio BIN (que contiene los ficheros MBUPD, MBINFO y el dir BPLUGINS) además del UPG2MIST.TAP
2. Copiar también el contenido de la carpeta MiST (OJO!!! no la carpeta, el contenido) en la raiz de la microSD
3. Ejecutar el ficehro UPG2MIST.TAP desde el menú (tecla F5) del EsxDOS
4. La MB se actualizará en 4 pasos
5. Una vez finalizado, se reiniciará arrancando el menu típico de la MiST
```

* **NOTA:** Para volver a la ZXTres, ejecutar el core ZXTRES


### MB2 Version 0203 (v2.3) y siguientes
```sh
1. Copiar RP2MAPP.BIN y RP2UAPP.BIN (mist-zx3-fw-only-mb2-0203.zip) en la raiz de la SD
2. Arrancar el core ZXTRES
3. Saltamos al modo BASIC pulsando la tecla ESC (este paso puede que no sea necesario)
4. Ejecutar: .mbupd rp2mapp.bin
5. Ejecutar: .mbupd rp2uapp.bin
```

### Legacy mode (no OSD menu)
* It will start in ZX mode

1. Rename MiST folder
2. Rename BOOT.BIT file

* **NOTE 1:** ZXTRES++ without microSD boots in legacy mode after 8-10 seconds.
* **NOTE 2:** Rename ZXTRES.BIT file to BOOT.BIT, it'll start ZX core.

### ZXTRES mode - FLASH
* Para cargar un fichero ZXTRES_32.ZX3 en la FLASH
1. Arrancar el core ZXTRES y acto y seguido, mantener la tecla **/** (division) del teclado numérico. 
2. El core arrancara en modo **root** (se pondra durante la carga del core un instante el fondo rojo).
3. Apretar la tecla **ESC** para saltar al modo esxdos de ejecución de comandos.
4. Lanzar el comando **.upgrzx3** (desde el esxdos).
```sh
   .upgrzx3
```

* **NOTA:** El fichero ZXTRES_32.ZX3 contiene una lista de cores (previamente creada) para ser flasheado en la SPIFLASH

### ZXTRES mode - BIOS
* Para entrar en la bios, durante la carga del core ZXTRES, mantener la tecla de función **F2** apretada.

### MiDi
<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/5ccba0ed-719d-4377-8541-0a09521dcb00" width="450" alt="MB2" title="MiDi">
</p>

## ZXTres Downloader
* [ZX3_Downloader.py](https://github.com/kounch/ZX3_Downloader/blob/develop/ZX3_Downloader.py)
```sh
> python ZX3_Downloader.py -k a200t -m mist
```

## ZXTRES Cores (.zx3 y .bit)
* [Cores](https://github.com/zxtres/cores/tree/main)

## MiST Cores
* [MiST ports](https://github.com/ZXMicroJack/mist-ports/)  

   - Menu  
   - QL  
   - Spectrum
   - ZXTRES  

### Menu MiST
* [MENU MiST](https://github.com/ZXMicroJack/mist-ports/releases)

## Test cores

### Display Port Carta de Ajuste
* [DP Test](https://github.com/zxtres/cores/tree/main/test_carta_ajuste)

### Board Test
* [Board Test](https://github.com/zxtres/cores/tree/main/testplaca)

### Brick Recovery (FLASH)

* **FT232 programmer**

  * ADBUS0 --> TCLK
  * ADBUS1 --> TDI
  * ADBUS2 --> TDO
  * ADBUS3 --> TMS
  * GND -----> GND

**Note:** Do not forget to connect the GND to the board

<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/42a1b251-3eca-4a9a-8b4b-1a72748346de" width="350" title="ZXTres++">
</p>

```sh
  openFPGALoader -c ft232 --detect
  openFPGALoader -c ft232 recovery.bit
```

* [recovery_a200.zip](https://github.com/zxtres/cores/tree/main/recovery)

## Links
* [Firmware releases](https://github.com/ZXMicroJack/mist-firmware-rp2040/releases)
* [How To - Upgrading Firmware](https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Upgrading-Firmware)

- [ZXTRES Wiki benitoss](https://github.com/zxtres/wiki/wiki)

* [Manual](https://zxtres.github.io/wiki/manual_es.html)
* [ZXUNO](https://github.com/zxdos/zxuno/tree/master/doc)
* [Manual ZXUno by @desUBIKado](http://desubikado.sytes.net/zx-uno-faq-version-desubikado/)
* [Manual ZXUno by @desUBIKado (archive.org)](https://web.archive.org/web/20240716030028/https://desubikado.sytes.net/zx-uno-faq-version-desubikado/)

- [How To Unbrick ZXTRES](https://github.com/zxtres/wiki/wiki/How-to-Unbrick-ZXTRES-or-Programming-the-Artix7-Xilinx#use-openfpgaloader-program)