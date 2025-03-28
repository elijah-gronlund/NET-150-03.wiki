In this lab we are learning about RIP version 2 and how it works with Cisco Packet tracer, We will be making a basic topology and enable RIPv2 on the routers and then configure them to advertise the network so they can be communicated with.

Dynamic is for routers that are directly connected

Static are routers that are not directly connected 

Max number of hops with RIP is 15
RIP uses hop count as a metric 

Cisco routers don't have RIPv2 enabled by default so we have to enable then using the version 2 command in RIP router configuration mode 


- How RIP works 

RIP sends its full routing table to all connected routers every 30 seconds, triggered updates may also occur if a router goes down.

In order to configure RIP you have to enable it on each router, and declaring which directly connected networks it should advertise to.

To configure Rip follow these steps (Only type what's inside parenthesis) 

Step 1 : Click on your router 

Step 2 : Select config tab and select RIP 

Step 3 : Go into CLI 

Step 4 : Type (router rip) and enter

Step 5 : Specify version type (version 2) 

Step 6 : Specify the networks directly connected only the networks directly connected to that router by using network (Ip address) 



in order to see all the networks in your RIP is sending go into CLI
When you are there type exit until you are ta the route of your CLI it should just be R# as the Command line interface. Then enter 

"show ip route"

This will give you a table including all of the networks that your table has and is sending in its RIP.

In order to see your RIPv2 packets you have to follow a few steps 

Step 1 : in the bottom right click simulation 

Step 2 : click Show all/none 

Step 3 : Click edit filters then select RIP

Step 4 : Click the fast forward button a bunch in order to generate a lot of RIP packets you can then examine and look at 



