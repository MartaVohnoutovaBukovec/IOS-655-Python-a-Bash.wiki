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
-marta@marta-ubuntu:~$ sudo apt-get install python3
-marta@marta-ubuntu:~$ sudo apt-get install idle3
-marta@marta-ubuntu:~$ sudo apt-get install python3-pip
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

run from pythonscript or run from IDLE >>>

->>> import subprocess
->>> subprocess.call(['python3', 'hello.py'])
Hello World!
0
->>> subprocess.call(['python3', '/home/marta/examples/hello.py'])
Hello World!
0
->>> 

```
[hello.py](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/hello.py)

**IDLE**
Based on Tkinter, platform independent. We will use it in this course.

**Data types**

**Built-in Functions**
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

```diff
->>> dir(__builtins__)
['ArithmeticError', 'AssertionError', 'AttributeError', 'BaseException', 'BlockingIOError', 'BrokenPipeError', 'BufferError', 'BytesWarning', 'ChildProcessError', 'ConnectionAbortedError', 'ConnectionError', 'ConnectionRefusedError', 'ConnectionResetError', 'DeprecationWarning', 'EOFError', 'Ellipsis', 'EnvironmentError', 'Exception', 'False', 'FileExistsError', 'FileNotFoundError', 'FloatingPointError', 'FutureWarning', 'GeneratorExit', 'IOError', 'ImportError', 'ImportWarning', 'IndentationError', 'IndexError', 'InterruptedError', 'IsADirectoryError', 'KeyError', 'KeyboardInterrupt', 'LookupError', 'MemoryError', 'NameError', 'None', 'NotADirectoryError', 'NotImplemented', 'NotImplementedError', 'OSError', 'OverflowError', 'PendingDeprecationWarning', 'PermissionError', 'ProcessLookupError', 'RecursionError', 'ReferenceError', 'ResourceWarning', 'RuntimeError', 'RuntimeWarning', 'StopAsyncIteration', 'StopIteration', 'SyntaxError', 'SyntaxWarning', 'SystemError', 'SystemExit', 'TabError', 'TimeoutError', 'True', 'TypeError', 'UnboundLocalError', 'UnicodeDecodeError', 'UnicodeEncodeError', 'UnicodeError', 'UnicodeTranslateError', 'UnicodeWarning', 'UserWarning', 'ValueError', 'Warning', 'ZeroDivisionError', '_', '__build_class__', '__debug__', '__doc__', '__import__', '__loader__', '__name__', '__package__', '__spec__', 'abs', 'all', 'any', 'ascii', 'bin', 'bool', 'bytearray', 'bytes', 'callable', 'chr', 'classmethod', 'compile', 'complex', 'copyright', 'credits', 'delattr', 'dict', 'dir', 'divmod', 'enumerate', 'eval', 'exec', 'exit', 'filter', 'float', 'format', 'frozenset', 'getattr', 'globals', 'hasattr', 'hash', 'help', 'hex', 'id', 'input', 'int', 'isinstance', 'issubclass', 'iter', 'len', 'license', 'list', 'locals', 'map', 'max', 'memoryview', 'min', 'next', 'object', 'oct', 'open', 'ord', 'pow', 'print', 'property', 'quit', 'range', 'repr', 'reversed', 'round', 'set', 'setattr', 'slice', 'sorted', 'staticmethod', 'str', 'sum', 'super', 'tuple', 'type', 'vars', 'zip']
``` 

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
**Object references**

Once we have some data types, the next thing we need are variables in which
to store them. Python doesn’t have variables as such, but instead has object
references.

*x = "blue"
*y = "green"
*z = x
The syntax is simply `objectReference = value` .

The names used for object references (called **identifiers**) have a few restrictions.
In particular, they may not be the same as any of Python’s keywords, and must start with a letter or an underscore and be followed by zero or more nonwhite- space letter, underscore, or digit characters. There is no length limit, and the letters and digits are those defined by Unicode, that is, they include, but are not limited to, ASCII’s letters and digits (“a”, “b”, ..., “z”, “A”, “B”, ..., “Z”, “0”, “1”, ..., “9”). Python identifiers are case-sensitive, so for example, LIMIT , Limit , and limit are three different identifiers.

**Collection data types**

Python provides several collection data types that can hold items, including associative arrays and sets. But here we will introduce just two: **tuple and list** . Python tuples and lists can be used to hold any number of data items of any data types. Tuples are immutable, so once they are created we cannot change them. Lists are
mutable, so we can easily insert items and remove items whenever we want. Tuples are created using commas ( , ), as these examples show—and note that here, and from now on, we don’t use bold to distinguish what you type:

**Tuple**
```diff
->>> "Denmark", "Finland", "Norway", "Sweden"
('Denmark', 'Finland', 'Norway', 'Sweden')
->>> t="Denmark",
->>> type(t)
<class 'tuple'>

