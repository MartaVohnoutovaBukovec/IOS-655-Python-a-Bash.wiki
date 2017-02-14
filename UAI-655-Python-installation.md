# UAI 655 Python installation

## Prerequisities

### Install pip

```diff
-sudo apt-get install python3-pip 
-upgrade pip
-pip install --upgrade pip
```
Fine file manager

### Krusader
```diff
-marta@marta-ubuntu:~$ sudo apt-get install krusader
[sudo] password for marta: 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
```
### Shell Bash

`whoami`
`uname -a`
`ls`
`pwd`
`ps`
`sudo -i`
`echo $SHELL`
`echo $BASH_VERSION`
`lscpu 32 or 64bit`

## Python v.3.3 or higher
```diff
-marta@marta-ubuntu:~$ python3 -V
Python 3.5.2
-marta@marta-ubuntu:~$ python -V
Python 2.7.12
```
### Installation Python on Ubuntu
**All of it you should already have**

[https://www.python.org/downloads](https://www.python.org/downloads)
or
`sudo apt-get install python3 `

`and graphical interface Idle`

`sudo apt-get install idle3`

### Development tools
or any text editor, it is interpretter
* vim
* nano
* PyCharm
* Idle - we will use it

**Run Idle**
![Idle run](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/idle.png)

**Run Python shell**
```diff
-Python 3.5.2 (default, Nov 17 2016, 17:05:23) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
->>> exit()
marta@marta-ubuntu:~$ 
```
exit() or CTRL-D

### Declare variables
**Try it**
```diff
->>> num=2
->>> area=58.7
->>> city="Berlin"
->>> z=10 + 5j

**declare variable without initializing value**
->>> counter, index = None, None

**global variable**
->>> global var_global
->>> var_global = 10

**print**
->>> c=6
->>> print(c==2*3)
True
->>> print(c is 2*3)
True
>>> 
->>>`print(num)`
->>>`print(area)`
->>>`print(city)`
->>>`print(country)`
->>>`print(z)`
->>>`print(z.real)`
->>>`print(z.imag)`
->>>`print(var_global)`

**It is interpreter, it could be without print**

**Try types o variables**
-`>>> type(c)`
`<class 'int'>`
-`>>> type(z)`
`<class 'complex'>`
```




`>>> c=6`
`>>> print(c==2+3)`
False


