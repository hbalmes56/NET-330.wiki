# Configure DHCP Server

 - By using the packet tracer file from the previous lab, I then started to configure the server to enable DHCP
 - I went into the DHCP tab and made pools for all of my VLANs
 - I needed to make sure I had the correct default gateway, starting IP address, Subnet Mask, and Maximum users.
 - Once that was all set I went through all my VLANs and made sure they all matched up.

***

 - After this I was able to test the DHCP server
 - By adding a workstation directly to the East Core Switch, I could see that it received an IP address from the DHCP server. 
 - I needed to make sure that I ran the command **ip helper-address** for each VLAN in my East Core Switch.

***

 - After this I could go into each of my workstations and enable DHCP so they all receive IP addresses from my server
 - Then I was able to ping all my workstations!

***

### END OF LAB