->>> q=445,"445",-15,"Marta"
->>> type(q)
<class 'tuple'>

->>> q[3]
'Marta'
->>> len(q)
4
>>> t+q
('Denmark', 445, '445', -15, 'Marta')
>>> t.append(45)
Traceback (most recent call last):
  File "<pyshell#10>", line 1, in <module>
    t.append(45)
AttributeError: 'tuple' object has no attribute 'append'

->>> len("one",)
3
->>> len(("one",))
1
```
**List**
```diff
->>> l=['zebra', 49, -879, 'aardvark', 200]
->>> type(l)
<class 'list'>
->>>l.append(45)
->>> l
['zebra', 49, -879, 'aardvark', 200, 45]
->>> dir(list)
->>> l.reverse()
->>> l
[45, 200, 'aardvark', -879, 49, 'zebra']

**Procedural append**
->>> list.append(l, "Tyrion Lanister")
->>> l
[45, 200, 'aardvark', -879, 49, 'zebra', 'Tyrion Lanister']

->>> l[1] = "forty nine"
->>> l
[45, 'forty nine', 'aardvark', -879, 49, 'zebra', 'Tyrion Lanister']

```
If we give an index position that is out of range, an exception will be raised—we
briefly introduce **exception-handling** in Piece #5, and fully cover exceptions in
Chapter 4.

# Types of Operators
[https://www.tutorialspoint.com/python/python_basic_operators.htm](https://www.tutorialspoint.com/python/python_basic_operators.htm)

* Arithmetic Operators
* Comparison (Relational) Operators
* Assignment Operators
* Logical Operators
* Bitwise Operators
* Membership Operators
* Identity Operators

## Logical operators - 



**Identity operators**
The is operator is a binary operator that returns True if its left-hand object reference is referring to the
same object as its right-hand object reference. So it is **fast**
```diff
->>> a=[12,.10,7]
->>> b=[12,.10,7]
->>> a == b #Comparison operator
True
->>> a is b
False
->>> a = b
->>> a is b
True
```
**Comparison operators**
Compares values.
```diff
->>> a,b=2,6
->>> a == b
False
->>> a < b
True
->>> a <= b, a != b, a >= b, a > b
(True, True, False, False)
->>> a <= b and a != b or a >= b or a > b
True

->>> 0<=a<=10
True

->>> a,b=5,"5"
->>> a == b
False
->>> a < b
Traceback (most recent call last):
  File "<pyshell#39>", line 1, in <module>
    a < b
TypeError: unorderable types: int() < str()
->>> a < int(b)
False
```

**Membership operators**

```diff
->>> l
[45, 'forty nine', 'aardvark', -879, 49, 'zebra', 'Tyrion Lanister']
->>> 45 in l
True

**string**
->>> m="Marta"
->>> "a" in m
True
->>> "f" in l[1]
True
```

**Logical operators**
*and
*or
*not

```diff
->>> "f" not in l[1]
False
```
## Control Flow Statements

`if `statement and its `while` and `for` loops. We will also look at the very basics of exception-handling.
**Terminology**
A Boolean expression is anything that can be evaluated to produce a Boolean value ( True or False ). In Python, such an expression evaluates to False if it is the predefined constant False , the special object None , an empty sequence or collection (e.g., an empty string, list, or tuple), or a numeric data item of value 0; anything else is considered to be True . When we create our own custom data types, we can decide for ourselves what they should return in a Boolean context.
In Python-speak a block of code, that is, a sequence of one or more statements, is called a suite. Because some of Python’s syntax requires that a **suite** be present, Python provides the keyword `pass` which is a statement that does nothing and that can be used where a suite is required (or where we want to indicate that we have considered a particular case) but where no processing is necessary.

See the difference

**break continue pass**
```diff
`print("break")`
`for i in range(0,10):`
    `if i == 6:`
        `break`
    `print(i)`

