# Design Addressing

 - First off, I needed to make sure my 10.19.0.0./16 network table is fully filled out.
 - This table, completed, looks like the following...

![{E7FACAF4-7514-4680-99AF-40A1967F8696}](https://github.com/user-attachments/assets/a2dddb06-7096-4e6c-a594-3d6264080833)

***

# Building Network in Packet Tracer

 - Firstly, I needed to add VLANs to the VLAN database in the different switches
 - VLAN 100 (FacStaff) and 110 (Student) were added to all switches
 - VLAN 130 (Lab1) was added to East-02 switch
 - VLAN 140 (Lab2) was added to West-02 switch

***

# Edge Configuration

 - Then I needed to assign the VLANs to the correct ports...
 - VLAN 100 assigned on ports 4-12 on ALL EDGE SWITCHES
 - VLAN 110 assigned on ports 13-20 on ALL EDGE SWITCHES
 - VLAN 130 assigned on ports 21-24 on EAST-EDGE SWITCH
 - VLAN 140 assigned on ports 21-24 on WEST-EDGE SWITCH

(you can either manually configure these switches in the CONFIG tab, or you can type them out in the CONFIG COMMAND PROMPT)
![{D7CB744D-FAC6-4F32-97DE-01DB37930097}](https://github.com/user-attachments/assets/1ce7726e-da85-48ba-a33e-36d645c9deb9)

***

# Configure End User Devices

 - Then I went through and assigned the correct IPs, Netmasks, and Gateways to the different PCs in the file
 - After that step is complete I then connected all the PCs to the Switches with Copper wires

***

# Configure Trunking

 - The next step is trunking the Core Switches
 - I had to add all the VLANs (100, 110, 130, 140) to the database in the Core Switches
 - Then I configured FastEthernet 0/1 and 0/2 as trunk ports
 - All of the Edge Switches also got FastEthernet 0/1 configured as a trunk port
 - Once again Cables, this time Cross-Over cables, were connected between the Edge Switches and Core Switch trunk ports

***

# Enable Routing

 - Use the East-Core Switch as the Router
 - Follow this format to enable routing on the East-Core Switch, replacing the IP with my 10.19.0.0 network IPs

![{28C6ED14-8249-4DEF-9A47-5B3A12E13D34}](https://github.com/user-attachments/assets/c867b034-76b6-418a-93da-28c441a249ca)

***

# Configure East/West Trunk

 - The final step is to configure the Gigabit Ethernet 0/1 on both East and West Core Switches as trunk ports
 - Then connecting a Cross-Over wire between the two ports will allow pinging between all devices

***

### END OF LAB