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

### Part 2 - Distributed VLANs

In this scenario, the VLANS exist in the same geographic location. I began by pinging from faculty to faculty computers, and student to student computers, and the finally a student to faculty computer, to show that when the VLANs are configured only computers on the same VLAN will be able to communicate with each other. This is because the VLANs are defined as VLANS 30 (faculty) and 40 (student), and
The switches are connected via trunk ports.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/c214440f-ef41-456e-a1b6-db357b0219af)

I then took a look at the Joyce switch, noting that each of ports are set to their appropriate VLAN, and that the port connecting Joyce to the central switch is using a trunk port, allowing it to communicate with the other switches.

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/b8833f35-9206-4c94-a06a-402677fa78c4)

After analyzing this switch, I went to configure the Foster switch in the same way. I created to VLAN entries in the VLAN database, setting the VLAN number of students to 40, and the VLAN number of faculty to 30. I then configured port 0/1 to use the faculty VLAN, and port 0/2 to use the student VLAN. Finally I went to port 0/24 and configured it as a trunk port with a range containing my VLANs. I then hooked up these accordingly with wiring. I then configured the student PC with an address of `216.93.140.5`, a subnet of `255.255.255.128`, and a default gateway of `216.93.140.1`. For the faculty PC I set it with an address of `216.93.140.133`, a subnet of `255.255.255.192`, and a default gateway of 216.93.140.129. When I completed this, all VLANs were able to communicate within their VLAN and not outside. I then pinged the faculty computer on Wick's switch from the faculty computer on Foster. 

![image](https://github.com/Isaiah-River/NET-215-Network-Protocols/assets/122812369/5d9e4447-ded2-41c4-81ea-22915fde54ea)



