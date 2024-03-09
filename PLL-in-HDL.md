
### Info

* [Wiki- Phase-locked loop](https://en.m.wikipedia.org/wiki/Phase-locked_loop)

### PLL parameters

```sh
Fref = Fin/N 
Fvco = Fin(M/N) 
Fout = Fin(M/(N*C)) 
```
```sh
Fref = Fin/N        = 
Fvco = Fin(M/N)     =  Fref*M
Fout = Fin(M/(N*C)) = (Fref*M)/C = FVco/C = (Fin*M)/(N*C)
```
```sh
objF = ((Fin*(M+Mdec)/(N*C))-Fout)^2 
```

* Example: 
```sh
for (n=1; n<n_max; n++) 
for (c=1; c<c_max; c++) 
for (m=1; m<m_max; m++) 
calculate frequency and compare 
exit if result is ok 
```

* [How to calculate PLL parameters](https://community.intel.com/t5/Programmable-Devices/How-to-calculate-parameters-for-reconfigure-a-pll/td-p/104957)

### Tutorials

* Introduction to FPGA Part 9 - Phase-Locked Loop ([PLL](https://youtu.be/gmaSjyUij9E)) and Glitches | Digi-Key Electronics:

### Links

* [Logic PLL](https://zipcpu.com/dsp/2017/12/14/logic-pll.html)