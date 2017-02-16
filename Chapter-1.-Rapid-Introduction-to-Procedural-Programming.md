# Chapter 1. Rapid Introduction to Procedural Programming

Python is probably the easiest-to-learn and nicest-to-use programming lan-
guage in widespread use. Python code is clear to read and write, and it is con-
cise without being cryptic.

Python is a cross-platform language: In general, the same Python program can
be run on Windows and Unix-like systems such as Linux, BSD, and Mac OS X,
simply by copying the file or files that make up the program to the target
machine, with no “building” or compiling necessary. See more [https://docs.python.org/3/](https://docs.python.org/3/)

[The teaching book is here](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/book.programming_in_python_3.summerfield.pdf)

One of Python’s great strengths is that it comes with a very complete standard
library—this allows us to do such things as download a file from the Internet,
unpack a compressed archive file, or create a web server, all with just one or a
few lines of code. And in addition to the standard library, thousands of third-
party libraries are available, some providing more powerful and sophisticat-
ed facilities than the standard library—for example, the Twisted networking
library and the NumPy numeric library—while others provide functionality
that is too specialized to be included in the standard library—for example, the
SimPy simulation package. Most of the third-party libraries are available from
the Python Package Index, pypi.python.org/pypi .

Python can be used to program in procedural, object-oriented, and to a lesser
extent, in functional style, although at heart Python is an object-oriented
language.

The examples, exercise solutions, and the book’s
errata are available online at [www.qtrac.eu/py3book.html](www.qtrac.eu/py3book.html) .

We will use python 3.3 or later. 
```diff
-marta@marta-ubuntu:~$ python3 -V
Python 3.5.2
```
**This** Chapter 1 presents eight key pieces of Python that are sufficient for writing
complete programs. It also describes some of the Python programming
environments that are available and presents two tiny example programs, both
built using the eight key pieces of Python covered earlier in the chapter.

## Run Python programs
Because the directory with programs is too long `/home/marta/IOS\ 655\ Python\ a\ Bash/diveintopython3-master/examples` we will make symbolic link `/home/marta/examples`. Then we will put exaples to the `$PATH`. Because it is the Python we will make it in Python.
```diff
-marta@marta-ubuntu:~$ ln -s /home/marta/IOS\ 655\ Python\ a\ Bash/diveintopython3-master/examples/ /home/marta/examples/ 

->>> import sys
->>> sys.path.append("/home/marta/examples/")
or in bash
-export PATH=$PATH:/home/marta/examples
-export PYTHONPATH=$PYTHONPATH:/home/marta/examples
 run directly
-marta@marta-ubuntu:~$ ./examples/hello.py 
Hello World!

run from python3
-marta@marta-ubuntu:~$ python3 ./examples/hello.py
Hello World!

run from IDLE

```
[hello.py](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/hello.py)

**IDLE**
Based on Tkinter, platform independent. We will use it in this course.





