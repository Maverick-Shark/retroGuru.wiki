## HowTo DeMiSTify -  A new Guide!!!

[DeMiSTify](https://github.com/robinsonb5/DeMiSTify) is a procedure created by Alastair M. Robinson to port MiST cores to other FPGA systems. This code is copyrighted by the same author.

In this guide, we'll DeMiSTify a Vic-20 core to Poseidon FPGA system.

### Fork a MiST core

First, fork a MiST core to your GitHub (bether if it has converted to SiDi128).

* Clone forked project choosing SSH link

```sh
# cd /Cores
# git clone git@github.com:Maverick-Shark/VIC20_MiST.git
# cd VIC20_MiST/
```

* Add DeMiSTify as a submodule and change to a new branch

```sh
# git branch demistified
# git checkout demistified
# git branch
* demistified
  master
```

* Add DeMiSTify as a submodule

```sh
# cd /Cores/VIC20_MiST/
# git submodule add git@github.com:Maverick-Shark/DeMiSTify.git
```

* And update it

```sh
# git submodule update --init

Submodule 'T65' (https://github.com/mist-devel/T65.git) registered for path 'T65'
Submodule 'mist-modules' (https://github.com/mist-devel/mist-modules.git) registered for path 'mist-modules'
Cloning into '/Cores/VIC20_MiST/T65'...
Cloning into '/Cores/VIC20_MiST/mist-modules'...
Submodule path 'T65': checked out '7027ad169553911b1d55ce6d220364e7c8595b94'
Submodule path 'mist-modules': checked out '544540d1f69b1cf087a3402242ad7419bfb812a5'
#
```

```sh
# cd DeMiSTify/
# git submodule init
# git submodule update
```

### Create or copy (from other existent project) site.mk file

This file contents all Quartus routes related with the project.

* Copy site.mk file from other project to DeMiSTify folder

```sh
# cd /Cores/VIC20_MiST/DeMiSTify/
# cp /Cores/site.mk .
```

### Create files.qip file (like project.qip)

* Open .qsf file (preferably *_SiDi128.qsf) and select and copy all set_global_assignment entries related with VERILOG, SYSTEMVERILOG and QIP files (MiST project files), then paste to files.qip as a new file.

* Look for
```sh
	set_global_assignment -name VERILOG_FILE <.v>
	set_global_assignment -name SYSTEMVERILOG_FILE <.sv>
	set_global_assignment -name QIP_FILE <.qip>
```

* vic20_SiDi128.qsf file path
```sh
	/Cores/VIC20_MiST/vic20_SiDi128.qsf
```

* Edit (create) files.qip file
```sh
# vi /Cores/VIC20_MiST/files.qip
```

* And paste selected entries
```sh
set_global_assignment -name VERILOG_FILE ../build_id.v
set_global_assignment -name QIP_FILE ../T65/T65.qip
set_global_assignment -name QIP_FILE ../mist-modules/mist.qip
set_global_assignment -name SYSTEMVERILOG_FILE ../vic20.sv
set_global_assignment -name VERILOG_FILE ../keyboard.v
set_global_assignment -name SYSTEMVERILOG_FILE ../sdram.sv
set_global_assignment -name VERILOG_FILE ../sigma_delta_dac.v
set_global_assignment -name VHDL_FILE ../c1530.vhd
set_global_assignment -name VHDL_FILE ../tap_fifo.vhd
set_global_assignment -name QIP_FILE ../pll27.qip
set_global_assignment -name VHDL_FILE ../vic20/vic20_clocks.vhd
set_global_assignment -name VHDL_FILE ../vic20/vic20.vhd
set_global_assignment -name VHDL_FILE ../vic20/rc_filter_1o.vhd
set_global_assignment -name VHDL_FILE ../vic20/m6561.vhd
set_global_assignment -name VERILOG_FILE ../vic20/megacart_nvram.v
set_global_assignment -name VERILOG_FILE ../vic20/megacart.v
set_global_assignment -name VHDL_FILE ../c1541/via6522.vhd
set_global_assignment -name VHDL_FILE ../c1541/spram.vhd
set_global_assignment -name SYSTEMVERILOG_FILE ../c1541/mist_sd_card.sv
set_global_assignment -name VHDL_FILE ../c1541/gcr_floppy.vhd
set_global_assignment -name VHDL_FILE ../c1541/c1541_sd.vhd
set_global_assignment -name VHDL_FILE ../c1541/c1541_logic.vhd
set_global_assignment -name VHDL_FILE ../memories/ram_conf_8192x8.vhd
set_global_assignment -name VHDL_FILE ../memories/ram_conf_2048x8.vhd
set_global_assignment -name VHDL_FILE ../memories/ram_conf_1024x8.vhd
set_global_assignment -name VHDL_FILE ../memories/ram_conf_1024x4.vhd
set_global_assignment -name VHDL_FILE ../memories/gen_rom.vhd
set_global_assignment -name SDC_FILE vic20.sdc
set_global_assignment -name QIP_FILE pll_vic20.qip
set_global_assignment -name QIP_FILE pll_reconfig.qip
set_global_assignment -name QIP_FILE rom_reconfig_pal.qip
set_global_assignment -name QIP_FILE rom_reconfig_ntsc.qip
```

NOTE: Remember to put the correct path (i.e. adding '../').

### Create Firmware folder

* Create firmware folder and two important files that need to be present (config.h and overrides.c)
```sh
root@raider:/Cores/VIC20_MiST# mkdir firmware
root@raider:/Cores/VIC20_MiST# :> firmware/config.h
root@raider:/Cores/VIC20_MiST# :> firmware/overrides.c
```

### Makefile file

* Copy template files
```sh
root@raider:/Cores/VIC20_MiST# cp DeMiSTify/templates/Makefile .
root@raider:/Cores/VIC20_MiST# cp DeMiSTify/templates/project_files.rtl .
root@raider:/Cores/VIC20_MiST# cp DeMiSTify/templates/project_defs.tcl .
root@raider:/Cores/VIC20_MiST# cp DeMiSTify/templates/demistify_config_pkg.vhd .
```

* Edit Makefile file
```sh
root@raider:/Cores/VIC20_MiST# vi Makefile
# PROJECT=project                  // <- Remove this line!!!
PROJECT=vic-20                     // <- Add this!!!
```

```sh
root@raider:/Cores/VIC20_MiST# ls -l *.tcl
-rw-r--r-- 1 root root 1407 Jan 30 00:43 build_id.tcl
-rw-r--r-- 1 root root  102 Feb  1 18:21 project_defs.tcl
```

### Edit project_files.rtl file

* Change project.qip file by files.qip

```sh
# vi /Cores/VIC20_MiST/project_files.rtl
```
Change:
```sh
project.qip
```
By:
```sh
files.qip
```

* Remove all lines below line 15 if not used or it will give error
```sh
# or:  standard firmware
# DeMiSTify/controller/firmware_std.qip

# Pre-flow scripts
# rtl/build_id.tcl
```

* And add build_id.tcl (or build_id_altera.tcl) entry at the end of file
```sh
build_id.tcl
```

### Compile firmware
```sh
root@raider:/Cores/VIC20_MiST# make firmware
```

### Board folder
```sh
root@raider:/Cores/VIC20_MiST# ls -l DeMiSTify/Board/poseidon-ep4cgx150/
```

* Make init
```sh
root@raider:/Cores/VIC20_MiST# make BOARD=poseidon-ep4cgx150 init
```
```sh
root@raider:/Cores/VIC20_MiST# cd poseidon-ep4cgx150
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150#
```

* Copy all pll related files to the board folder
```sh
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_vic20.qip .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_vic20.v .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_vic20_ntsc.mif .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_vic20_pal.mif .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_reconfig.qip .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll_reconfig.v .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll27.qip .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../pll27.vhd .
```

* Copy all memory controllers related files to the board folder
```sh
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../rom_reconfig_pal.qip .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../rom_reconfig_pal.v .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../rom_reconfig_ntsc.qip .
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cp ../rom_reconfig_ntsc.v .
```

* Copy SYSTEMVERILOG file (.sv)
```sh
# cd /Cores/VIC20_MiST/poseidon-ep4cgx150
# cp ../DeMiSTify/templates/poseidon-ep4cgx150/poseidon_top.sv .
```

* Edit demistify_config_pkg.vhd file
```sh
# vi /Cores/VIC20_MiST/demistify_config_pkg.vhd
```

* And comment the following line (CLOCK_27 entry) or you can't delete the line bellow if you want
```sh
--CLOCK_27      :       IN STD_LOGIC_VECTOR(1 downto 0);        -- to match the guest core
```

* Edit vic20.sv file and change module entry
```sh
# vi /Cores/VIC20_MiST/vic20.sv
```
Change:
```sh
        module vic20_mist
```
By:
```sh
        module guest_top
```
```sh
root@raider:/Cores/VIC20_MiST# cd poseidon-ep4cgx150
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150#
```

### Create top.qip file
```sh
# vi /Cores/VIC20_MiST/poseidon-ep4cgx150/top.qip
set_global_assignment -name QIP_FILE pll27.qip
set_global_assignment -name QIP_FILE pll_vic20.qip
set_global_assignment -name QIP_FILE pll_reconfig.qip
set_global_assignment -name QIP_FILE rom_reconfig_pal.qip
set_global_assignment -name QIP_FILE rom_reconfig_ntsc.qip
```

### Modify all pll .vhd files (clk and frequency)
```sh
# vi /Cores/VIC20_MiST/poseidon-ep4cgx150/pll27.vhd
```
And change:
```sh
        clk0_divide_by => 27,
        inclk0_input_frequency => 37037,
```
By:
```sh
        clk0_divide_by => 50,
        inclk0_input_frequency => 20000,
```

* Edit pll_vic20.v file
```sh
# vi /Cores/VIC20_MiST/poseidon-ep4cgx150/pll_vic20.v
```
And change:
```sh
        altpll_component.clk0_divide_by = 27000000,
	altpll_component.inclk0_input_frequency = 37037,
```
By:
```sh
        altpll_component.clk0_divide_by = 50000000,
        altpll_component.inclk0_input_frequency = 20000,
```

* Git master
```sh
root@raider:/Cores/VIC20_MiST/poseidon-ep4cgx150# cd ../mist-modules/
root@raider:/Cores/VIC20_MiST/mist-modules# git log
root@raider:/Cores/VIC20_MiST/mist-modules# git checkout master
```

### Open the project (file .qpf) in Quartus

```sh
        \Cores\VIC20_MiST\poseidon-ep4cgx150\vic-20_poseidon-ep4cgx150.qpf
```

And run it.

### That's all folks!!!


### Push to Github
```sh
$ git status                                      // Check files to push
$ git diff
$ git add .                                       // Add files
$ git commit -am "DeMiSTify Poseidon board"
$ git push --set-upstream origin demistified
```

### Change submodule branch
```sh
# Get the submodule initially
$ git submodule add git@github.com:Maverick-Shark/DeMiSTify.git
$ git submodule init
```
```sh
# Time passes, submodule upstream is updated
# and you now want to update

# Change to the submodule directory
$ cd DeMiSTify

# Check current branch
$ git branch

# Checkout desired branch
$ git checkout main

# Update
$ git pull

# Get back to your project root
$ cd ..
```
```sh
# Now the submodules are in the state you want, so
$ git commit -am "Pulled down update to submodule_dir"

# Update remote submodule (not needed)
$ git submodule update --remote --merge
```

### Script
[DeMiSTify-Vic20.sh](https://github.com/Maverick-Shark/retro/blob/retro/scripts/DeMiSTify-Vic20.sh)

### Notes

* Thanks to [Somhic](https://github.com/somhi) and [Rampa](https://github.com/rampa069) for sharing their knowledge!!!

* All repos (vic20_mist and DeMiSTify) have been cloned from rampa069 github.

* The Best Guide (by Somhic)
[DeMiSTifying-a-MiST-core](https://github.com/somhi/DeMiSTify/wiki/DeMiSTifying-a-MiST-core)

* Install make, gcc, build-essencial and ncurses lib
```sh
# apt install make
# apt install gcc
# apt install build-essential
# gcc --version
# apt -y install libncurses-dev
```

* Change environment (LANG)
```sh
# vi /etc/environment
```
add these lines...
```sh
        LANG=en_US.utf-8
        LC_ALL=en_US.utf-8
```

Alternatively,
Create locale file manually: localedef -i en_US -f UTF-8 en_US.UTF-8

### Other useful references
* Porting the VIC20 core https://retroramblings.net/?p=1752
* Mist-devel [Porting Cores](https://github.com/mist-devel/mist-board/wiki/PortingCores)