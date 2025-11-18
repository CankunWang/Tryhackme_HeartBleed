---

Title: "HeartBleed — TryHackMe Writeup"
Author: Cankun Wang
date: 2025-11-18
tags: [tryhackme, writeup]

---

##Task

﻿In this task, you need to obtain a flag using a very well-known vulnerability. Make sure you pay attention to all the information and errors displayed. Pay particular attention to how web servers are configured.

##HeartBleed

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-29-36-image.png)

http://heartbleed.com/



#Scanning

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-30-06-image.png)

As usual, we start with nmap scanning.

We can find that there are one unusual port 111 is opened and one port 443 is opened. Port 111 is running rpcbind service and 443 us used for ssl.

Let's try to use curl to access the target through port 443.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-40-48-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-41-00-image.png)

It returned 400 bad request. 

I want to use openssl to scan for any possible info about heartbleed because this room's name is about heartbleed. But there is no find.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-56-05-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-56-25-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-15-56-32-image.png)

Let's come back to the nmap. The task mensions that "you need to obtain a flag using a very well-known vulnerability". Let's use nmap's script to do another scan.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-05-09-image.png)

After the scan, it shows that port 443 is vulnerable to heartbleed attack.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-36-43-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-36-59-image.png)

#Exploit

Now let's use metasploit framework to help us proceed.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-37-24-image.png)

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-37-32-image.png)

After setting the RHOSTS, let's run this.

Because the heartbleed will cause the information leak, we should carefully read the output.

![](C:\Users\Administrator\AppData\Roaming\marktext\images\2025-11-18-16-41-08-image.png)

The output already shows the flag. But to be honest, I recommand to save the output in a file and search for the flag. Don't just use your eyes.

Thanks for reading!
