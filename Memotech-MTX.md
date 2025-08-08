### Cores

* [Rememotech (MiSTer) by @rampa069 & @yo_me](https://github.com/RW-FPGA-devel-Team/Rememotech-Mister/) (RW-FPGA-Dev-Team, with Debugger)
* [Rememotech (Senhor) by @Turri21](https://github.com/turri21/Rememotech-Senhor)
* [Rememotech (Poseidon) by @Turri21](https://github.com/turri21/Rememotech_poseidon-ep4cgx150)

- [MTX512 (Poseidon) by @Turri21](https://github.com/turri21/MTX512Cal_poseidon-ep4cgx150/)
- [MTX512 (Retrocrypta)](https://github.com/retrocrypta/MTX512Cal_poseidon-ep4cgx150)
- [MTX512 (NeptUNO) by @Turri21](https://github.com/turri21/MTX512-neptuno)

* [Rememotech (Altera DE1)](http://www.nyangau.org/rememotech/rememotech.htm) (Original development from Andy.Z.Key)

### Foros

* [Rememotech MTX ported to MiSTer by retrovader [Yo_Me]](https://misterfpga.org/viewtopic.php?t=248)
* [Memotech MTX Core "Rememotech"](https://misterfpga.org/viewtopic.php?t=9118)

- @nml32 posted a video some time back which you may also find helpful: https://m.youtube.com/watch?v=jDNdzK2SNRI&t=16s


### Crear un disco

```sh
copy /b sddisc.bin + sddisc2.bin MTXSD.img
```

Y renombrar a .vhd

Una vez concatenados, se tendrán dos discos, el disco B: y el disco C:

Si no se concatenan, se tendrá unicamente un disco, por lo tanto será el disco B:

### NOTAS

1. Se pueden concatenar hasta 8 discos de 8 MegaBytes cada uno, haciendo un total de 64MB.

2. Serán asignaciones en HEX:

     El disco B será de tipo 18 (1)

     El C tipo 19 (2)

     El D tipo 1A (3)

     El E tipo 1B (4)

     Y los 1C (5), 1E (6), 1D (7) y 1F (8) los tienes que asignar como desees.

     Con 4 particiones de 8 MB en CP/M vamos que chutamos. Para todo ello utiliza el comando RECONFIG

### CP-M

* Boot desde el disco del CP-M (.VHD)
* Una vez cargado el .vhd, seleccionar **Video Out: 80Col** seguido de un **Reset** desde el menu OSD

<p align="left">
  <img src="https://github.com/user-attachments/assets/ffb24cbe-de22-4107-89ea-984258c7a823" width="550" title="CP-M">
</p>

### Comandos CP-M

```sh
A> RECONFIG B:18
A> MTX
// y reset desde el OSD, el drive A: quedará mapeada la partición B:)
A> RECONFIG
// Mostrará con configuración actual del Drive A:
A> DIR
A> PACMAN
// Arrancará el juego PacMan
```

```sh
A>b:
B>dir
B>pacman
```

#### Memotech

```sh
A> RECONFIG C:19
A> MTX
// Reset en el OSD para que haga el boot del Memotech (salimos del modo CP/M)
```

* En modo Memotech, bajar la velocidad de la CPU (Cpu Mzh: en el menu OSD) a **4.1666** 
* Seleccionar **Video Out: VDP** en el menu OSD

- Para volver al modo CP/M, seleccionar **Video Out: 80Col** seguido de un **Reset** desde el menu OSD

```sh
B>mtxl
```

<p align="left">
  <img src="https://github.com/user-attachments/assets/b7735de1-6dca-4cbb-aa01-611f60a83015" width="550" title="MTX">
</p>

```sh
ROM5
USER DIR
```

#### Carga de un fichero .MTX desde CP/M:
* Desde el modo CP/M
```sh
A>B:
B>DIR *.MTX
B>RETAPE MM.MTX 0
// Cargamos el Manic Miner
B>MTXL
// Saltamos al Memotech
```
* Seleccionar seleccionar **Video Out: VDP** desde el menu OSD
* Entrará al Memotech y lanzamos el Manic Miner:
```sh
LOAD "MM"
```
