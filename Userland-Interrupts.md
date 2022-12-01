# Userland Interrupts

##### [Back to Home](https://github.com/mebrahimaleem/AleemOS/wiki)

## The Userland IDT

The Userland IDT is different from the kernel IDT since it passes control over to the kernel, instead of suspending the OS. The IDT has ISRs for all the 32 intel reserved exceptions, the 16 IRQs, and a system call interrupt handler. Here is a list of all the interrupt gates and their behaviors:
* int 0x00 - #DE : Kills the application (transfers control to processManager in kernel)
* int 0x01 - #DB : Kills the application (transfers control to processManager in kernel)
* int 0x02 - NMI : Kills the application (transfers control to processManager in kernel)
* int 0x03 - #BP : Kills the application (transfers control to processManager in kernel)
* int 0x04 - #OF : Kills the application (transfers control to processManager in kernel)
* int 0x05 - #BR : Kills the application (transfers control to processManager in kernel)
* int 0x06 - #UD : Kills the application (transfers control to processManager in kernel)
* int 0x07 - #NM : Kills the application (transfers control to processManager in kernel)
* int 0x08 - #DF : Kills the application (transfers control to processManager in kernel)
* int 0x09 -     : Kills the application (transfers control to processManager in kernel)
* int 0x0A - #TS : Kills the application (transfers control to processManager in kernel)
* int 0x0B - #NP : Kills the application (transfers control to processManager in kernel)
* int 0x0C - #SS : Kills the application (transfers control to processManager in kernel)
* int 0x0D - #GP : Kills the application (transfers control to processManager in kernel)
* int 0x0E - #PF : Kills the application (transfers control to processManager in kernel)
* int 0x10 - #MF : Kills the application (transfers control to processManager in kernel)
* int 0x11 - #AC : Kills the application (transfers control to processManager in kernel)
* int 0x12 - #MC : Kills the application (transfers control to processManager in kernel)
* int 0x13 - #XM : Kills the application (transfers control to processManager in kernel)
* int 0x14 - #VE : Kills the application (transfers control to processManager in kernel)
* int 0x15 - #CP : Kills the application (transfers control to processManager in kernel)
* int 0x1C - #HV : Kills the application (transfers control to processManager in kernel)
* int 0x1D - #VC : Kills the application (transfers control to processManager in kernel)
* int 0x1E - #SX : Kills the application (transfers control to processManager in kernel)
* int 0x20 - PIT Interrupt : Increment system clock (transfers control to processManager in kernel)
* int 0x21 - KBD Interrupt : Add keystroke to KBD event queue (transfers control to processManager in kernel)
* int 0x22 - PIC Cascade : No behavior (transfers control to processManager in kernel)
* int 0x23 - COM2 : No behavior (transfers control to processManager in kernel)
* int 0x24 - COM1 : No behavior (transfers control to processManager in kernel)
* int 0x25 - LPT2 : No behavior (transfers control to processManager in kernel)
* int 0x26 - Floppy Disk : No behavior (transfers control to processManager in kernel)
* int 0x27 - LPT1 & Spurious : Ignores spurious or no behavior (transfers control to processManager in kernel)
* int 0x28 - CMOS : No behavior (transfers control to processManager in kernel)
* int 0x29 - Free : No behavior (transfers control to processManager in kernel)
* int 0x2A - Free : No behavior (transfers control to processManager in kernel)
* int 0x2B - Free : No behavior (transfers control to processManager in kernel)
* int 0x2C - PS/2 Mouse : No behavior (transfers control to processManager in kernel)
* int 0x2D - FPU or other processor : No behavior (transfers control to processManager in kernel)
* int 0x2E - Primary ATA : No behavior (transfers control to processManager in kernel)
* int 0x2F - Secondary ATA & Spurious : Ignores spurious or no behavior (transfers control to processManager in kernel)
* int 0x30 - System Call : Transfers control to sysCall in kernel

> For a more detailed explanation of the exceptions, see [OSDev Wiki's exceptions page](https://wiki.osdev.org/Exceptions)

## ISRs

The interrupt handlers work by far calling a function located in the kernel. Since gcc compiles our C functions to work with near calls, we need to add the code segment as a parameter to the C function and use inline assembly to return. All ISRs either transfer control to the processManager or the sysCall. The processManager expects a single argument containing how to handle to process, and the sysCall expects two arguments, one being which system call to call and the other being a pointer to the parameters. The pointer to the parameters should be the virtual address for the application, the kernel will translate it to a virtual address for the kernel. If the system call expects a single argument, then the pointer to the parameters argument should instead contain the single argument. All system calls should be done through a standard library function, as it will have the correct implementation for transfering control to the kernel. Passing invalid arguments to a system call will either terminate the userland program or will have no effect (possibly also returning an operation failed value back to the program). Some system calls will not return program control back to the user (such as the kill system call).