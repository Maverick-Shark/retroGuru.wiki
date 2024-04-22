
### Cómo actualizar la Middle Board (0202)
* Para la Middle Board dual (mb2):
```sh
1. Descomprimir el .rar en la raiz de la microSD copiando los directorios MBUPD, MBINFO y BIN además del .TAP
2. Copiar también el contenido de la carpeta MiST en la raiz de la microSD
3. Ejecutar UPG2MIST.TAP desde el menú (tecla F5) del EsxDOS
4. LA MB se actualizará en 4 pasos
5. Una vez finalizado, se reiniciará arrancando el menu típico de la MiST
```

* **NOTA:** Para volver a la ZXTres, ejecutar el core ZXTRES


### MB2 Version 0203
```sh
1. Copiar RP2MAPP.BIN y RP2UAPP.BIN (mist-zx3-fw-only-mb2-0203.zip) en la raiz de la SD
2. Arrancar el core ZXTRES
3. Saltamos al modo BASIC pulsando la tecla **ESC**
4. Ejecutar: **.mbupd rp2mapp.bin**
```

## Links
https://github.com/ZXMicroJack/mist-firmware-rp2040/releases/tag/v2
https://github.com/ZXMicroJack/mist-firmware-rp2040/wiki/Upgrading-Firmware