`print("continue")`
`for i in range(0,10):`
    `if i == 6:`
        `print("here")`
        `continue`
    `print(i)`

`print("pass")`
`for i in range(0,10):`
    `if i == 6:`
        `print("here")`
        `pass`
    `print(i)`
```
**If-elif-else**
```diff
`if lines < 1000:`
   `print("small")`
`elif lines < 10000:`
   `print("medium")`
`else:`
   `print("large")`
```
**While ...**
```diff
`while True:`
    `item = get_next_item()`
    `if not item:`
        `break`
    `process_item(item)`
```
**for**
````diff`
`->>> l=[45, 'forty nine', 'aardvark', -879, 49, 'zebra', 'Tyrion Lanister']`
`->>> for i in l:`
	`print(i)`

	
`45`
`forty nine`
`aardvark`
`-879`
`49`
`zebra`
`Tyrion Lanister`

`->>> for i in range(len(l)):`
	`print(i,". item is ",l[i])`

	
`0 . item is  45`
`1 . item is  forty nine`
`2 . item is  aardvark`
`3 . item is  -879`
`4 . item is  49`
`5 . item is  zebra`
`6 . item is  Tyrion Lanister`
```
## Exception handling
`try:`
   `try_suite`
`except exception1 as variable1:`
   `exception_suite1`
`...`
`except exceptionN as variableN:`
   `exception_suiteN`

```diff
->>> while True:
...     try:
...         x = int(input("Please enter a number: "))
...         break
...     except ValueError:
...         print("Oops!  That was no valid number.  Try again...")


or

`class B(Exception):`
    `pass`

`class C(B):`

    `pass`

`class D(C):`
    `pass`

`for cls in [B, C, D]:`
    `try:`
        `raise cls()`
    `except D:`
        `print("D")`
    `except C:`
        `print("C")`
    `except B:`
        `print("B")`
```
The logic works like this. If the statements in the try block’s suite all execute without raising an exception, the except blocks are skipped. If an exception is raised inside the try block, control is immediately passed to the suite corresponding to the first matching exception — this means that any statements in the suite that follow the one that caused the exception will not be executed.

[Built-in exceptions](https://docs.python.org/3/library/exceptions.html)
or
[List of built-in exceptions](https://www.tutorialspoint.com/python/standard_exceptions.htm)

## Arithmetic Operators
**`+ - * / % ** //`**
Try them in IDLE

```diff
->>> seeds = ["sesame", "sunflower"]
->>> seeds += ["pumpkin"]
->>> seeds
['sesame', 'sunflower', 'pumpkin']
->>> seeds += 5
Traceback (most recent call last):
  File "<pyshell#62>", line 1, in <module>
    seeds += 5
TypeError: 'int' object is not iterable
->>> seeds += "5"
->>> seeds += [5]

->>> seeds += "coconut"
->>> seeds
['sesame', 'sunflower', '5', 5, 'c', 'o', 'c', 'o', 'n', 'u', 't']
->>> seeds += ["coconut"]
->>> seeds
['sesame', 'sunflower', '5', 5, 'c', 'o', 'c', 'o', 'n', 'u', 't', 'coconut']

```
## Input/Output

**Ex22**
```diff
`while True:`
	`num = int(input("Enter a positive number to proceed or 0 to exit: "))`
	`if num < 0:`
		`print ("Please enter a positive number only.")`
		`continue`
	`elif num == 0:`
		`print ("Exiting program...")`
		`break`
	`num_cube = (num ** 3)`
	`print ("The cube of {0} is {1}.".format (num, num_cube))`
`print ("Operation completed.")`

**or**

`print("Type integers, each followed by Enter; or ^D or ^Z to finish")`
`total = 0`
`count = 0`
`while True:`
        `try:`
                `line = input()`
                `if line:`
                        `number = int(line)`
                        `total += number`
                        `count += 1`
        `except ValueError as err:`
                `print(err)`
                `continue`
        `except EOFError:`
                `break`
`if count:`
        `print("count =", count, "total =", total, "mean =", total / count)`
```

