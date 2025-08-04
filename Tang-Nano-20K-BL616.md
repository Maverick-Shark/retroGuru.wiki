
## Firmware Installation BL616 µC

**Links**
* https://github.com/harbaum/FPGA-Companion/wiki/Versions_TangNano20k
* https://wiki.sipeed.com/hardware/en/tang/common-doc/update_debugger.html

**Programmer Toolset**

* [BouffaloLabFlashCube Version 1.1 for *_cfg.ini](https://github.com/harbaum/FPGA-Companion/wiki/.assets/bouffalo_flash_cube-1.1.zip)
* [BouffaloLabDevCube Version 1.9 for single *.bin](https://dev.bouffalolab.com/media/upload/download/BouffaloLabDevCube-v1.9.0.zip)

### Boot Mode Activation

<p align="left">
  <img src="https://github.com/user-attachments/assets/936c7396-3fc8-4c67-9ce8-828cfcb299c6" width="450" title="Tang Nano 20K">
</p>


### Flash Process

Select .bin file -> Refresh COM ports → Select Port/SN → Open Uart → Create & Download

<p align="left">
  <img src="https://github.com/user-attachments/assets/0180f304-bfa6-43c0-bacf-d1ce05be9978" width="650" title="Bouffalo Lab Dev Cube">
</p>

Select .ini file -> Refresh COM ports → Select Port/SN → Download

<p align="left">
  <img src="https://github.com/user-attachments/assets/3736637a-b7de-466f-b0a5-b9b37cd985b4" width="650" title="Bouffalo Lab Flash Cube">
</p>


Confirm success screen:

<p align="left">
  <img src="https://github.com/user-attachments/assets/f8ae22df-2090-482a-b33d-df7cd8f27693" width="650" title="Bouffalo Lab Flash Cube Done">
</p>

Green status indicates successful programming