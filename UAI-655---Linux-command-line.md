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
-marta@marta-ubuntu:~$ whoami
marta

-marta@marta-ubuntu:~$ hostname
marta-ubuntu

-marta@marta-ubuntu:~$ date
Po úno 13 14:24:40 CET 2017

-marta@marta-ubuntu:~$ uname -a
Linux marta-ubuntu 4.4.0-59-generic #80-Ubuntu SMP Fri Jan 6 17:47:47 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux

-marta@marta-ubuntu:~$ ls
Desktop                                Pictures
Documents                              Public
Downloads                              __pycache__
examples.desktop                       skype-install.deb
Geocaching Akční filmy u Chlumčan.odt  skype-ubuntu-precise_4.3.0.37-1_i386.deb
IOS 655 Python a Bash                  Templates
jcupeople.aes                          upstart-udev-bridge.8092.pid
marta.py                               usb
Music                                  Videos

-marta@marta-ubuntu:~$ ls -lga
total 39520
drwxr-xr-x 30 marta     4096 led 31 17:06 .
drwxr-xr-x  3 root      4096 pro 15 20:48 ..
-rw-------  1 marta      825 led 31 15:11 .bash_history
-rw-r--r--  1 marta      220 pro 15 20:48 .bash_logout
-rw-r--r--  1 marta     3637 pro 15 20:48 .bashrc
drwx------ 26 marta     4096 led 31 10:02 .cache
drwx------  3 marta     4096 pro 15 21:12 .compiz
drwx------ 26 marta     4096 led  9 13:00 .config
drwxr-xr-x  2 marta     4096 pro 15 20:59 Desktop
-rw-r--r--  1 marta       25 pro 15 20:59 .dmrc
drwxr-xr-x  2 marta     4096 pro 15 20:59 Documents
drwxr-xr-x  3 marta     4096 úno 13 13:51 Downloads
-rw-r--r--  1 marta     8980 pro 15 20:48 examples.desktop
drwx------  4 marta     4096 led 31 17:07 .gconf
-rw-rw-r--  1 marta    17860 led 29 15:25 Geocaching Akční filmy u Chlumčan.odt
drwx------  3 marta     4096 pro 15 21:28 .gnome
drwx------  3 marta     4096 led 31 17:06 .gnupg
drwx------  2 marta     4096 led  6 08:36 .gvfs
drwxr-----  2 marta     4096 pro 15 21:22 .hplip
-rw-------  1 marta     2744 led 31 17:06 .ICEauthority
drwxrwxr-x  2 marta     4096 led  6 15:21 .idlerc
drwxrwxr-x 10 marta     4096 úno 13 13:51 IOS 655 Python a Bash
-rw-rw-r--  1 marta    18226 pro 14 10:51 jcupeople.aes
drwx------  3 marta     4096 led  8 13:35 .kde
drwx------  5 marta     4096 led  6 14:24 .local
-rw-rw-r--  1 marta       78 led 29 15:25 .~lock.Geocaching Akční filmy u Chlumčan.odt#
-rw-rw-r--  1 marta       25 led  6 15:21 marta.py
drwx------  4 marta     4096 pro 15 21:24 .mozilla
drwxr-xr-x  2 marta     4096 pro 15 20:59 Music
drwxr-xr-x  3 marta     4096 led  6 13:45 Pictures
drwx------  3 marta     4096 pro 15 21:28 .pki
-rw-r--r--  1 marta      675 pro 15 20:48 .profile
drwxr-xr-x  2 marta     4096 pro 15 20:59 Public
drwxrwxr-x  2 marta     4096 led  6 15:21 __pycache__
-rw-------  1 marta       52 led  8 14:33 .python_history
drwxr-xr-x  2 marta     4096 led  8 12:59 .rpmdb
drwx------  6 marta     4096 led 30 05:31 .Skype
-rw-rw-r--  1 marta 20118938 zář 19 10:03 skype-install.deb
-rw-rw-r--  1 marta 20112698 zář 19 10:03 skype-ubuntu-precise_4.3.0.37-1_i386.deb
drwx------  2 marta     4096 pro 15 21:36 .ssh
-rw-r--r--  1 marta        0 led  6 09:24 .sudo_as_admin_successful
drwxr-xr-x  2 marta     4096 pro 15 20:59 Templates
drwx------  3 marta     4096 led 31 10:01 .thumbnails
-rw-r--r--  1 marta        5 led  6 08:36 upstart-udev-bridge.8092.pid
drwxrwxr-x  2 marta     4096 led  6 16:37 usb
drwxr-xr-x  2 marta     4096 pro 15 20:59 Videos
-rw-rw-r--  1 marta      208 led  6 09:37 .wget-hsts
-rw-------  1 marta       57 led 31 17:06 .Xauthority
-rw-------  1 marta       82 led 31 17:06 .xsession-errors
-rw-------  1 marta     1257 led 31 15:11 .xsession-errors.old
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
-marta@marta-ubuntu:~$ ifconfig eth0
eth0      Link encap:Ethernet  HWaddr 00:21:70:ef:22:36  
          inet addr:192.168.20.8  Bcast:192.168.20.255  Mask:255.255.255.0
          inet6 addr: fe80::57a6:340:c8e1:b287/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:248652 errors:0 dropped:0 overruns:0 frame:0
          TX packets:170668 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:284117499 (284.1 MB)  TX bytes:65542555 (65.5 MB)
          Interrupt:22 Memory:f6ae0000-f6b00000 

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
# Line commands














