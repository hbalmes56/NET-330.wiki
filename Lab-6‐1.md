# NAT CONFIGURATION

***

 - For this lab I configured static NAT on a packet tracer file
 - My task is to configure NAT on Router 1 to translate  to the web server's local IP of 10.0.0.2 to a public address of 50.0.0.1

***

![image](https://github.com/user-attachments/assets/59604214-2297-4317-ab32-233c2a238c7d)

***

 - Run the following commands on Router 1...

![image](https://github.com/user-attachments/assets/d44c06d5-ce6f-4fc1-84c5-f93cfa04735b)

***

 - Run the following commands on Router 0...

![image](https://github.com/user-attachments/assets/a951dbb3-8424-4890-a092-d95318f80494)

***

 - From here we can create routes on each of the routers!
 - On R1...

![image](https://github.com/user-attachments/assets/672b38a5-c8cb-42aa-ba4f-51e098f95757)

 - On R0...

![image](https://github.com/user-attachments/assets/3a66228a-1c3e-4754-b638-a0b48e8d7e2c)

***

 - After all these configurations, I then needed to configure static NAT on Router 1
 - I did this by defining "Inside" and "Outside" on my NAT interfaces
 - Inside vs Outside refer to the physical location of the real owner of the address in question
 - I ran the following commands on R1...

![image](https://github.com/user-attachments/assets/68bdb126-d615-4791-8396-d81026b355fe)

![image](https://github.com/user-attachments/assets/fb8f1008-f2ae-4377-a447-80a739afc635)

***

 - From here I could successfully access the Web Server with the NAT address of 50.0.0.1 on any of my PCs!

***

### END OF LAB