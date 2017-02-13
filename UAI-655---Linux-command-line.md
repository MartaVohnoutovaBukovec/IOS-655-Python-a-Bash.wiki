# UAI 655 - Linux command line

The study guide is [Linux Fun](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/linuxfun.pdf). Because the target of the course is Python - you do not need to know all, we go through only basics. In the [Bash course](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash) you will find out also the previous Bash lectures. There is also [a complete Ubuntu manual](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/Getting%20Started%20with%20Ubuntu%2014.04.pdf) 

**Log in**
* user: student1..20
* password: UAI655

```diff 
-`Ctrl Alt t` start terminal
```
We will play only with the command line.

```diff 
-
```


```diff 
-marta@marta-ubuntu:~$ whoami
marta

-marta@marta-ubuntu:~$ hostname
marta-ubuntu

-marta@marta-ubuntu:~$ date
Po úno 13 14:24:40 CET 2017
```
Network informations

```diff 
-marta@marta-ubuntu:~$ ifconfig
eth0      Link encap:Ethernet  HWaddr 00:21:70:ef:22:36  
          inet addr:192.168.20.8  Bcast:192.168.20.255  Mask:255.255.255.0
          inet6 addr: fe80::57a6:340:c8e1:b287/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:246931 errors:0 dropped:0 overruns:0 frame:0
          TX packets:169001 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:283260350 (283.2 MB)  TX bytes:64995600 (64.9 MB)
          Interrupt:22 Memory:f6ae0000-f6b00000 

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:4384 errors:0 dropped:0 overruns:0 frame:0
          TX packets:4384 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:750498 (750.4 KB)  TX bytes:750498 (750.4 KB)

wlan0     Link encap:Ethernet  HWaddr 00:21:5d:6e:25:ba  
          inet addr:192.168.20.15  Bcast:192.168.20.255  Mask:255.255.255.0
          inet6 addr: fe80::221:5dff:fe6e:25ba/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:12838 errors:0 dropped:0 overruns:0 frame:0
          TX packets:1029 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:1382312 (1.3 MB)  TX bytes:176111 (176.1 KB)
``` 
By shutting down the network interface and enabling it again, we force Debian to renew an
ip address from the bridged network. **It is commands for edministrators.**

```diff 
+# do not run ifdown while connected over ssh!
-ifup -a
-ifdown -a
-ifup eth0
-access denied
```
Access to administrators rights
```diff 
-marta@marta-ubuntu:~$ ifup -a
ifup: failed to open lockfile /run/network/ifstate.lo: Permission denied
-marta@marta-ubuntu:~$ sudo -i
[sudo] password for marta: 
-root@marta-ubuntu:~# exit
logout
-marta@marta-ubuntu:~$ sudo su
root@marta-ubuntu:/home/marta# exit
exit
```











