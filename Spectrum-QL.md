```sh
Memoria:         Por defecto, 128KB, reales 64KB libres
Alamcenamiento:  Disquetes de 720 (lo normal), también 1.44 y 2.88MB
                 Microdrives 
```

### QXL distro (by Titox)

* OSD config
```sh
CPU speed:         QL
RAM:             640k
```

* Mount HD image *.WIN
```sh
# Select "Mount HD image *.WIN" from OSD and
# mount titoQXL_tx_MiST_V1.win image
# and select "Reset & unload MDV"
```

* Demos
```sh
Toolkit II v2.36 QJUMP/M.LKilgus
dir win1_
  lrun win1_boot_demos
```

* QLCommander2
```sh
Toolkit II v2.36 QJUMP/M.LKilgus
lrun win1_boot_QLC
```

* Juegos
```sh
Toolkit II v2.36 QJUMP/M.LKilgus
lrun win1_boot_juegos
```

* Pointer Environment
```sh
Toolkit II v2.36 QJUMP/M.LKilgus
lrun win1_boot_PE
```
### Comandos
```sh
CTRL + ESPACIO: Sale de la ejecución del programa
CTRL + :
F5:
```
```sh
Primer arranque: F1 -> Monitor
                 F2 -> TV
```

### Entorno

<p align="left">
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/2d1779bf-9960-47f5-871b-b7ba46769ef3" width="500" title="Framework">
</p>

* Pantalla color Blanco (canal #2): Ejecución de los comandos
* Pantalla color Rojo (canal #1): Canal por defecto del resultado de la ejecución de los comandos
* Pantalla color negro (canal #0): Introducción de los comandos (cursor)

```sh
dir
ed   (edit)
dir #4   : Saca por el canal indicado la ejecución del comando dir
dir #2
dir #0
```
NOTA: canal por defecto #1

* Ejemplos de tramado:
```sh
paper #1 2,0          (#1: indica el canal; 2: rojo, 0: negro - Trama de negro y rojo)
cls
paper 2,0,1           (trama horizontal)
cls
paper 2,0,2           (trama vertical)
cls
paper 2,0,0
cls
```

### Instrucciones de carga
```sh
# Carga el porgrama en memoria
load

# Carga y ejecuta el programa
lrun

# Muestra el listado del programa cargado en memoria
ed

# Borra el programa de la memoria
new

# Pasa al modo TV de 8 colores
wtv mode 8            (wtv 8)

# Salir del programa en ejecución
CTRL + ESPACIO
```

```sh
wtv 8
lrun acidbase_bas

lrun crash_bas
```
### Imagen win1.win
```sh
ql01.img
```

### Links

* [QL Software Collection](https://archive.org/details/ql-software)

* [Sinclair QL: Pequeña recopilación/distribución para QubIDE, QL-SD y FPGAs](https://retrowiki.es/viewtopic.php?f=98&t=200040162)
* [QL_ES pack](https://javguerra.github.io/QL_ES_pack/)

* [Taller de introducción al QL (YouTUBE)](https://youtu.be/TNg55RZQDZo)
* [Imagen .img del Taller](https://javguerra.github.io/QL_ES_pack/docs/taller_ql.img)

* Emulador Online
[SQLux](https://sqlux.qlforum.co.uk/)
