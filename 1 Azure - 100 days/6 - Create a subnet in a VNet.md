## Task:

![](../99%20Print%20screens/Pasted%20image%2020261224120157.png)


___

I'll just create a /24 inside the /16

- I've documented how to create a vnet in [Challenge 4](4%20-%20Creating%20a%20VNet.md) so I'll just skip the screenshots on this one.

1. While creating a VNet with the block they ask "10.0.0.0/16", you can also add a subnet.

![](../99%20Print%20screens/Pasted%20image%2020261224120637.png)

- IPV4 address range is the VNet created

- Starting address and range will be our subnet so we give it the network IP (Which is 0 in this case) and then the subnet mask

![](../99%20Print%20screens/Pasted%20image%2020261224120857.png)

___

Then it looks like this in the VNet wizard:

![](../99%20Print%20screens/Pasted%20image%2020261224121026.png)

- Just finish the wizard and you'll have the subnet

___

#### Adding a subnet to an already existing VNet is just as simple


1. You search the for the VNet resource where you want to add it and click "subnets"

2. Just press the + button 

![](../99%20Print%20screens/Pasted%20image%2020261224121753.png)

3. Create a new subnet in the /16 range from your VNet again


![](../99%20Print%20screens/Pasted%20image%2020261224121901.png)