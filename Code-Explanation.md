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

The boot code is the entry point of the operating system. The first file that is executed is boot/MBR.asm. This file is the [Master Boot Records](https://wiki.osdev.org/MBR_(x86)) (MBR) of the operating system. The MBR will relocate itself to 0x0600 in the Random Access Memory (RAM) and loads the [Volume Boot Records](https://wiki.osdev.org/Volume_Boot_Record) (VBR). The VBR is located in boot/VBR.asm and contains the operating system's [BIOS Parameter Block ](https://wiki.osdev.org/FAT#BPB_.28BIOS_Parameter_Block.29) (BPB) along with code to read the remaining bootloader from the filesystem.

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

The code in this file is meant to enter [protected mode (PM)](https://wiki.osdev.org/Protected_Mode) and load the kernel. The kernel is loaded by using the FAT12 filesystem reader implemented in the [VBR](https://wiki.osdev.org/Volume_Boot_Record). Most of the code is spent preparing to enter [protected mode](https://wiki.osdev.org/Protected_Mode), and creating important system data-structures. These data-structures include:
* [The Global Descriptor Table (GDT)](https://wiki.osdev.org/Global_Descriptor_Table)
* [The Local Descriptor Table (LDT)](https://wiki.osdev.org/Local_Descriptor_Table)
* [The Task State Segment (TSS)](https://wiki.osdev.org/Task_State_Segment)
* [The Interrupt Descriptor Table (IDT)](https://wiki.osdev.org/Interrupt_Descriptor_Table)
* [The Page Directory & Page Table (PD & PT)](https://wiki.osdev.org/Page_Tables)

The [GDT](https://wiki.osdev.org/Global_Descriptor_Table) provides information on which parts of the RAM can be read, written, and executed, the [TSS](https://wiki.osdev.org/Task_State_Segment), and the [LDT](https://wiki.osdev.org/Local_Descriptor_Table). The [LDT](https://wiki.osdev.org/Local_Descriptor_Table) provides information on what parts of memory can be accessed by each. The [TSS](https://wiki.osdev.org/Task_State_Segment) provides information on switching tasks. AleemOS will have two different tasks, the first is the kernel which has the highest privilege level. The second task is the userland task, which is a very limited task with little access to the RAM, [input/output (IO) Ports](https://wiki.osdev.org/I/O_Ports), and must use [system calls](https://wiki.osdev.org/System_Calls) to access video memory, the disk, and other important locations. The boot loader also remaps the [Programable Interrupt Controller (PIC)](https://wiki.osdev.org/8259_PIC) to different [interrupt](https://wiki.osdev.org/Interrupts) vectors. There are 48 [interrupts](https://wiki.osdev.org/Interrupts) used by the hardware. 32 are reserved by Intel, and are [exceptions](https://wiki.osdev.org/Exceptions) that are raised by the code. The remaining are raised by the [PIC](https://wiki.osdev.org/8259_PIC). Lastly, the bootloader will also set up [paging](https://wiki.osdev.org/Paging), and defines 4MiB of addresses for the [Memory Management Unit](https://wiki.osdev.org/Memory_Management_Unit)

Each entry in the [IDT](https://wiki.osdev.org/Interrupt_Descriptor_Table) is an [interrupt gate](https://wiki.osdev.org/Interrupt_Descriptor_Table#Gate_Types), and corresponds to an [Interrupt Service Routine (ISR)](https://wiki.osdev.org/Interrupt_Service_Routines), most which just suspend to program, but some have different behaviors.

Once all the system data-structures are set up, and the program enters PM by loading the system tables and setting the segment registers, the boot code passes control over to the kernel.



## [Kernel Code](https://github.com/mebrahimaleem/AleemOS/tree/main/kernel)

Just like the boot code, the kernel code has it's own directory, [/kernel](https://github.com/mebrahimaleem/AleemOS/tree/main/kernel), and is broken into many different program files. The recommended order for reading the files is:
1. [kernel/kentry.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/kentry.asm)
2. [kernel/kernel.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/kernel.c)

All other files in the kernel directory have implementations (or declarations) of useful methods for the kernel to use. These files are:
* [kernel/basicio.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/basicio.h)
* [kernel/basicio.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/basicio.c)
* [kernel/memory.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/memory.h)
* [kernel/memory.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/memory.c)
* [kernel/portio.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/portio.h)
* [kernel/portio.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/portio.c)
* [kernel/utils.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/utils.h)
* [kernel/utils.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/utils.c)

The rest of the kernel code is still in development.

### [kentry.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/kentry.asm)
This is the entry point for the kernel. This file is written in assembly, and saves important information passed by the bootloader into variables. Finally, [kentry.asm](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/kentry.asm) jumps to the kernel(void) function in kernel.c.

### [kernel.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/kernel.c)
This file is still in development.

### [kernel/basicio.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/basicio.h) & [kernel/basicio.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/basicio.c)
These two files have implementations for basic IO interactions with the [VGA](https://wiki.osdev.org/VGA_Hardware).

### [kernel/memory.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/memory.h) & [kernel/memory.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/memory.c)
These two files have implementations for basic memory interactions allocation.

### [kernel/portio.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/portio.h) & [kernel/portio.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/portio.c)
These two files have implementations for basic IO interactions with the [hardware IO ports](https://wiki.osdev.org/I/O_Ports).

### [kernel/utils.h](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/utils.h) & [kernel/utils.c](https://github.com/mebrahimaleem/AleemOS/blob/main/kernel/utils.c)
This two files have implementations for miscellaneous utility functions such as string manipulation and timing functions.

## Driver Code

All driver code is the the [/drivers](https://github.com/mebrahimaleem/AleemOS/tree/main/drivers) directory. Driver code provides implementations for the kernel to interact with the hardware. This includes floppy disk access, USB access, keyboard access, and other hardware devices. Below is a list of all current drivers.

* [Keyboard Driver](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation/_edit#keyboard-driver)

### Keyboard Driver

The keyboard driver code is in [kbd.c](https://github.com/mebrahimaleem/AleemOS/blob/main/drivers/kbd.c) and [kbd.h](https://github.com/mebrahimaleem/AleemOS/blob/main/drivers/kbd.h). The keyboard driver provides a way for the kernel to read input from a [PS/2 keyboard](https://wiki.osdev.org/PS/2_Keyboard) and convert keyboard scan codes into a more common encoding, [Ascii](https://en.wikipedia.org/wiki/ASCII). 