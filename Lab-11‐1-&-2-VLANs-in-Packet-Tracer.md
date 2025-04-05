In This lab we made three Vlans and had the PCs on each Vlan ping each other to ensure it was functional. 

Here is a step by step guide on how to make a VLAN the process is as follows

Select desired switch

click VLAN database

input a number (Other then 1)

name the network

then click add 

after that go to desired Ethernet port and change the Access Vlan from 1 to the desired Vlan number 


That is how you make or set up a Vlan. In order to set up the proper port(a trunk port) to connect switches you have to follow these steps 

Select desired switch

Go down to GigabitEthernet

Change the option to the left of the VLAN from Access to trunk

Make sure all desired Vlans are checked as well as default Vlans

Awesome sauce you just configured a Vlan, access port and Trunk port 
Entry for configuring an interface as a Trunk port


After this for the second part of this lab we had to make a router on a stick, to do this we change the third floor switch's GigabitEthernet0/1 to Trunk

After that Connect it to the router then we have to define the Vlans on the router just like we did on the switches. 

There was some troubleshooting done prior to us starting this lab so all we had to do to solve the issue was input the following code in CLI when we got to CLI we had to ensure we where at Router# we can do this by typing exit until we get here, if we go to far and see this Router> then simply type enable, to solve the issue.

config t
interface FastEthernet0/0.10
no encapsulation dot1Q 10 native
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0


After this then I was able to ping from Pc to Pc across Vlans 