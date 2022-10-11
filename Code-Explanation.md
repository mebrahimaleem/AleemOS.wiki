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