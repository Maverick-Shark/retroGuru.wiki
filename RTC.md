## Links

* [PCXT rtc.v by @alfikpl](https://github.com/alfikpl/ao486/blob/master/rtl/soc/rtc/rtc.v) **Aleksander Osman**  
* [PCXT rtc.v by @spark2k06](https://github.com/spark2k06/PCXT_MiSTer/blob/26f185fdf459bc513af083be3f9898f3c0296f0d/rtl/KFPC-XT/HDL/rtc.v)  
* [PCXT rtc.v by @somhi](https://github.com/somhi/PCXT_DeMiSTify/blob/main/rtl/KFPC-XT/HDL/rtc.v)  

* [KFPC-XT by @kitune-san](https://github.com/kitune-san/KFPC-XT)

* [RTC8088 board by @spark2k06](https://github.com/spark2k06/RTC8088) **dsclock.asm**  

* [RTC MiSTer PCXT by @spark2k06](https://github.com/spark2k06/RTC_MiSTer_PCXT/)  
* [RTC micro8088 by @wilco2009](https://github.com/wilco2009/RTC_micro8088/)  

---

# 🕒 RTC MSM6242B – Programación en PC XT / DOS

Guía práctica para leer (y mostrar) la fecha y hora desde un **RTC OKI MSM6242B**  
utilizando ensamblador 8088 y `DEBUG.EXE` en DOS real o emulado.

---

## 📘 Descripción general

El **MSM6242B** es un reloj en tiempo real (RTC) compatible con muchos sistemas PC/XT.  
A diferencia del **MC146818** (usado en los PC/AT), este chip **no usa los puertos 70h/71h**.  
En su lugar, tiene **registros mapeados directamente en el espacio de E/S (I/O)**.

Típicamente, las tarjetas RTC para XT usan una **dirección base** como `0x240` o `0x320`.

---

## 🧭 Mapa de registros del MSM6242B

| Registro | Dirección (base + offset) | Descripción           | Formato |
|-----------|---------------------------|------------------------|----------|
| 0         | base + 0                 | Segundos              | BCD      |
| 1         | base + 1                 | Minutos               | BCD      |
| 2         | base + 2                 | Horas                 | BCD      |
| 3         | base + 3                 | Día de la semana      | Binario  |
| 4         | base + 4                 | Día del mes           | BCD      |
| 5         | base + 5                 | Mes                   | BCD      |
| 6         | base + 6                 | Año (00–99)           | BCD      |
| 7         | base + 7                 | Registro de control   | —        |

> 💡 **Nota:** Los valores de tiempo y fecha están almacenados en **BCD**  
> (por ejemplo, `25h` representa 25 decimal).

---

## ⚙️ Acceso típico en PC XT

```
Base = 240h → Registros 240h–247h
```

Para leer los segundos:

```asm
MOV DX,240
IN  AL,DX
```

Para leer los minutos:
```asm
MOV DX,241
IN  AL,DX
```
... y así sucesivamente hasta el registro de año (246h).

```asm
-A 100
MOV DX,240
IN  AL,DX
MOV BL,AL        ; seg
INC DX           ; incrementa en 1
IN  AL,DX
MOV BH,AL        ; min
INC DX           ; incrementa en 1
IN  AL,DX
MOV CL,AL        ; hora
```
