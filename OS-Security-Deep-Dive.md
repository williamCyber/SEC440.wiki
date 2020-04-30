# William Standen - BIOS Security and USB device protection

## Description of project
For my project I chose to examine Centos 8's USB device installation options and in the process I also researched and learned about password protecting BIOS boot options. The purpose for implementing these security options is to prevent someone from booting your web server from a USB or using USB's to corrupt the Centos 8 configuration with physical access.

These steps can be implemented on Centos and RHEL 7 and older!

## Implementation

### Pre-step: Ensure that Centos 8 boots

Ensure that your Centos 8 box actually boots normally and that you can login as root or elevate to root in the terminal. (This guide uses a barebones Centos 8 Graphical VM on VMWare Workstation)

### Step One: Restart the VM and Enter the BIOS

Restart the VM using the VMWare HUD. Then, as the system boots hit escape until this menu pops up. *If you mash ESC when the menu pops you can exit the menu and resume the normal boot process*

