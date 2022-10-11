# AleemOS Wiki

This page has information regarding what is AleemOS, how to run it, and how to understand the code.

## Introduction

The AleemOS is a hobby OS with the future goal of being able to execute an ELF file from a FAT12 filesystem. The operating system (OS) is still in development and is not currently capable of doing much. The AleemOS code is divided into 3 parts:

1. Boot Code
2. Kernel Code
3. Driver Code

Each part of code has their own directory, respectively named [boot](https://github.com/mebrahimaleem/AleemOS/tree/main/boot), kernel, and driver. Each part has a designated role in the function of the OS.

### Running The Operating System

The OS can be built using the [Makefile](https://wiki.osdev.org/Makefile)'s recipe 'os' which will produce a flat binary file named build/os.img. Build the OS by running `make os` (Assuming you have [make](https://www.gnu.org/software/make/#download) installed). You can run the OS by:
* Copying build/os.img to a floppy or USB flash drive and configuring your devices BIOS to boot from another drive
* Running build/os.img in a hardware emulator (such as [Bochs](https://bochs.sourceforge.io/))
* [Creating a .cue file](https://videoconverter.wondershare.com/cue-converter/what-is-cue-file.html#:~:text=Step%201%3A%20Create%20a%20CUE,then%20set%20the%20file's%20extension%20.) and running it in a hardware emulator (such as [VirtualBox](https://www.virtualbox.org/))

> Some other virtual machines need your OS in a different format (such as .bin). Please reference your virtual machine's instructions for running flat binary OSs if none of the previous methods worked.

## Code explanation

Some of the code has comments with information regarding how certain functionalities of the OS work. Unfortunately, OSs are fairly complex and commenting every single functionality is difficult. The sections below have more information about how the OS works. 

> If you want farther details, check out the [OSDev Wiki](https://wiki.osdev.org/Expanded_Main_Page) as much of the code is inspired from there.

### Boot Code

All code relating to the bootloader is located in the [boot directory](https://github.com/mebrahimaleem/AleemOS/tree/main/boot). The recommended order for reading the files is:
1. [boot/MBR.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/MBR.asm)
2. [boot/VBR.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/VBR.asm)

The boot code is the entry point of the operating system. The first file that is executed is boot/MBR.asm. This file is the [Master Boot Records](https://wiki.osdev.org/MBR_(x86)) (MBR) of the operating system. The MBR will relocate itself to 0x0600 in the Random Access Memory (RAM) and loads the [Volume Boot Records](https://wiki.osdev.org/Volume_Boot_Record) (VBR). The VBR is located in boot/VBR.asm and contains the operating system's [BIOS Parameter Block ](https://wiki.osdev.org/FAT#BPB_.28BIOS_Parameter_Block.29) (BPB) along with code to read the kernel of the filesystem. The rest of the boot code is still in development.

### Kernel Code

The kernel code is still in development.

### Driver Code

The driver code is still in development.