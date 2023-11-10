# Main Lab
### Overview
For this lab I worked in packet tracer to create VLANs.
**Objectives:**
* Familiarize myself creating VLANs in packet tracer
### Part 1 - Separate VLANs

In this scenario, the VLANS are for physically distinct units that are separated and housed in various office areas within an organization, with three of the nodes already configured for me. I began by defining the Admin vlan on the switch by going to the Central Switch and then the Config tab. I then clicked on the VLAN database, and created vlan 30 and labeled it Admin.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/8909b6dc-e2d0-4e6c-b219-de5a8e017f5f)

Next, I assigned VLAN 30 (Admin) to a port on the switch by going to FastEthernet 0/15 and changing it to VLAN 30.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/be1989d2-205d-4597-a7b5-619ef13c5aa7)

I then hooked up the Admin switch to the Central switch using a crossover cable, I connected port 24 on the Admin switch and port 15 on the Central Switch.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/f974664c-d96a-485f-abb1-43a9ef409075)

After this I added two PCs to the network configuring their gateway address,  IP addresses, and netmasks. I then hooked them up to the Admin switch.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/8b17b546-a228-41b7-ab03-cc1d3df364eb)

After this I pinged from different VLANs to show that they will not communicate but I am able to communicate across admin1 and admin2.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/e7e79515-25fa-45c4-b1a8-5681f1b060e1)
