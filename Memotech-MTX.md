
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


### Comandos

```sh
A> RECONFIG B:18
A> MTX
// y reset desde el OSD, el drive A: qeudará mapeada la partición B:)
A> RECONFIG
// Mostrará con configuración actual del Drive A:
A> DIR
A> PACMAN
// Arrancará el juego PacMan
```

```sh
A> RECONFIG C:19
A>  MTX
// Reset en el OSD para que haga el boot
```
