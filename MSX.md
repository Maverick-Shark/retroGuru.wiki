
## Cores

[BigMiST](https://github.com/BigMist/msx1fpga) (Poseidon, SiDi128 y NeptUNO+) - Tribute to fbelavenuto & desUBIKado

**MiSTer**

[MSX1 MiSTer (tdlabac)](https://github.com/tdlabac/MSX1_MiSTer/tree/main/releases)

[MSX1 MiSTer (by neurorulez)](https://github.com/neurorulez/MSX1_MiSTer)

[Core oficial (1chipmsx)](https://github.com/MiSTer-devel/MSX1_MiSTer/blob/MSX2/releases/MSX1_20230203.rbf) - MSX1_20230203.rbf

[MSX2 Core](https://github.com/MiSTer-devel/MSX1_MiSTer/tree/MSX2test/releases) -> [MSX1_20230203.rbf](https://github.com/MiSTer-devel/MSX1_MiSTer/blob/MSX2/releases/MSX1_20230203.rbf)

[Molekula (dev test)](https://github.com/MiSTer-devel/MSX1_MiSTer/tree/MSX2test/releases) -> MSX1_20230306.rbf


## ROMs

[MSX1 ROMs - Philips VG 8020](https://www.planetemu.net/roms/msx-bios)

## CP/M (MSX-DOS)

M$ y MSX-DOS = CP/M 2.2
https://telegra.ph/M-y-MSX-DOS--CPM-22-05-22

En MiSTer, usar core MSX1 de Fabio Belavenuto (23.02.03) portado por Molekula.


## Turbo Pascal

https://msx2.org/Biblioteca
```sh
tpascal.img
turbo-pascal-3.01a -> renombrar a .dsk
```
https://turpas3.angelfire.com/Sp/readme.txt


## Forums
[Nueva actualización del core MSX1 (versión 1.3)](https://www.zxuno.com/forum/viewtopic.php?f=53&t=2883#p25833)
[Core MSX1 by Fabio Belavenuto ported to MiSTer by Yo_Me and Benitoss](https://misterfpga.org/viewtopic.php?p=6350&sid=dc9e83c0c3de923705b458035b567e1c#p6350)


## Crear .vhd files

openmsx.org

Un vhd es un container basicamente puedes crearlo incluso en Windows pero tienes que formatearlo en fat16, si lo haces en fat12 solo seran 33 megabytes

Mira si arrancas en msx-dos (es como el msdos) haz esto:

"basic"  (Esto te manda al msx-basic sin comillas)

Y en el basic del msx puedes cambiarlo poniendo:

"VDP(10)=0"  (creo que era 0 si no pues cambia a 1 XD de nuevo sin comillas)

Y luego teclas:

" _system" (o "call system" que hace lo mismo)

Eso te devuelve al msx-dos y luego ejecuta la demo.

En ese core no lo he probado pero asi es como funciona en ms.
