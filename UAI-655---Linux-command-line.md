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

-marta@marta-ubuntu:~$ pwd
/home/marta

-marta@marta-ubuntu:~$ ps 
  PID TTY          TIME CMD
 8482 pts/1    00:00:00 bash
 9408 pts/1    00:00:00 ps

-marta@marta-ubuntu:~$ ps -lga
F   UID   PID  PPID PRI  NI    VSZ   RSS WCHAN  STAT TTY        TIME COMMAND
4     0  1065  1052  20   0 537924 82920 -      Ssl+ tty7       8:47 /usr/lib/xo
4     0  1094     1  20   0  16052  1888 -      Ss+  tty1       0:00 /sbin/agett
0  1000  8482  8474  20   0  22848  5424 wait   Ss   pts/1      0:00 bash
4  1000  9409  8482  20   0  37476  3340 -      R+   pts/1      0:00 ps -lga

-man ps
EXAMPLES
       To see every process on the system using standard syntax:
          ps -e
          ps -ef
          ps -eF
          ps -ely

       To see every process on the system using BSD syntax:
          ps ax
          ps axu

       To print a process tree:
          ps -ejH
          ps axjf

       To get info about threads:
          ps -eLf
          ps axms

       To get security info:
          ps -eo euser,ruser,suser,fuser,f,comm,label
          ps axZ
          ps -eM

       To see every process running as root (real & effective ID) in user
       format:
          ps -U root -u root u
-marta@marta-ubuntu:~$ echo $SHELL
/bin/bash

-marta@marta-ubuntu:~$ echo $BASH_VERSION
4.3.46(1)-release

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
**Table of Contents**

## man pages 

* **man $command** 
```diff 

```
* **man $configfile** 
```diff 

```
* **man $daemon** 
```diff 

```
* **man -k (apropos)** 
```diff 

```
* **whatis**
```diff 

```
* **whereis**
```diff 

```
* **man sections** 
```diff 

```
* **man $section $file** 
```diff 

```
* **man man** 
```diff 
-marta@marta-ubuntu:~$ man man
MAN(1)                        Manual pager utils                        MAN(1)

NAME
       man - an interface to the on-line reference manuals

SYNOPSIS
       man  [-C  file]  [-d]  [-D]  [--warnings[=warnings]]  [-R encoding] [-L
       locale] [-m system[,...]] [-M path] [-S list]  [-e  extension]  [-i|-I]
       [--regex|--wildcard]   [--names-only]  [-a]  [-u]  [--no-subpages]  [-P
       pager] [-r prompt] [-7] [-E encoding] [--no-hyphenation] [--no-justifi‐
       cation]  [-p  string]  [-t]  [-T[device]]  [-H[browser]] [-X[dpi]] [-Z]
       [[section] page ...] ...
       man -k [apropos options] regexp ...
       man -K [-w|-W] [-S list] [-i|-I] [--regex] [section] term ...
       man -f [whatis options] page ...
       man -l [-C file] [-d] [-D] [--warnings[=warnings]]  [-R  encoding]  [-L
       locale]  [-P  pager]  [-r  prompt]  [-7] [-E encoding] [-p string] [-t]
       [-T[device]] [-H[browser]] [-X[dpi]] [-Z] file ...
       man -w|-W [-C file] [-d] [-D] page ...
       man -c [-C file] [-d] [-D] page ...
       man [-?V]

DESCRIPTION
       man is the system's manual pager.  Each page argument given to  man  is
       normally  the  name of a program, utility or function.  The manual page
       associated with each of these arguments is then found and displayed.  A
       section,  if  provided

```

* **mandb**

## working with directories 
* **pwd** 
```diff 

```
* **cd**
```diff 

```
* **absolute and relative paths** 
```diff 

```
* **path completion**
```diff 

```
* **ls**
```diff 

```
* **mkdir **
```diff 

```
* **rmdir**
```diff 

```
* **practice: working with directories**
```diff 

```
* **solution: working with directories**
```diff 

```

## working with files 
* **all files are case sensitive**
```diff 

```
* **everything is a file** 
```diff 

```
* **file**
```diff 

```
* **touch** 
```diff 

```
* **rm**
```diff 

```
* **cp**
```diff 

```
* **mv**
```diff 

```
* **rename**
```diff 

```
* **practice: working with files**
```diff 

```
* **solution: working with files**
```diff 

```

## working with file contents 
* **head**
```diff 

```
* **tail**
```diff 

```
* **cat**
```diff 

```
* **tac **
```diff 

```
* **more and less**
```diff 

```
* **strings**
```diff 

```
* **practice: file contents** 
```diff 

```
* **solution: file contents** 
```diff 

```

## the Linux file tree 
* **filesystem hierarchy standard**
```diff 

```
* **man hier**
```diff 

```
* **the root directory /**
```diff 

```
* **binary directories**
```diff 

```
* **configuration directories**
```diff 

```
* **data directories**
```diff 

```
* **in memory directories**
```diff 

```
* **/usr Unix System Resources**
```diff 

```
* **/var variable data** 
```diff 

```
* **practice: file system tree**
```diff 

```
* **solution: file system tree** 
```diff 

```












