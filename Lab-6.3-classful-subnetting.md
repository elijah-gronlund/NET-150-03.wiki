In this lab we used packet tracer to create thee networks that ate connected to each other an Ireland, skiff, and foster network. We then had to send PDU files across the network from one to another. 

I specifically had trouble with this I ended up having to delete my original networks and remake the whole thing, this was very frustrating given that I had already done all the work and packet tracer simply was not working. However once I remade my network I was able to easily complete the lab.


Important things to mention/ info on configuring 
RIP: this program allows the router to advertise its IP when adding an IP to rip make sure to go into CLI and type version 2 

Example of a properly configured networks 

- Router 1

Gigabit Ethernet  0/0/0 
ipv4: 192.25.10.33
subnet mask: 255.255.255.224
RIP 
Network address: 192.25.10.0

Serial 0/1/0
clock rate: 64000
ipv4: 192.25.10.129
subnet mask: 225.255.255.224

PC0
Default gateway: 192.25.10.33
Fast Ethernet 
ipv4: 192.25.10.34
subnet mask 255.255.255.224

PC1 
Default gateway: 192.25.10.33
Fast Ethernet 
ipv4: 192.25.10.35
Subnet Mask: 255.255.255.224

- Router 2

Gigabit Ethernet  0/0/0 
ipv4: 192.25.10.65
subnet mask: 255.255.255.224
RIP 
Network address: 192.25.10.0


Serial 0/1/0
clock rate: 64000
ipv4: 192.25.10.130
subnet mask: 225.255.255.224

PC0
Default gateway: 192.25.10.65
Fast Ethernet 
ipv4: 192.25.10.66
subnet mask 255.255.255.224

PC1 
Default gateway: 192.25.10.65
Fast Ethernet 
ipv4: 192.25.10.67
Subnet Mask: 255.255.255.224
