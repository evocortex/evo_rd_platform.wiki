## Introduction
EvoRobots are equipped with an nvidia embedded device (version: Jetson TX2) with carrier boards from connecttech (version: orbitty). To install an new base image you need to flash the board via a host pc (linux with python installed) and a micro usb cable. Additionally you need to connect a monitor, mouse and keyboard to the jetson board of your robot.

## Flash Process
* Download image to host pc from http://ftp.evocortex.com/evo_rd_platform/; Credentials were provided with your device
* Unzip image on host pc
* Connect the device to the host pc via the micro usb port on the carrier board
* run "dmesg -w" on host pc
* Force device to recovery mode; See https://connecttech.com/ftp/pdf/CTIM_ASG016_Manual.pdf (section "Force Recovery Mode") for forcing device to recovery mode for flashing
* change directory to "bootloader" folder from unzipped image data and run "sudo bash flashcmd.txt" to flash device
* after flahing the device will boot to normal mode and you may continue with the initial setup process on the jetson device via monitor, mouse and keyboard (see [Installation](https://github.com/evocortex/evo_rd_platform/wiki/Installation))