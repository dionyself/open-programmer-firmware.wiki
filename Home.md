# Welcome to the open-programmer-firmware wiki!

## USB & HID firmware (v0.10.0)

In order to use the USB interface included in some PIC devices we need a firmware that implements one of the classes defined by the USB consortium or a new one; I opted for the HID class, which is supported natively by all operating systems and so doesn't need any driver. Maximum allowed speed is 64KB/s, although with my application I measured something in the range 20-40 KB/s, certainly enough to program devices with memory of 100KB at most.

Like all USB devices this one too has a vid and a pid; these are usually obtained under payment; I got a combination for free from pid.codes: 0x1209&0x5432; anyways it's possible to configure both, so I leave the choice to the user.

The programmer appears to the system as a HID device that exchanges 64 bytes packets every 1 ms.
The USB firmware comes from a nearly unknown open source project, written by Alexander Enzmann, which I modified and adapted to the MCC18 compiler.
I wrote a brief guide on how to use it; to my knowledge this is the only open source firmware with HID support and GPL license.

My programmer code simply adds a command interpreter that drives the microcontroller's outputs according to a set of instructions.
The main control cycle waits for a packet from USB, then executes commands in sequence while managing communication tasks; at the same time a control function is called periodically by a timer interrupt and keeps the DCDC regulator output voltage constant.

Building the project requires only free programs: MPLAB and MCC18 student version, which are unfortunately only available for the windows (in)operating system.
It's certainly possible to compile with SDCC, but some changes are needed to the source code.
Everything is given under the GPL2 license.

Here is the complete MPLAB project, here the hex file only.
Here a version (0.8.0) for 18F2450 (with reduced functionality, see the circuit).

### Contacts
For informations or comments:
Alberto Maccioni  email.png
You can also post your questions on the forum on sourceforge.

### Thanks
I'd like to thank all the people that contributed to the growth of this project, in particular: Anselmo for helping with linux/git, Sandro for the highly professional PCBs, Alessandro for testing many devices, Ken for testing many AVR devices, Luigi for testing OneWire memories, Mihaly for testing SPI Flash memories.