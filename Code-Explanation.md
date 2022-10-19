# Code explanation

##### [Back to Home](https://github.com/mebrahimaleem/AleemOS/wiki)

Some of the code has comments with information regarding how certain functionalities of the OS work. Unfortunately, OSs are fairly complex and commenting every single functionality is difficult. The sections below have more information about how the OS works. 

> If you want farther details, check out the [OSDev Wiki](https://wiki.osdev.org/Expanded_Main_Page) as much of the code is inspired from there.

Code Explanation has been broken down into three parts:
1. [Boot Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#boot-code)
2. [Kernel Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#kernel-code)
3. [Driver Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#driver-code)

## Boot Code

All code relating to the bootloader is located in the [boot directory](https://github.com/mebrahimaleem/AleemOS/tree/main/boot). The recommended order for reading the files is:
1. [boot/MBR.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/MBR.asm)
2. [boot/VBR.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/VBR.asm)
3. [boot/boot.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/boot.asm)

Some files in the [boot directory](https://github.com/mebrahimaleem/AleemOS/tree/main/boot) are part of the filesystem, and only contains data (no code). These files are:
* [FAT.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/FAT.asm)
* [rdir.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/rdir.asm)

The boot code is the entry point of the operating system. The first file that is executed is boot/MBR.asm. This file is the [Master Boot Records](https://wiki.osdev.org/MBR_(x86)) (MBR) of the operating system. The MBR will relocate itself to 0x0600 in the Random Access Memory (RAM) and loads the [Volume Boot Records](https://wiki.osdev.org/Volume_Boot_Record) (VBR). The VBR is located in boot/VBR.asm and contains the operating system's [BIOS Parameter Block ](https://wiki.osdev.org/FAT#BPB_.28BIOS_Parameter_Block.29) (BPB) along with code to read the remaining bootloader from the filesystem. The rest of the boot code is still in development.

### [MBR](https://wiki.osdev.org/MBR_(x86))

The [MBR](https://wiki.osdev.org/MBR_(x86)) contains the [partition table](https://wiki.osdev.org/Partition_Table) for the drive. Unless otherwise changed (by an external partition editor), only the first partition (also known as the primary partition) is bootable and covers the remaining space on the drive. All other partition entries are unused in the [partition table](https://wiki.osdev.org/Partition_Table).The primary partition does not cover the final sector on the final track of the second side nor the first sector on the drive (which is used by the [MBR](https://wiki.osdev.org/MBR_(x86))). The [MBR](https://wiki.osdev.org/MBR_(x86)) also passes the address of the active partition table entry in the partition table and the boot drive number to the [VBR](https://wiki.osdev.org/Volume_Boot_Record), which is intended to be finally passed to the kernel. 

### [VBR](https://wiki.osdev.org/Volume_Boot_Record) 

The [VBR](https://wiki.osdev.org/Volume_Boot_Record) contains the BPB which specifies information regarding the filesystem. The primary partition is formatted as a [FAT12 filesystem](https://wiki.osdev.org/FAT#FAT_12) with an "ALEEMOS" OEM identifier. The filesystem has the following specifications:
* 512 bytes per sector
* 1 sector per cluster
* 4 reserved sectors (1 for the VBR and 3 for the rest of the bootloader)
* 2 File Allocation Tables (FATs)
* 224 root entries (each entry is 32 bytes long meaning that there are 14 sectors in the root directory)
* 2874 sectors
* 3.5in 1.44M 80 track with 18 sectors each double sided floppy
* 9 sectors per FAT (18 in total)
* 1 hidden sector (which belongs to the MBR, the final sector of the floppy is ignored because some floppies fail when trying to access it)
* Volume ID of 41
* Volume label set to "ALEEMOS"

The [VBR](https://wiki.osdev.org/Volume_Boot_Record) searches the filesystem for a file names BOOT.BIN and copies it to the RAM at address 0xAC00. The VBR finally jumps to the remaining boot code, which will load the kernel.

### [Boot.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/boot/boot.asm)

The code in this file is meant to enter [protected mode](https://wiki.osdev.org/Protected_Mode) and load the kernel. The code is still in development.



## Kernel Code

The kernel code is still in development.

## Driver Code

The driver code is still in development.