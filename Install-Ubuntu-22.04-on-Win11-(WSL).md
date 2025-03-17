## Install Ubuntu 22.04 on Win11 using WSL

### WSL kernel installation
* Download the latest package (wsl_update_x64-msi file)
```sh
        https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi
```
NOTE:
To run [WSL from the Microsoft Store](https://learn.microsoft.com/en-us/windows/wsl/compare-versions#wsl-in-the-microsoft-store), with more frequently pushed updates, use wsl.exe --install or wsl.exe --update.

* Set default version
```sh
wsl --set-default-version 2
```

### Steps
```sh
Step 1:  wsl.exe --install (or wsl.exe --update)
Step 2:  Run Windows Terminal
Step 3:  wsl --set-default-version 2

Step 4:  wsl --list --online
Step 5:  wsl --install --distribution Ubuntu-22.04
Step 6:  shutdown /r /t 0
Step 7:  wsl --list --verbose
Step 8:  sudo apt update
Step 9:  sudo apt upgrade -y

Step 10: uname -a
Step 11: lsb_release -a
Step 12: cd /mnt/c
```

### Windows folders
```sh
        \\wsl.localhost\Ubuntu-22.04\Cores
```

### root access / change root password

 1. Open Windows terminal _cmd.exe_
 2. Type _wsl -u root_ (optional -d <distro-name>)
 3. Type _passwd username_ and change the password
 4. Type _exit_
 5. Type _wsl_ (optional -d <distro-name>)
 6. Type _sudo echo hi_ to confirm the new root password works

### Links

* Linux kernel component: https://aka.ms/wsl2kernel
* https://www.youtube.com/watch?v=1kFFwknneD8