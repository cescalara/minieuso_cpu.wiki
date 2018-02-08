
1. Set up the CPU hardware with a keyboard, screen and working ethernet connection

2. Download and install the Debian amd64 Standard Desktop from a bootable USB. Follow the default options and install onto the 32 GB flash storage of the CPU.
 * user: minieusouser
 * password: on wiki
 * connect to the network mirror to allow updates
 * install GRUB onto the 32 GB flash drive 

3. Restart the system and boot into the OS, login as root
 * ensure the analog board is also connected (necessary to load the drivers)
 * the ethernet connection can be configured by copying the following lines into the ```/etc/network/interfaces``` file
 * the CPU has 2 ports (eth0 and eth1), so adjust as necessary.
```
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp
```  
 * following this run ```service networking restart``` from the command line

4. Download the software from the repository
```
apt-get install git-core
git clone https://github.com/cescalara/minieuso_cpu /home/software
```

5. Run the setup script
```
cd /home/software/CPU/CPUsetup/
./runsetup.sh 
```
 * downloads the necessary packages
 * sets up the FTP server
 * builds the software
 * set the local time to UTC 
 * configures the network for use with the Zynq board
 * sets up autologin to the root user on boot
 * restarts the shell 
 
6. Check the time on the CPU is sensible (it resets if the battery is disconnected)
```
date
```
* if the time is incorrect, use, for example:
```
hwclock --set --date “2016-10-04 09:41:50” --utc
hwclock --hctosys
```
to set the current time.