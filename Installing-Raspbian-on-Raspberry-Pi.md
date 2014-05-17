# Before installation
Make sure you use reliable power supply and a good SD card.

## Format SD card
In order to install an OS on RPi, an SD card should be formatted in FAT32 file system.
After that we have to make it bootable.

## Writing an OS image into SD card
We have a list of OS to choose from here - http://www.raspberrypi.org/downloads/. Downloaded an image we should write it into our SD card using:

+ Win32 Disk Imager on Windows. The process is pretty straightforward.

![Win32 Disk Imager](https://d1udo40ojt41rl.cloudfront.net/assets/img/blog/getting-started-raspberry-pi-install-raspbian/04.png)

# Installation Process (Raspbian)
Installed card into RPi an installation process should take place. If you don't have a keyboard or mouse you can use SSH with following login and password:

+ Login: **pi**
+ Password: **raspberry**

Of course, to connect via SSH you have to know an IP address which was given to your RPi by DHCP Server in your network.
After first login it would be a good idea to change default password using command `passwd`

## RPi raspi-config
The raspi-config script helps you to configure your Pi.

Following the first boot, your raspberry pi will boot into the command prompt or desktop (you choose in raspi-config). You can run it at any time after that from the command line or in a terminal window by typing (case sensitive): `sudo raspi-config`

![raspi-config](http://www.kwartzlab.ca/wp-content/uploads/2012/08/raspi-config.png)