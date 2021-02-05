** Installing Software and Configuring Raspberry Pi **

You need a memory card with at least 8GB capacity for this installation.
Follow the instructions here on [this page .](https://www.raspberrypi.org/documentation/installation/installing-images/README.md)

**Note** You need 'Raspbian Buster Lite' version. [Download Here](https://www.raspberrypi.org/downloads/raspbian/)

After burning the OS on the Micro SD card, you should create three text files
1. wpa_supplicant.conf - wifi settings
2. config.txt - global system settings
3. ssh - an empty text file to enable ssh

The details for creating those files can be found [here.](https://learn.adafruit.com/raspberry-pi-zero-creation/text-file-editing)

**Note:** Use the 2G wifi settings from the lab for wpa_supplicant.conf

After everything is done ssh to your raspberry pi.
```shell
ssh pi@192.168.x.xxx
```
password: raspberry (default)

Execute the following commands. (You may not need sudo more than once). 

These are the packages we will be using for programming the robot.
```shell
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install python3
sudo apt install python3-pip
sudo apt-get install git
sudo pip3 install numpy
```
If required, do install these packages
```
sudo pip3 install getch
sudo pip3 install RPi.GPIO

```
