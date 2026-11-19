
### Cores

* [Calypso by @teiram](https://github.com/teiram/calypso-ports/tree/master/imsai8080)
* [Poseidon](https://github.com/Maverick-Shark/imsai8080)

### HowTo

Typical usage sesion:

* Set the address switches to the address F800 (pressing 1,2,3,4,5)  
* Press EXAMINE to jump to that address (key A). You should see the value F3 on the data bus.  
* Press RUN to start running at the current examined address (key F). The console should show the MEMON/80 banner.  
* Mount a bootable disk on drive 0, and boot from the monitor (command BO). To do that you need to switch the keyboard to the console (Control-F1)  

#### Instruciones

Méter la dirección F800 en el panel,  
Pulsando las teclas 1, 2, 3, 4 y 5.  
Eso activa los cinco bits altos (Address Bus).  
Luego EXAMINA (letra A) y EJECUTA (letra F)  

Debería salir el prompt:  
```
Nemon/80 3.06 by M.Eberhard
RAM: FF8F
>
```

Luego cambias al PROMPT con CTRL+F1

### CP/M Commands

```
A> STAR DSK:
```
```
A> MBASIC
Ok
RUN "MYPROG.BAS"
```

### Links

* [imsai z80 pack software (z80pack)](https://www.icl1900.co.uk/unix4fun/z80pack/#download)  

- [imsai CP-A Board](https://www.parastream.com/imsai/boards/cp-a-r.aspx)  
- [IMSAI  8080 replica (The High Nibble)](https://thehighnibble.com/imsai8080/)  

* [WarGames game (BASIC & CP/M)](https://github.com/zompiexx/wargames/tree/main/BASIC)  

- [The WarGames - imsai8080](https://www.imsai.net/the-wargames-imsai/)  
- [WarGames movie (USA 1983)](http://pc-museum.com/046-imsai8080/wargames.htm)  

* [CP/M Commands](https://www.trs-80.com/sub-reference-dos-cpm.htm#CPMCommands)  

