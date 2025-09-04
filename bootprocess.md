# THE BOOTING PROCESS


#### Recap Boot Process :

1. Power supply sends power to the motherboard, which activates the boot process.

2. POST (Power On Self Test) instructions are stored in a ROM (Read Only Memory) chip, as part of the BIOS (Basic Input Output System).

3. The POST runs through series of tests to ensure that everything is working.
4. Most POST sequences will have a combination of audible and visual messages to let you know what is or isn’t working. These are the beeps you generally hear when the computer is booting up.
5. The POST checks your video card. At that point you will see information of the POST on the screen. 
6. The POST send checks to make sure it can find the CPU and that it is communicating in a form of a very small signal -ping.
7. Then it checks your RAM. This is a very basic check of whether it can communicate with the RAM.
8. Now it checks for keyboards and mouse. Depending upon the type of keyboard you have, you might see the keyboard’s lights flash. At this point you would normally see an indication on the screen of how you could enter the BIOS setup program in your computer. Each BIOS software vendor would have a different keystroke, but it is often either F2, F10 or DEL.

9. Your computer can be set to boot from your hard drive, or from your CD or a USB drive or even from the network.
10. If you want to boot from a CD or a USB device, you may need to change the boot order.
11. Most computers are setup to check their optical drives first. This makes it easier during new installs of operating systems.
12. Then they check their first hard drive, drive 0.

13. POST is looking for the MBR (Master Boot Record). This is always at Cylinder 0, Head 0, Sector 1, or 0,0,1. It points to the Boot Sector. 
14. Once the MBR is found, the control is passed from the POST to the Operating System referenced in the MBR.
