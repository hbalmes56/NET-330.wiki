# Small Enterprise Class Lab

***

# Goal

 - Build the following in packet tracer

![{F4627FFB-F940-4E24-AC52-5B504960B899}](https://github.com/user-attachments/assets/1d82adf5-0239-44bc-a479-14d7685f6108)

***

# VLAN Assignments

![{286D02EC-FB6B-4710-AF74-34DAEF732BFF}](https://github.com/user-attachments/assets/c8f55e3c-7129-4923-9130-511d77d1b419)

***

# Completing the Lab

 - For this lab I started by adding all the devices into packet tracer
 - I replaced the Cat switches with Core switches (as packet tracer no longer has cat switches)
 - From here I looked at the IP assignments and VLAN chart to assign the correct IPs, Masks, and Gateways to my PCs
 - Then I went through and added ALL the VLANs to each Core Switch.
 - From here I went a wired everything up and made sure I was consistent with which ports I used to make it easier on me
 - Then I made sure to run the following commands in my Core Switches...

**WEST-MLS:**

![{41532AAF-10FB-4943-B834-0E5D196301B8}](https://github.com/user-attachments/assets/4c0e10f8-d299-4d15-9c44-b9857fc73b39)

**CENTRAL-MLS:**

![{890F86E2-2181-4E69-8B5A-404C5CD90E31}](https://github.com/user-attachments/assets/963f4695-37d1-41ad-a116-c32fbd713014)

**EAST-MLS:**

![{F5046684-E6B9-4EA9-9236-9CE21EBC158D}](https://github.com/user-attachments/assets/121d77b1-31ed-411b-87dc-bc6226858580)

***

 - I then needed to ensure that the correct VLANs were assigned to their ports, and made necessary ports TRUNK as well
 - I made the Core Switch port connecting to the switch a TRUNK port
 - And I assigned the switch ports to their corresponding VLAN number that went with the IP

***

### END OF LAB 