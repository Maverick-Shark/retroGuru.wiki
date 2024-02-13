### ROMs

* ROMs MSX
```sh
        SVI 738
        hb-55p basicbios1
        mpc100 basicbios1
```

### ROMs Juegos

* [Games MSX1](https://download.file-hunter.com/Games/MSX1/ROM/)
* [Iga Ninpouchou 2 (Zemina)](https://download.file-hunter.com/Games/Korean/Zemina%20-%20Saehan%20Sangsa/Iga%20Ninpouchou%202%20(Zemina).rom)

* Para hacerse una ROM de hasta 48K sería:
```sh
# cat CBIOS_16k_baja.rom rom_de_msx.rom > rc_nombre.rom
```

### MSX

1. Arrancar el core RC2014 en Poseidon

2. Seleccionar el modo 80 columnas en 'Boot Switches' desde el OSD
```sh
        Slice:           0
        Device:       Hard
        Unit:         Disk
        Boot:         Menu
        Console:   Primary
        Device:        CRT                // Seleccionar CRT
        Reset
```
3. Saltará al modo VDP (TMS).

4. Cargar por ejemplo, la ROM de un SVI738

5. También podemos probar la ROM de un HB-55, entre otras.

### Prueba de sonido

* Seleccionar cómo Internal la entrada AY-3-8910 en el OSD (Hardware options) y ejecutar
```sh
        play "cde"
        Ok
```

### Commandos

* Saltar al modo 40 columnas
```sh
        width 40
```
