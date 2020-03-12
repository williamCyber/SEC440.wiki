# Network Privacy: Libreswan VPN

## What is Libreswan?
Libreswan is a free software implementation of the most widely supported VPN protocol using IPsec and IKE (Internet Key Exchange). There are different flavors of the software that are compatible with most Linux and Windows configurations.

## Our Project
Our project was to use Libreswan to forge a secure VPN tunnel between wan-xubuntu (Our Ubuntu box on the WAN) and web02 (Our centos 7 apache server on the LAN).

## Configuration
We started our configuration with downloading required packages and the Libreswan software with the following commands.

Install Libreswan
1. sudo yum install libreswan (centos)
2. wget https://download.libreswan.org/libreswan-3.20.tar.gz
3. Tar that file using: tar -xzf libreswan-3.20.tar.gz
4. Cd into that file
Install packages
1. sudo apt install libnss3-dev libnspr4-dev pkg-config libpam-dev libcap-ng-dev libcap-ng-utils libselinux-dev libcurl3- 
   nss-dev flex bison gcc make libldns-dev libunbound-dev libnss3-tools libevent-dev xmlto libsystemd-dev git devscripts 
   build-essential fakeroot libsystemd-dev

After installing all the necessary packages and downloading the software. Running the following commands allowed us to initialize nss and generate unique RSA keys on each of the boxes. (To clarify you will have to run these commands on each box to generate the keys unique to that box.)

1. Sudo ipsec initnss 
2. sudo ipsec newhostkey --hostname `hostname`
   (‘hostname’ is replaced with the hostname of the box the command is run on)
3. sudo ipsec showhostkey --list
   This command will show you the key that was created
4. sudo ipsec showhostkey  --ckaid edf4de29e0c73d04df00c3c9a2425165f8717a08 --left | grep 'leftrsasigkey'
   If you have already run this command on one box change left to right in the command
   This command will generate the full value that you will need to enter into the conf files later on.

After doing this, we set up our config files. The following screenshots show our edited config files on each of the boxes:

WAN (left box)
![](https://github.com/williamCyber/SEC440/blob/master/1.PNG)


LAN (right box)![](https://github.com/williamCyber/SEC440/blob/master/2.PNG)


Then copy both of those config files to a file called host-host.conf

After that we needed to configure the firewall on our centos 7 box using the following commands:
    $ sudo firewall-cmd --zone=trusted --add-port=500/udp --permanent
    $ sudo firewall-cmd --zone=trusted --add-port=4500/udp --permanent
    $ sudo firewall-cmd --zone=trusted --add-protocol=50 --permanent
    $ sudo firewall-cmd --zone=trusted --add-protocol=51 --permanent

After that we start ipsec with sudo systemctl start ipsec and run sudo ipsec verify to verify that all of our correct config options were loaded properly. The output should look like this:

![](https://github.com/williamCyber/SEC440/blob/master/3.PNG)

At that point we can verify the VPN tunnel using: tcpdump -n -i [interface name] esp or udp port 500 or udp port 4500

## Network Diagram
![](https://github.com/williamCyber/SEC440/blob/master/4.PNG)

## Problem:
	Certain computers on the LAN need to be able to have full unrestricted access to the internet. Instead of writing specific rules in the vyos config we will implement a vpn solution that will initiate a connection to the outside beyond the vyos firewalls.

##Solution 
LibreSwan vpn is a flavor of openswan vpn used on some distros of linux, like arch.
