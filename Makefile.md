# The Makefile

##### [Back to Home](https://github.com/mebrahimaleem/AleemOS/wiki)

## Required Programs

The AleemOS build toolchain involves several steps, and requires multiple programs to compile. Here is a list of all the programs needed:
* gcc
* ld
* make
* nasm
* fatattr
* cat
* mount
* losetup
* dd
* echo
* cp
* truncate
* umount

> Many of these are already installed under common linux distributions

## The Toolchain

The OS itself is broken down into assembly and C code. Some assembly code, such as the MBR, VBR, and BOOT.BIN code are written in entirely assembly, and the rest are a hybird of C and assembly together. All pure assembly code is assembled with nasm directly to flat binary. All C and assembly mixed code are firt compiled into different ELF files and are finally linked together into a flat binary or executable ELF file. All the files, other than the MBR and VBR and put onto the filesystem, which is concatinated with the MBR.

## Building the OS

The actual build of the OS is fairly simple. First, ensure that all the required programs are already installed, then create three directories named 'build/', 'mnt/', and 'build/stdc/'. Ensure that each of the directories have read and write access by the superuser. Finally run `sudo make os` in the directory with the other three directories and the source code (inlcuding the makefile and the linkerscripts. You need to have superuser privilages to do loopback mounting, which is how the binaries are copied to the filesystem.  It is recomened not to have any loopback mounted devices when the operating system is being built. The final flat binary will be called 'build/os.img' after the build suceedes.