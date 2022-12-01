# Keyboard Access

##### [Back to Home](https://github.com/mebrahimaleem/AleemOS/wiki)

## Purpose

The purpose of keyboard access is to provide a way to interact with the user. A keyboard is far easier to implement a driver for than a mouse. There are two general types of keyboards, PS/2 keyboards and HID Compilant Keyboards. Currently, only a PS/2 keyboard driver is implemented.

## Implementation

The PS/2 driver's implementation is based on IRQ1. IRQ1 is triggered everytime there is a keyboard change, so the driver scans the next keycode whenever it gets this interupt. The driver then determines how many more interupts to expect before the end of the keystroke. Finally, the driver combines the multiple bytes of the keystroke into a single 16 bit integer and adds it to an event queue, which represents a chain of keystrokes. This allows the userland to fetch the next keystroke whenever it is ready for it, instead of forcing the userland to process the keystroke immediatly. The driver also provides a way to translate the 16 bit keycodes into the more familiar 8 bit ascii encoding.