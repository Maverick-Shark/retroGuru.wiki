## Install Ubuntu 22.04 on Win11 using WSL2

### Links

* Linux kernel component: https://aka.ms/wsl2kernel
* https://www.youtube.com/watch?v=1kFFwknneD8

### Steps

Step 1:  Run Windows Terminal
Step 2:  wsl --set-default-version 2

Step 3:  wsl --list --online
Step 4:  wsl --install --distribution Ubuntu-22.04
Step 5:  shutdown /r /t 0
Step 6:  wsl --list --verbose
Step 7:  sudo apt update
Step 8:  sudo apt upgrade -y

Step  9: uname -a
Step 10: lsb_release -a
Step 11: cd /mnt/c

# Windows folders
\\wsl.localhost\Ubuntu-22.04\Cores