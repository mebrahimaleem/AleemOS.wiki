# AleemOS Wiki

## Introduction

The AleemOS is a hobby OS with the future goal of being able to execute an ELF file from a FAT12 filesystem. The operating system (OS) is still in development and is not currently capable of doing much. The AleemOS code is divided into 3 parts:

1. [Boot Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#boot-code)
2. [Kernel Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#kernel-code)
3. [Driver Code](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation#driver-code)

> For more information on the different parts of the OS, see the [code explanation](https://github.com/mebrahimaleem/AleemOS/wiki/Code-Explanation)

Each part of code has their own directory, respectively named [boot/](https://github.com/mebrahimaleem/AleemOS/tree/main/boot), kernel/, and driver/. Each part has a designated role in the function of the OS.

## Running The Operating System

The OS can be built using the [Makefile](https://wiki.osdev.org/Makefile)'s recipe 'os' which will produce a flat binary file named build/os.img. Build the OS by running `make os` (Assuming you have [make](https://www.gnu.org/software/make/#download) installed). Ensure that the directory containing the [Makefile](https://wiki.osdev.org/Makefile) includes two directories, named build and mnt, with access rights to the root user. You must build the OS as root (or using the `sudo` command). The Makefile required [gcc](https://gcc.gnu.org/), [nasm](https://www.nasm.us/), and [fatattr](https://manpages.ubuntu.com/manpages/bionic/man1/fatattr.1.html), along with basic linux tools (cat, mount, Etc.) You can run the OS by:
* Copying build/os.img to a floppy or USB flash drive and configuring your device's BIOS to boot from another drive
* Running build/os.img in a hardware emulator (such as [Bochs](https://bochs.sourceforge.io/))
* [Creating a .cue file](https://videoconverter.wondershare.com/cue-converter/what-is-cue-file.html#:~:text=Step%201%3A%20Create%20a%20CUE,then%20set%20the%20file's%20extension%20.) and running it in a hardware emulator (such as [VirtualBox](https://www.virtualbox.org/))

> Some other virtual machines need your OS in a different format (such as .bin). Please reference your virtual machine's instructions for running flat binary OSs if none of the previous methods worked.