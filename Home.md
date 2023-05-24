# AleemOS Wiki

## Overview

The AleemOS is a hobby OS with the future goal of being able to execute an ELF file from a FAT12 filesystem. The OS is still in development and is not currently capable of doing much. The AleemOS code is divided into 3 parts:

1. [Boot Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#boot-code)
2. [Kernel Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#kernel-code)
3. [Driver Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#driver-code)

> For more information on the different parts of the OS, see the [code explanation](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation)

This wiki uses many acronyms, for a list of them see the [acronyms page](https://github.com/mebrahimaleem/AleemOS/wiki/Acronyms)

## Running The Operating System

The OS can be built using the [Makefile](https://wiki.osdev.org/Makefile)'s recipe 'os' which will produce a flat binary file named build/os.img. Build the OS by running `sudo make os`. You will need three directories names 'build', 'mnt', and 'build/stdc'. It is recomened not to have any loopback mounted devices when the operating system is being built. The OS must be built as a superuser. You will also need the following programs:etach all loop devices 
* [gcc](https://www.gnu.org/software/gcc/)
* [ld](https://www.gnu.org/software/binutils/)
* [nasm](https://www.nasm.us/)
* [make](https://www.gnu.org/software/make/)
* fatattr
* Standard linux programs (cat, mount, dd, losetup, cp, Etc.) (See [the makefile page](https://github.com/mebrahimaleem/AleemOS/wiki/Makefile) for more information)

> The makefile will use loop device 15 by default for creating the disk image. If loop device 15 is not available on your system you will need to edit the makefile to use a different loop device.

You can run the OS by:
* Copying build/os.img to a floppy or USB flash drive and configuring your device's BIOS to boot from another drive
* Running build/os.img in a hardware emulator (such as [Bochs](https://bochs.sourceforge.io/))
* [Creating a .cue file](https://videoconverter.wondershare.com/cue-converter/what-is-cue-file.html#:~:text=Step%201%3A%20Create%20a%20CUE,then%20set%20the%20file's%20extension%20.) and running it in a hardware emulator (such as [VirtualBox](https://www.virtualbox.org/))

> Some other virtual machines need your OS in a different format (such as .bin). Please reference your virtual machine's instructions for running flat binary OSs if none of the previous methods worked.