## Creating and Calling Functions

```diff
`def functionName(arguments):`
    `suite`

`def get_int(msg):`
   `while True:`
      `try:`
           `i = int(input(msg))`
           `return i`
      `except ValueError as err:`
           `print(err)`

`age = get_int("enter your age: ")`
```
The arguments are optional and multiple arguments must be comma-separated. Every Python function has a return value; this defaults to None unless we return from the function using the syntax return value , in which case value is returned. The return value can be just one value or a tuple of values. The return value can be ignored by the caller, in which case it is simply thrown away. Note that def is a statement that works in a similar way to the assignment operator. When def is executed a function object is created and an object reference with the specified name is created and set to refer to the function object. Since functions are objects, they can be stored in collection data types and passed as arguments to other functions, as we will see in later chapters.

# Examples

**bigdigits.py**
Task: From input or from random function print the big digits. Help is the shape of bigdigits.
```diff
`Zero = ["  ***  ",`
        `" *   * ",`
        `"*     *",`
        `"*     *",`
        `"*     *",`
        `" *   * ",`
        `"  ***  "]`
`One = [" * ", "** ", " * ", " * ", " * ", " * ", "***"]`
`Two = [" *** ", "*   *", "*  * ", "  *  ", " *   ", "*    ", "*****"]`
`Three = [" *** ", "*   *", "    *", "  ** ", "    *", "*   *", " *** "]`
`Four = ["   *  ", "  **  ", " * *  ", "*  *  ", "******", "   *  ",`
        `"   *  "]`
`Five = ["*****", "*    ", "*    ", " *** ", "    *", "*   *", " *** "]`
`Six = [" *** ", "*    ", "*    ", "**** ", "*   *", "*   *", " *** "]`
`Seven = ["*****", "    *", "   * ", "  *  ", " *   ", "*    ", "*    "]`
`Eight = [" *** ", "*   *", "*   *", " *** ", "*   *", "*   *", " *** "]`
`Nine = [" ****", "*   *", "*   *", " ****", "    *", "    *", "    *"]`

`Digits = [Zero, One, Two, Three, Four, Five, Six, Seven, Eight, Nine]`
```
**generate_grid.py**
Example

```diff
`import random`


`def get_int(msg, minimum, default):`
    `while True:`
        `try:`
            `line = input(msg)`
            `if not line and default is not None:`
                `return default`
            `i = int(line)`
            `if i < minimum:`
                `print("must be >=", minimum)`
            `else:`
                `return i`
        `except ValueError as err:`
            `print(err)`


`rows = get_int("rows: ", 1, None)`
`columns = get_int("columns: ", 1, None)`
`minimum = get_int("minimum (or Enter for 0): ", -1000000, 0)`

`default = 1000`
`if default < minimum:`
    `default = 2 * minimum`
`maximum = get_int("maximum (or Enter for " + str(default) + "): ",`
                  `minimum, default)`

`row = 0`
`while row < rows:`
    `line = ""`
    `column = 0`
    `while column < columns:`
        `i = random.randint(minimum, maximum)`
        `s = str(i)`
        `while len(s) < 10:`
            `s = " " + s`
        `line += s`
        `column += 1`
    `print(line)`
    `row += 1`

```
Based on this generate grid - all random - also no. of rows and no. of collumns

**Homework**
Try this
**[The string](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/string-input.txt)** 
*"0100100100100000011000010110110100100000011010000110111101101110011011110111001001100101011001000010000001110100011011110010000001110111011001010110110001100011011011110110110101100101001000000111100101101111011101010010000001100001011011000110110000100000011010010110111000100000011101000110100001100101001000000101000001111001011101000110100001101111011011100010000001100011011011110111010101110010011100110110010100111010"

or
*"010101100110000101101100011000010111001000100000010011010110111101110010011001110110100001110101011011000110100101110011001000000101011001100001011011000110000101110010001000000100010001101111011010000110000101100101011100100110100101110011"

Every letter has 8 digits and represents one letter in binary. Read it and send me it to my email
`marta.vohnoutova@gmail.com` or `mvohnoutova@jcu.cz`

