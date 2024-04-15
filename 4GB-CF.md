### 4 GB CompactFlash card-image for Amiga

Source: http://www.dig-id.de/?p=277
https://web.archive.org/web/20210419194339/https://www.dig-id.de/?p=277

This tutorial is showing you how to create a fully partioned Amiga CF-card in about 10 minutes from scratch. The process will involve using a Windows-based disk image tool and writing a prepared image-file directly to the CF-card. The resulting card contains four empty Amiga partitions that have been set to the correct MaxTransfer of 0x1fe00 and formatted with PFS3 AIO. The resulting card is known to work in WinUAE and on real Amigas.

**Introduction:**

So when you are [digging out the miggy](https://www.youtube.com/watch?v=DWufJiw3qJQ&feature=youtu.be&t=1m36s), like I did during the past festive season, you might feel the desire to put in a CompactFlash (CF) as a hard-drive, at least if you have an internal IDE-connector that is. CF to IDE adapters come cheap and in different sizes, and so do the cards. There are many guides available on how to set it all up correctly, applying different tricks of the trade here and there. The only problem is that it all might get a bit fiddly, which is why I wrote this post.

I have spent several evening checking cards of different sizes and in different configurations of file-systems and partition sizes. To make life a little easier, I documented the process and took an image of the resulting setup that worked best for me using a Windows-based freeware tool.

I am sharing the image-file in this post under the intent that it might be useful, but without warranty of any kind. Following my instructions should not be complicated, but basically use your brain and do everything at your own risk.

**Prerequisites:**

* A Windows machine with an attached or built-in CF-reader
* 4 GB CF-Card (ideally SanDisk which is what I used)
* [HDD Raw Copy Tool](http://hddguru.com/software/HDD-Raw-Copy-Tool/) from HDDGuru
* The prepared [image-file](http://www.dig-id.de/amiga/2014_12_26-cf-4gb-pfs3.zip)

**How to create an Amiga-compatible 4 GB CF-card (the card’s original content will be overwritten, naturally):**

* Insert your 4 GB CF-card into the PC
* Start HDD Raw Copy Tool
* Follow the instructions laid out in the gallery below (basically: select SOURCE from unzipped image-file, select TARGET to your CF-card, hit START, wait ~10 minutes)
* Also in the gallery: how to mount the newly prepared CF-card in WinUAE

<p align="center">
  HDD Raw Copy Tool: Select SOURCE from file.<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/13515eec-4361-4402-9741-b5802aaa933f" width="450" title="HDD Raw Copy Tool">
</p>

<p align="center">
  Select the downloaded and unpacked *.imgc file.<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/13515eec-4361-4402-9741-b5802aaa933f" width="450" title=".img file">
</p>

<p align="center">
  HDD Raw Copy Tool: Select TARGET (the CF-card)<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/540aadb3-855f-484c-a52e-48133f120e88" width="450" title=".img file">
</p>

<p align="center">
  Double-check SOURCE and TARGET, then hit START<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/3f95d3eb-38f3-4d93-9444-b7a7eb7ab941" width="450" title=".img file">
</p>

<p align="center">
  Again, double-check, then hit JA/YES (whatever in your language)<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/90c9f709-ae62-495b-81dc-0d85dc644423" width="450" title=".img file">
</p>

<p align="center">
  Writing will take about 10 mins.<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/3c356786-3015-4589-984c-ae67d0f24b24" width="450" title=".img file">
</p>

<p align="center">
  When 100% complete, close the program<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/a4228a09-acd6-44bf-a0e1-64c9584d0aab" width="450" title=".img file">
</p>

<p align="center">
  WinUAE: goto CD & Harddrives -> Add Hard Drive<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/5172fa4d-117d-440d-a861-f17dc37005a8" width="450" title=".img file">
</p>

<p align="center">
  From the Harddrive Settings drop-down, select your CF card which has about 4 GB and a “RDB”<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/2a926d34-b54c-4e7f-9f18-1be5bf01f0e2" width="450" title=".img file">
</p>

<p align="center">
  WinUAE: Boot with your favourite flavour (here 3.1 on 68000) and you should have four new drives available from the CF-card. Enjoy!!<br>
  <img src="https://github.com/Maverick-Shark/retro/assets/10196716/2ceb4785-8f2b-4e12-a9d0-f05082b3e169" width="450" title=".img file">
</p>


**Final notes:**

1. The described process works flawlessly for me on a current Win7 64 Bit machine. Actually, I just redid it before writing this tutorial to make sure the given information is as correct as possible.

2. The resulting CF-card works under emulation in WinUAE with 68000 or higher CPUs, as well as on my real A1200.

3. All drives are formatted with [PFS3 AIO](http://eab.abime.net/showthread.php?t=66561), which should work on any Amiga.

4. MaxTransfer 0x1fe00 has been set on all partitions.

5. The card is partioned into four drives:

```sh
     OS1 (~250 MB, put your main OS here)
     OS2 (~250 MB, put your alternative or recovery OS here, switch from boot-menu when needed)
     Work (~500 MB, put your programs here)
     Big (~3000 MB, put your data and games here)
```

6. I found SanDisk 4 GB cards to be painless and they are what I have used (tested with “SanDisk Ultra” and “SanDisk Extreme III”, image and process works on both).Cards might have a few sectors more or less, which was not a problem when I tried it, but your mileage might vary.

7. You don’t have to buy the faster cards, as the Amiga’s IDE-controller is the bottleneck anyway

8. The setup of the card is partially based on the excellent German tutorial by [Kai Scherrer](http://www.kaiiv.de/a1200/). His description of how to use the Windows-based diskpart was especially helpful to me.

For me, setting up a CF-card for Amiga-use is now quick and easy and I hope you can agree. Enjoy!

### Link
https://telegra.ph/4-GB-CompactFlash-card-image-for-Amiga-08-18
