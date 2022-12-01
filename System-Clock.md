# The System Clock

##### [Back to Home](https://github.com/mebrahimaleem/AleemOS/wiki)

## Purpose

The purpose of the system clock is to be able to keep track of time down to millisecond accuracy. This allows implement microsecond delays which are essential for disk drivers, userland programs, and any other need to add a delay to the system.

## Implementation

The implementation of the system clock uses the PIT to trigger IRQ0 after a fixed amount of time. The IRQ0 handler uses the calculated value of how long each interval is before the PIT signals the IRQ. Every time the IRQ0 is triggered, the interval fractional milliseconds and whole milliseconds are added to the system time. This allows keeping track of time since we set up the system clock. Keeping track of the local time and date does not need to be implemented since we can use the RTC to get that informatio instead. The whole number of milliseconds and the fractional number of milliseconds are stored in the kernel data datastructure that was passed down by the bootloader.