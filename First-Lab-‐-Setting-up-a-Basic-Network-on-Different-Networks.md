First you have to make the network, for example set up a couple Pc's and 2 switches and a router. For the PCs connect 2 to a switch and connect the other 2 to the other switch. Now connect the 2 switches to the router. You can connect the pcs and the switches with a copper straight-through cable and the same with the switches to the router. Now you have to configure the Pcs with Ip addresses.

In the example I have I set the pcs to 10.1.1._ and on the second network I have 192.168.1._ ; the blank is for the host device. So with that said I set up each Ip address on the computers for both networks. Next you want to make a default gateway for the switch to the router. In order to do this I used the network Id and set it to 10.1.1.3 and 192.168.1.3. The purpose of the default gateway is so the packets can be sent from one network to the next. 

Now you have to go into each pc and set the default gateway to the same one on the network. For the pcs connected to switch0 I set the default gateway to 10.1.1.3 and for the pcs connected to switch1 I set the default gateway to 192.168.1.3. Now you can test the connectivity between the two networks by clicking on the "Add Simple PDU (P)" and then click on the computer from the first network and then click on where you want the packet to be sent to on the second network. Once you do this go ahead and click on the simulation mode in the bottom right hand of the screen.

Now once your in simulation mode you can click on the play button to show the packets being sent from the pc to the switch, then to the router, then to the other switch on the other network and lastly to the other computer.

If the packet says it failed try it again until it works, you can also hit the delete button next to the failed attempts to clear out all the past failed attempts.

DO NOT FORGET to configure the router with the default gateway and the subnet mask. For example for Gig0/0/0 set the ip address to 192.168.1.3 and for Gig0/0/1 set the ip address to 10.1.1.3 and the subnet mask. If you do not configure the router then the 2 networks will not be able to communicate with each other.
