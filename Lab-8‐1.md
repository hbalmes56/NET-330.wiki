# Configure OSPF using this starter file in Packet Tracer

 - Use the following starter file and networking table
 - Birth day is the 19th so all x's will equal 19

![image](https://github.com/user-attachments/assets/44fcc6a5-5771-44ea-b281-7565b53bd9a3)

![image](https://github.com/user-attachments/assets/066b78e6-16af-4486-825c-b1da6ee2d4cb)

***

 - Firstly I added my name as part of the host name on all of the routers in the CLI
 - Then I went through and assigned ALL IP's to all the correct machines
 - After that it was time to configure OSPF
 - I did so by running the following commands:

**router ospf [instance number]**

**network [network address] [wildcard address] area 0**

***

# Some things to note:

 - The instance number I used was 1 in this scenario
 - The wildcard address is the opposite of the subnet mask... for example: subnet of 255.255.255.248 would have a 0.0.0.7 wildcard mask... 255-248=7

***
# All Commands on Routers

 - Border Router

**router ospf 1**

**network 10.9.1.0 0.0.0.7 area 0**

 - Data Center Router

**router ospf 1**

**network 10.9.1.0 0.0.0.7 area 0**

**network 10.9.1.32 0.0.0.3 area 0**

**network 10.9.1.20 0.0.0.3 area 0**

 - West Router

**router ospf 1**

**network 10.9.1.32 0.0.0.3 area 0**

**network 10.9.40.0 0.0.0.255 area 0**

 - East Router

**router ospf 1**

**network 10.9.1.20 0.0.0.3 area 0**

**network 10.9.20.0 0.0.0.255 area 0**

***

### END OF LAB