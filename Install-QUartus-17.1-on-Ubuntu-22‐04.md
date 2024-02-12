## Install Quartus 17.1 on Ubuntu 22.04

* Install dependences
´´´sh
# dpkg --add-architecture i386
# apt update
# apt install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32ncurses6 libxft2 libxft2:i386 libxext6 libxext6:i386
´´´

* Quartus needed files
´´´sh
root@raider:/mnt/c/Warehouse/Quartus# ls -l
total 2613208
-rwxrwxrwx 1 root root 2186602299 Jan 29 23:37 QuartusLiteSetup-17.1.0.590-linux.run
-rwxrwxrwx 1 root root  489316775 Jan 29 23:31 cyclone-17.1.0.590.qdz
´´´
Downloaded files (versions):
   QuartusLiteSetup-17.1.0.590-linux.run
   cyclone-17.1.0.590.qdz

* Run Quartus
´´´sh
root@raider:/mnt/c/Warehouse/Quartus#
root@raider:/mnt/c/Warehouse/Quartus# chmod +x QuartusLiteSetup-17.1.0.590-linux.run
´´´
´´´sh
root@raider:/mnt/c/Warehouse/Quartus# . QuartusLiteSetup-17.1.0.590-linux.run
´´´

### Steps
´´´sh
Step 1: # dpkg --add-architecture i386
Step 2: # apt update
Step 3: # apt install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32ncurses6 libxft2 libxft2:i386 libxext6 libxext6:i386
Step 4: Download QuartusLiteSetup-17.1.0.590-linux.run & cyclone-17.1.0.590.qdz
Step 5: # chmod +x QuartusLiteSetup-17.1.0.590-linux.run
Step 6: # ./QuartusLiteSetup-17.1.0.590-linux.run
´´´

´´´sh
# apt-get install libxft2 libxft2:i386 lib32ncurses6
# apt install libxext6
# apt install libxext6:i386
´´´

### Notes

* Install Quartus 22.1std
Needed file:
´´´sh
    Quartus 22.1std.1 Build 917 02/14/2023 SC Lite Edition
´´´