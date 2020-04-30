# William Standen - BIOS Security and USB device protection

## Description of project
For my project I chose to examine Centos 8's USB device installation options and in the process I also researched and learned about password protecting BIOS boot options. The purpose for implementing these security options is to prevent someone from booting your web server from a USB or using USB's to corrupt the Centos 8 configuration with physical access.

These steps can be implemented on Centos and RHEL 7 and older!

## Implementation

### Pre-step: Ensure that Centos 8 boots

Ensure that your Centos 8 box actually boots normally and that you can login as root or elevate to root in the terminal. (This guide uses a barebones Centos 8 Graphical VM on VMWare Workstation)

### Step One: Restart the VM and Enter the BIOS

Restart the VM using the VMWare HUD. Then, as the system boots hit escape until this menu pops up. *If you mash ESC when the menu pops you can exit the menu and resume the normal boot process*

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BOOT.PNG)

Then, using the arrow keys, navigate to the "Enter Setup" option and hit enter.

### Step Two: Set Security Passwords and other options

Once in the setup BIOS menu, navigate to the Security Tab. At first you will only be able to select the "Supervisor Password" option. Hit enter on that option and set the supervisor password for the machine.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BIOSpassword1.PNG)

Once that password has been set the rest of the options will open up! You should set the user password and change the "password on boot option" to Enabled.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BIOSpassword2.PNG)

After that hit F10 to save and exit. It should prompt you to enter the supervisor password you just set.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BIOSpassword3.PNG)

## Step Three: Disable USB Storage Devices and Blacklist them

Now that we've added a layer of security to the bios boot options we want to take extra care to use built in Centos 8 modules to prevent the system from running installation on USB storage devices.

su to root or use sudo to run this command.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/DisableUSB1.PNG)

Doing this will disable the module that will auto install USB storage devices. However, to be extra sure that this won't bite us we want to take the time to black list USB storage device installs. We need to either make and write to blacklist.conf or append the already existing file. Start with the following command.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BlacklistUSB1.PNG)

If it comes up as new file write in the following line of code on the first line. If the file is already populated, just append this line after the last line of existing code.

![](https://github.com/williamCyber/SEC440/blob/master/OSSec/BlacklistUSB2.PNG)

## Conclusion

This project looked at two practices that fall under BIOS and boot hardening. In Centos 8, an unprotected BIOS can easily be exploited as it essentially runs its own web server for boot operations that can be remotely connected to. Unsecured BIOS is a serious vulnerability that is simple to lock up.