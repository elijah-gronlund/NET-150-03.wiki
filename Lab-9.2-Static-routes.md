static is if it doesn't know the other networks and isn't connected
dynamic is if its directly connected to the other networks 


In this lab we had to make a Lan with 5 separate networks that could all communicate and talk to each other, In order to do this we had to do some  static routing. 

In order to do the routing between routers so each network can talk to each other we need to do static routing. 
lets make an example of a network and then I will document how to set that routing up.

Router: 0
Ethernet: 192.168.2.1
- Serial 0/3/0
Clock rate: 64000
IPv4 Address: 192.168.4.1
Subnet mask: 255.255.255.0

Router: 1
Ethernet: 192.168.1.1
- Serial 0/3/0
Clock rate: 64000
IPv4 Address: 192.168.4.2
Subnet mask: 255.255.255.0
- Serial 0/3/1
Clock rate: 64000
IPv4 Address: 192.168.5.1
Subnet mask 255.255.355.0

Router: 2
Ethernet: 192.168.0.1
- Serial 0/3/0
Clock rate: 64000
IPv4 Address: 192.168.5.2
Subnet mask: 255.255.255.0

We have to configure these routers so they can all talk to each other and are able to send packets across the network. In order to do that we use the IP Route command, If I wanted to configure router 0 here is what the commands would look like

Router(config)#ip route 192.168.1.0 255.255.255.0 192.168.4.2

Router(config)#ip route 192.168.0.0 255.255.255.0 192.168.4.2

Router(config)#ip route 192.168.3.0 255.255.255.0 192.168.4.2

This will they configure the network, If I wanted to do this for router 1 it would look like this 

Router(config)#ip route 192.168.2.0 255.255.255.0 192.168.4.1

Router(config)#ip route 192.168.0.0 255.255.255.0 192.168.5.2

And the last router router 2 would look like this 

Router(config)#ip route 192.168.2.0 255.255.255.0 192.168.5.1

Router(config)#ip route 192.168.1.0 255.255.255.0 192.168.5.1

Router(config)#ip route 192.168.3.0 255.255.255.0 192.168.5.1

One good thing to note is that these where apart of a 6 part network with 6 separate networks The following is the subnet table for that network 

Network | Network Address | Subnet Mask | First Usable | Last Usable | Broadcast | Ip for default router |  
-- | -- | -- | -- | -- | -- | -- | --
Network 1 | 192.168.0.0 | 255.255.255.0 | 192.168.0.1 | 192.168.0.254 | 192.168.0.255 | 192.168.0.1 |  
Network 2 | 192.168.1.0 | 255.255.255.0 | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 | 192.168.1.1 |  
Network 3 | 192.168.2.0 | 255.255.255.0 | 192.168.2.1 | 192.168.2.254 | 192.168.2.255 | 192.168.2.1 |  
Network 4 | 192.168.3.0 | 255.255.255.0 | 192.168.3.1 | 192.168.3.254 | 192.168.3.255 | 192.168.3.1 |  
Network 5 | 192.168.4.0 | 255.255.255.0 | 192.168.4.1 | 192.168.4.254 | 192.168.2.255 | no default Ip |  
Network 6 | 192.168.5.0 | 255.255.255.0 | 192..168.5.1 | 192.168.5.254 | 192.168.255 | no default Ip |  
