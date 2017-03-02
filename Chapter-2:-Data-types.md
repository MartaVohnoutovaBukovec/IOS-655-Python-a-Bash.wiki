# Chapter 2: Data types

## Development drawing for Linux
Try [yEd Graph Editor](http://www.yworks.com/products/yed/download) 
or 
[Lucidchart free version](https://www.lucidchart.com/)

## Identifiers and Keywords
### 1st rule
The names we give to our object references are called _identifiers_ or just plain _names_. The start char-
acter can be anything that Unicode considers to be a letter, including the ASCII
letters (“a”, “b”, ..., “z”, “A”, “B”, ..., “Z”), the underscore (“_”), as well as the let-
ters from most non-English languages. Identifiers are case-sensitive - _mCipher, MCIPHER, Mcipher_ are different identifiers. 

### 2nd rule
No identifier can have the same name as one of Python’s keywords.


|Python’s |keywords ||||||
| -----|------|------|-----|---- |------|------|
| and |continue| except |global |lambda |pass |while|
|as |def |False| if |None |raise| with|
|assert |del |finally |import |nonlocal |return |yield|
|break |elif |for |in |not |True |class| else |from| is |or| try | 

Avoid using _NotImplemented_ and _Ellipsis_ , and the name of any of Python’s built-in data types (such as _int_ , _float_ , _list_ , _str_ , _tuple_ )

Built-in function called _dir()_ returns a list of an object’s attributes. Those that begin with a capital letter are _Python’s built-in exceptions_; others are _function_ and _data type_ names. Names that begin with one or two leading underscores __ (and that don’t end with two underscores) are treated specially in some contexts.
```diff
->>> dir()
['__builtins__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'a', 'i', 'q']

->>> dir('__builtins__')
['__add__', '__class__', '__contains__', '__delattr__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__getnewargs__', '__gt__', '__hash__', '__init__', '__iter__', '__le__', '__len__', '__lt__', '__mod__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__rmod__', '__rmul__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', 'capitalize', 'casefold', 'center', 'count', 'encode', 'endswith', 'expandtabs', 'find', 'format', 'format_map', 'index', 'isalnum', 'isalpha', 'isdecimal', 'isdigit', 'isidentifier', 'islower', 'isnumeric', 'isprintable', 'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower', 'lstrip', 'maketrans', 'partition', 'replace', 'rfind', 'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip', 'split', 'splitlines', 'startswith', 'strip', 'swapcase', 'title', 'translate', 'upper', 'zfill']

->>> a="124567"
->>> a.__contains__("7")
True

->>> a.index("45")
2

->>> "A".islower()
False
```
_ is used in _for ... in_ loops, when content of variable has no meaning. But is has content.
```diff
->>> _ = "Madonna"
->>> _
'Madonna'

all Unicode
->>> import math as m
->>> π = m.pi
->>> π
3.141592653589793
```

### Integral Types
*int
*boolean

```diff
coding
->>> import locale
->>> locale.getpreferredencoding()
'UTF-8'
```
### Numeric Operators and Functions

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|x + y |Adds number x and number y|
|x - y |Subtracts y from x|
|x * y |Multiplies x by y|
|x / y |Divides x by y ; always produces a float (or a complex if x or y is complex )|
|x // y| Divides x by y ; truncates any fractional part so always produces an int result; see also the round() function|
|x % y| Produces the modulus (remainder) of dividing x by y|
|x ** y| Raises x to the power of y ; see also the pow() functions|
|-x| Negates x ; changes x ’s sign if nonzero, does nothing if zero|
|+x |Does nothing; is sometimes used to clarify code|
|abs(x)| Returns the absolute value of x|
|divmod(x, y) |Returns the quotient and remainder of dividing x by y as a tuple of two integers|
|pow(x, y)| Raises x to the power of y ; the same as the ** operator|
|pow(x, y, z)|faster alternative to (x ** y) % z|
|round(x, n)| Returns x rounded to n integral digits if n is a negative int or returns x rounded to n decimal places if n is a positive int, the returned value has the same type as x|

##Integer Conversion Functions

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|bin(i)| Returns the binary representation of int i as a string|
|hex(i)|Returns the hexadecimal representation of i as a string |
|int(x)| Converts object x to an integer; raises ValueError on failure—or TypeError if x ’s data type does not support integer conversion. If x is a floating-point number it is truncated.|
|int(s, base)| Converts str s to an integer; raises ValueError on failure. If the optional base argument is given it should be an integer between 2 and 36 inclusive. Returns the octal representation of i as a string|

##Integer Bitwise Operators

|Syntax |Description|
|-------------------|---------------------------------------------------------------------------------------|
|i \| j |Bitwise OR of int i and int j ; negative numbers are assumed to be represented using 2’s complement|
|i ^ j| Bitwise XOR (exclusive or) of i and j|
|i & j| Bitwise AND of i and j|
|i << j| Shifts i left by j bits; like i * (2 ** j) without overflow checking|
|i >> j| Shifts i right by j bits; like i // (2 ** j) without overflow checking|
|~i| Inverts i ’s bits|

### Boolean
_and or not_

``diff
->>> a=True
->>> type(a)
<class 'bool'>
->>> a is 1
False
->>> a == 1
True
->>> a is True
True
```
### Floating point
```diff
->>> for i in [0.00089, 8.9e-05, 8.9, -0.89,2,1+4j,True,"ab",[1,2,5]]:
-	print(i,type(i))

	
0.00089 <class 'float'>
8.9e-05 <class 'float'>
8.9 <class 'float'>
-0.89 <class 'float'>
2 <class 'int'>
(1+4j) <class 'complex'>
True <class 'bool'>
ab <class 'str'>
[1, 2, 5] <class 'list'>
```

## Try it practically
```diff
->>> import math as m
->>> from decimal import Decimal as d
->>> m.pi
3.141592653589793
->>> d(m.pi)
Decimal('3.141592653589793115997963468544185161590576171875')
->>> type(d(m.pi))
<class 'decimal.Decimal'>
->>> type(m.pi)
<class 'float'>
->>> round(d(m.pi),13)
Decimal('3.1415926535898')

```

## Excercise - Vigenere cipher
**Principle**
![Vigenere table](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/Vigenere_table.jpg)

[Example of brief development diagram](https://www.lucidchart.com/documents/edit/6f2f08e5-305e-4120-b335-d389f79ca6e5#)
![Vigenere cipher brief diagram](https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/IOS%20655%20Python%20a%20Bash/diveintopython3-master/examples/Vigenere%20brief%20development%20diagram%20-%20Page%201.png)

## Program Vigenere cipher
```diff
# Module mCipher
# Vigerere cipher function

def vigenere(s,k,en):
        
    s,k=s.replace(" ","").upper(),k.replace(" ","").upper()     # remove all spaces and chenge to all capitals - for string and key
    out_s = ""
    
    if len(s) > len(k):
        k = (k * len(s))[0:len(s)]                              # add key to the length of string 
    else:
        k = k[:len(s)]

    if en:       
        for i in range(len(s)):
            if ord(s[i]) in range(65,91):                       # outside alphabets let it be as it is
                number_ord = ord(s[i]) + ord(k[i]) - 65
                if number_ord > 90:                             # adjust alphabet boundary
                    number_ord -= 26
            else:
                number_ord = ord(s[i])
            
            out_s = out_s + chr(number_ord)
    else:
        for i in range(len(s)):
            if ord(s[i]) in range(65,91):                       # outside alphabets let it be as it is
                number_ord = ord(s[i]) - ord(k[i]) + 65
                if number_ord < 65:                             # adjust alphabet boundary
                    number_ord += 26
            else:
                number_ord = ord(s[i])
                
            out_s = out_s + chr(number_ord)
   
    return  out_s

#print(vigenere("kleinehaarschnittkoch","brinellrockwellvickers",1))
#print(vigenere("LCMVRPSROTCYLYTOBMYGY","brinellrockwellvickers",0))

#print(vigenere("zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz","brinellrockwellvickers",1))
#print(vigenere("AQHMDKKQNBJVDKKUHBJDQRAQHMDKKQNB","brinellrockwellvickers",0))

```


### Imports
We have a programm **mCipher** with one definition **vigenere** and it is saved in **python library**. 
We can import it as a module and have three ways.

```diff
->>> import mCipher
->>> mCipher.vigenere("I have a cat her name is Tit","Titan",1)
'BPTVRTKTTUXZGAZXQLTVM'

->>> from mCipher import vigenere
->>> vigenere("I have a cat her name is Tit","Titan",1)
''BPTVRTKTTUXZGAZXQLTVM''

->>> from mCipher import vigenere as v
->>> v("BPTVRTKTTUXZGAZXQLTVM","Titan",0)
'IHAVEACATHERNAMEISTIT'
```

## Excercise - convert any number base to any number base

```diff
any number base to 10-base
->>> int("cangaroo",36)
963555890856

10-base to 2 (b) (bin), 8 (o) (oct) , 16 (x) (hex) base
->>> format(12456897,"b")
'101111100001001111000001'

or

->>> oct(12456897)
'0o57411701'

## Example program
# any base to any base function example
# Function definition is here

def base_to_base(s_in,b_in,b_out):
   return str_base(int(str(s_in),b_in),"0123456789abcdefghijklmnopqrstuvwxyz"[:b_out])
   
def str_base(number, base):
   (d,m) = divmod(number, len(base))
   if d > 0:
      return str_base(d,base)+base[m] 
   
   return base[m]

- >>> from base_to_base import *
->>> base_to_base("martavohnoutova",36,19)
'15ie5de50cag2f229bi'
->>> base_to_base("2568",10,16)
'a08'
->>> 
``` 