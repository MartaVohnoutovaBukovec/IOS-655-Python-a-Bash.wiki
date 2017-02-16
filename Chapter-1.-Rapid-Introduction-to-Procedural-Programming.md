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

The tutorial is [https://docs.python.org/3/tutorial/index.html](https://docs.python.org/3/tutorial/index.html)

We will use python 3.3 or later. 
```diff
-marta@marta-ubuntu:~$ python3 -V
Python 3.5.2

If it is not installed
-marta@marta-ubuntu:~$ sudo apt-get python3
-marta@marta-ubuntu:~$ sudo apt-get idle3
-marta@marta-ubuntu:~$ sudo apt-get python3-pip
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

**Data types**

2. Built-in Functions
The Python interpreter has a number of functions and types built into it that are always available. They are listed here in alphabetical order.

[Built-in Functions](https://docs.python.org/3/library/functions.html)		
abs()	dict()	help()	min()	setattr()
all()	dir()	hex()	next()	slice()
any()	divmod()	id()	object()	sorted()
ascii()	enumerate()	input()	oct()	staticmethod()
bin()	eval()	int()	open()	str()
bool()	exec()	isinstance()	ord()	sum()
bytearray()	filter()	issubclass()	pow()	super()
bytes()	float()	iter()	print()	tuple()
callable()	format()	len()	property()	type()
chr()	frozenset()	list()	range()	vars()
classmethod()	getattr()	locals()	repr()	zip()
compile()	globals()	map()	reversed()	__import__()
complex()	hasattr()	max()	round()	 
delattr()	hash()	memoryview()	set()	 

One fundamental thing that any programming language must be able to do is represent items of data. Python provides several built-in data types, but we will concern ourselves with only two of them for now. Python represents integers (positive and negative whole numbers) using the int type, and it represents strings (sequences of Unicode characters) using the str type. Here are some examples of integer and string literals:

*-973
*210624583337114373395836055367340864637790190801098222508621955072
*0
*"Infinitely Demanding"
*'Simon Critchley'
*'positively αβγ ÷© '
*''

Incidentally, the second number shown is 2 217 —the size of Python’s integers is limited only by machine memory, not by a fixed number of bytes. Strings can be delimited by double or single quotes, as long as the same kind are used at both ends, and since Python uses Unicode, strings are not limited to ASCII characters, as the penultimate string shows. An empty string is simply one with nothing between the delimiters. Python uses square brackets ( [] ) to access an item from a sequence such as a string. 

```diff
->>> "Marta"[2]
'r'
->>> list(reversed("Marta"))
['a', 't', 'r', 'a', 'M']

->>> m="I have a cat her name is Tit and on the mat she loves to sit"
->>> m[1:len(m):2]
' aeacthrnm sTtado h a h oe ost'
->>> m[1:len(m):3]
' vaah miT dnhm eosoi'

->>> for i in m:
-	print(i," has ord number: ", ord(i))

->>> type(m)
<class 'str'>
->>> dir(m)

->>> len(m)
60
->>> min(m)
' '
->>> max(m)
'v'
->>> m.count("t")
6
->>> m.startswith("I")
True
->>> x=dir(m)
->>> type(m)
<class 'str'>
->>> m
'I have a cat her name is Tit and on the mat she loves to sit'
->>> type(x)
<class 'list'>
->>> "is" in x
False
->>> 'istitle' in x
True

Try to write alphabets
>>> ord("a")
97
->>> for i in range(97,97+26):
-	print(chr(i),end=" ")

	
a b c d e f g h i j k l m n o p q r s t u v w x y z 

->>> int("femalewolf",36)
1564641962993283
```



