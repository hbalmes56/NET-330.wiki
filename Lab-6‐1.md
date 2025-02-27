# NAT CONFIGURATION

***

 - For this lab I configured static NAT on a packet tracer file
 - My task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2 to a public address of 50.0.0.1

***

![image](https://github.com/user-attachments/assets/59604214-2297-4317-ab32-233c2a238c7d)

***

 - Run the following commands on Router 1...

**Router>enable**
**Router#configure terminal**
**Router(config)#hostname R1**
**R1(config)#interface fastethernet 0/0**
**R1(config-if)#ip address 10.0.0.1 255.0.0.0**
**R1(config-if)#no shutdown**
**R1(config-if)#exit**
**R1(config)#interface serial 0/0/0**
**R1(config-if)#ip address 20.0.0.2 255.0.0.0**
**R1(config-if)#no shutdown**
**R1(config-if)#exit**

***

 - Run the following commands on Router 0...

**Router>enable**
**Router#configure terminal**
**Router(config)#hostname R0**
**R0(config)#interface fastethernet 0/0**
**R0(config-if)#ip address 30.0.0.1 255.0.0.0**
**R0(config-if)#no shutdown**
**R0(config-if)#exit**
**R0(config)#interface serial 0/0/0**
**R0(config-if)#ip address 20.0.0.1 255.0.0.0**
**R0(config-if)#clock rate 64000**
**R0(config-if)#bandwidth 64**
**R0(config-if)#no shutdown**
**R0(config-if)#exit**

***

 - From here we can create routes on each of the routers!
 - On R1...

**R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1**

 - On R2...

**R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2**

***

 - After all these configurations, I then needed to configure static NAT on Router 1
 - I did this by defining "Inside" and "Outside" on my NAT interfaces
 - Inside vs Outside refer to the physical location of the real owner of the address in question
 - I ran the following commands on R1...

**R1(config)#interface fastEthernet 0/0**
**R1(config-if)#ip nat inside**
**R1(config-if)#exit**
**R1(config)#interface serial 0/0/0**
**R1(config-if)#ip nat outside**
**R1(config-if)#exit**
**R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1**

***

 - From here I could successfully access the Web Server with the NAT address of 50.0.0.1 on any of my PCs!

***

### END OF LAB