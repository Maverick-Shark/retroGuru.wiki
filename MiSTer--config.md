
### Audio: i2s or Sigma

<p align="left">
  <img src="https://github.com/user-attachments/assets/97017924-4539-489b-ab03-cb44cfed74ad" width="500" title="I2S">
</p>

* NOTE: Put SW0 ON to enable I2S sound.

### Disable 24bit DAC (old MiSTer addon without 24bit support)
<p align="left">
  <img src="https://github.com/user-attachments/assets/e8316679-97b4-44af-9902-e2be9a04888a" width="350" title="Framework">
</p>

* NOTE: Put SW2 OFF (24 bits DAC boards). Sorgelig added a new option to the latest framework (menu_20240320.rbf), where you can turn on DIP switch SW2 on the DE10 to disable the 24-bit DAC giving better compatibility to all IO boards that don't have a 24-bit DAC. This core included code for the new 24-bit video DAC module. The 24-bit DAC makes use of the old Secondary SDCard signals.
* INFO: See [JammixO](https://twitter.com/jammixo) on X.

### Enable dual SDRAM

<p align="left">
  <img src="https://github.com/user-attachments/assets/d01a47bb-d0ad-4ce4-940b-8908d2619b25" width="500" title="SDRAM">
</p>

<p align="left">
  <img src="https://github.com/user-attachments/assets/4585bbf2-4a21-4616-ad40-69dfc469d8bd" width="500" title="SW3 ON">
</p>

* INFO: https://misterfpga.co.uk/dual-sdram-mister-fpga/

