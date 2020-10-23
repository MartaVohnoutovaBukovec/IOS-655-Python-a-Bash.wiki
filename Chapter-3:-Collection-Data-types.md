## Sequence Types
A sequence type is one that supports the membership operator ( in ), the size
function ( len() ), slices ( [] ), and is iterable. 
Python provides five built-in sequence types: 

1. bytearray 
1. bytes 
1. list 
1. str
1. tuple

## Python bytearray()
The bytearray() method returns a bytearray object which is an array of the given bytes.
Method returns an array of bytes of the given size and initialization values

_bytearray([source[, encoding[, errors]]])_

**bytearray() Parameters**
bytearray() takes three optional parameters:

**source (Optional) **- source to initialize the array of bytes.
**encoding (Optional)** - if the source is a string, the encoding of the string.
**errors (Optional) **- if the source is a string, the action to take when the encoding

```diff
string = "Python is interesting."

# string with encoding 'utf-8'
arr = bytearray(string, 'utf-8')
print(arr)

# integer 
size = 5

arr = bytearray(size)
print(arr)

# bytes from iterable list 
rList = [1, 2, 3, 4, 5]

arr = bytearray(rList)
print(arr)
```

## Tuples
Tuples are immutable, so we cannot replace or delete any of their items. 
Two methods
1. count()
1. index()

```diff
->>> import math
->>> t="AB",
->>> type(t)
<class 'tuple'>
->>> t=28.6,math.pi,"Marta"
->>> type(t)
<class 'tuple'>
->>> t1=()
->>> type(t1)
<class 'tuple'>
->>> t
(28.6, 3.141592653589793, 'Marta')
->>> for i in t:
	print(i)

	
28.6
3.141592653589793
Marta

->>> t[0]
28.6
->>> len(t)
3

->>> t.count("Marta")
1
->>> t.index("Marta")
2

->>> t += ("Stefan",)
->>> t
(28.6, 3.141592653589793, 'Marta', 'Stefan')

->>> t*3
(28.6, 3.141592653589793, 'Marta', 28.6, 3.141592653589793, 'Marta', 28.6, 3.141592653589793, 'Marta')

->>> a, b = (1, 2)
->>> a
1
->>> a,b, = 1,2
->>> a
1
->>> a = (1,2)
->>> a
(1, 2)
->>> a = 1,2
->>> del a,b

->>> for x, y, z in ((1, 1, "A"), (2, 4,"B"), (3, 9,"C")):
-	print(x,y,z)

	
1 1 A
2 4 B
3 9 C

->>> things = (1, -7.5, ("pea", (5, "Xyz"), "queue"))
->>> things[2][1][1][2]
'z'

```
## Named Tuples
```diff
->>> import collections
->>> GoT = collections.namedtuple("noble_houses","house_name noble_name noble_surname,no_of_children")
->>> houses= []
->>> houses.append(GoT("Lanisters", "Tywin" , "Lanister", 3))
->>> houses.append(GoT("Starks", "Eddard" , "Stark", 5))
->>> houses
[noble_houses(house_name='Lanisters', noble_name='Tywin', noble_surname='Lanister', no_of_children=3), noble_houses(house_name='Starks', noble_name='Eddard', noble_surname='Stark', no_of_children=5)]

->>> for GoT in houses:
-	print("County {0} has ruler {1} {2} and has {3} children".format(GoT.house_name,GoT.noble_name,GoT.noble_surname, GoT.no_of_children))

	
County Lanisters has ruler Tywin Lanister and has 3 children
County Starks has ruler Eddard Stark and has 5 children

->>> "County {0.house_name} has ruler {0.noble_name} {0.noble_surname} and has {0.no_of_children} children".format(GoT)
'County Starks has ruler Eddard Stark and has 5 children'

->>> "County {house_name} has ruler {noble_name} {noble_surname} and has {no_of_children} children".format(**GoT._asdict())
'County Starks has ruler Eddard Stark and has 5 children'
->>> 
```
## Lists
```diff
->>> l=[]
->>> type(l)
<class 'list'>
->>> a="I have a cat her name is Tit and on the mat she loves to sit"
->>> list(a)
['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e',
' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't']

->>> l.append(list(a))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e',
' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't']]
->>> l.append(list(a))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ',
'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T',
'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ',
'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ',
't', 'o', ' ', 's', 'i', 't'], ['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a',
' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ',
'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ',
't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o',
'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i', 't']]

->>> len(l)
2
->>> l[0].append("Tyrion Lanister")
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h',
'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ',
'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ',
's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i',
't', 'Tyrion Lanister'], ['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c',
'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ',
'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't', 'h', 'e', ' ',
'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ', 't',
'o', ' ', 's', 'i', 't']]

->>> len(l)
2
->>> len(l[0])
61
->>> len(l[1])
60
->>> l[0][60]
'Tyrion Lanister'

->>> l.append("County {0.house_name} has ruler {0.noble_name} {0.noble_surname} and has {0.no_of_children} children".format(GoT))
->>> l
[['I', ' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r',
' ', 'n', 'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ',
'o', 'n', ' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o',
'v', 'e', 's', ' ', 't', 'o', ' ', 's', 'i', 't', 'Tyrion Lanister'], ['I', ' ', 'h',
'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n', 'a', 'm',
'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n', ' ', 't',
'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e', 's', ' ',
't', 'o', ' ', 's', 'i', 't'], 'County Starks has ruler Eddard Stark and has 5 children']
->>> 
->>> a,*b=l[0]
->>> a
'I'
->>> b
[' ', 'h', 'a', 'v', 'e', ' ', 'a', ' ', 'c', 'a', 't', ' ', 'h', 'e', 'r', ' ', 'n',
'a', 'm', 'e', ' ', 'i', 's', ' ', 'T', 'i', 't', ' ', 'a', 'n', 'd', ' ', 'o', 'n',
' ', 't', 'h', 'e', ' ', 'm', 'a', 't', ' ', 's', 'h', 'e', ' ', 'l', 'o', 'v', 'e',
's', ' ', 't', 'o', ' ', 's', 'i', 't', 'Tyrion Lanister']

->>> a, *b, c = "Charles Philip Arthur George Windsor".split(" ")
->>> a
'Charles'
->>> b
['Philip', 'Arthur', 'George']
->>> c
'Windsor'

->>> l=[]
->>> l.append(a),l.append(b),l.append(c)
(None, None, None)
->>> l
['Charles', ['Philip', 'Arthur', 'George'], 'Windsor']
->>> len(l)
3
```
## List methods

|Syntax |Description|
|----------------------|-------------------------------------------------------------------|
|L.append(x) |Appends item x to the end of list L|
|L.count(x) |Returns the number of times item x occurs in list L|
|L.extend(m) |L += m Appends all of iterable m ’s items to the end of list L ; the operator += does the same thing|
|L.index(x,start,end) |Returns the index position of the leftmost occurrence of item x in list L (or in the start:end slice of L ); otherwise, raises a ValueError exception|
|L.insert(i, x) |Inserts item x into list L at index position int i|
|L.pop() |Returns and removes the rightmost item of list L|
|L.pop(i) |Returns and removes the item at index position int i in L|
|L.remove(x) |Removes the leftmost occurrence of item x from list L , or raises a ValueError exception if x is not found|
|L.reverse() |Reverses list L in-place|
|L.sort(...) |Sorts list L in-place; this method accepts the same key and reverse optional arguments as the built-in sorted()|

```diff
->>> a.insert(1,"I have a cat")
->>> a
['logo-jcu (1).png', 'I have a cat', 'pycharm-professional-2016.3.2 (1).tar.gz' ...etc]
->>> a.pop()
'skypeforlinux-64-alpha.deb'
->>> a.pop(1)
'I have a cat'

->>> b=[chr(i) for i in range(ord("A"),ord("Z"))]
->>> b
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y']
->>> b=[chr(i) for i in range(ord("A"),ord("Z")+1)]
->>> b
['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
->>> b.reverse()
->>> b
['Z', 'Y', 'X', 'W', 'V', 'U', 'T', 'S', 'R', 'Q', 'P', 'O', 'N', 'M', 'L', 'K',
'J', 'I', 'H', 'G', 'F', 'E', 'D', 'C', 'B', 'A']
```
### List deletion
Be aware. For mutable collections such as lists, del can be applied to individual items or slices—in both cases using the slice operator, [] . Deletion always removes only the object reference.

```diff

->>> l=["tiger","lion","cheeta","kuguar"]
->>> l[2]="house cat"
->>> l
['tiger', 'lion', 'house cat', 'kuguar']
->>> l[2:2]="wild cat"
->>> l
['tiger', 'lion', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't', 'house cat', 'kuguar']
->>> l[2:2]=["wild cat"]
->>> l
['tiger', 'lion', 'wild cat', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't', 'house cat',
'kuguar']
->>> l.insert(2,"cheeta")
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'w', 'i', 'l', 'd', ' ', 'c', 'a', 't',
'house cat', 'kuguar']

Wrong approach
->>> l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
Traceback (most recent call last):
  File "<pyshell#74>", line 1, in <module>
    l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
  File "<pyshell#74>", line 1, in <listcomp>
    l=[(l.remove(l[i])) for i in range(len(l)) if len(l[i])==1]
IndexError: list index out of range
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'l', ' ', 'a', 'house cat', 'kuguar']

Look at this

->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e']
->>> l += "cheeta"
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e', 'c', 'h', 'e', 'e', 't', 'a']
->>> for i in l:
-	try:
-		if len(i) == 1:
-			l.remove(i)
-	except IndexError:
-		pass

	
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']

->>> del l[6:9]
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar']
->>> 

Again

->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> for i in l:
	if len(i) == 1:
		l.remove(i)

odds remains
		
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'e']

another approach

->>> l=['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> toremove = []
->>> for i in l:
-	if len(i) == 1:
-		toremove.append(i)

		
->>> for i in toremove:
-	l.remove(i)

	
->>> del toremove
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar']
->>> 

->>>test = list(range(15))

->>>for entry in test:
->>>  test.remove(entry)

->>>print(test)

Guess the output.

```
### List Comprehensions
Look at mighty Python
```diff
->>> codes = [g + s + c for g in "MF" for s in "SMLX" for c in "BGW" if not (g == "F" and s == "X")]
->>> codes
['MSB', 'MSG', 'MSW', 'MMB', 'MMG', 'MMW', 'MLB', 'MLG', 'MLW', 'MXB', 'MXG', 'MXW',
'FSB', 'FSG', 'FSW', 'FMB', 'FMG', 'FMW', 'FLB', 'FLG', 'FLW']
->>> 
```
### Excercise 
We have prepared a set of Editor's Choice Solutions. You will see them first after you solve the mission. In order to see all other solutions you should change the filter.

You are given a non-empty list of integers (X). For this task, you should return a list consisting of only the non-unique elements in this list. To do so you will need to remove all unique elements (elements which are contained in a given list only once). When solving this task, do not change the order of the list. Example: [1, 2, 3, 1, 3] 1 and 3 non-unique elements and result will be [1, 3, 1, 3].

non-unique-elements

Input: A list of integers.

Output: An iterable of integers.

Example:

non_unique([1, 2, 3, 1, 3]) == [1, 3, 1, 3]

non_unique([1, 2, 3, 4, 5]) == []

non_unique([5, 5, 5, 5, 5]) == [5, 5, 5, 5, 5]

non_unique([10, 9, 10, 10, 9, 8]) == [10, 9, 10, 10, 9]


How it is used: This mission will help you to understand how to manipulate arrays, something that is the basis for solving more complex tasks. The concept can be easily generalized for real world tasks. For example: if you need to clarify statistics by removing low frequency elements (noise).

You can find out more about Python arrays in one of our articles featuring lists, tuples, array.array and numpy.array.

Precondition:
0 < len(data) < 1000

## Set Types

A set type is a collection data type that supports the membership operator /( in )/, the size function /( len() )/, and is iterable. In addition, set types at least provide a /set.isdisjoint()/ method, and support for comparisons, as well as support for the bitwise operators (which in the context of sets are used for union, intersection, etc.). Python provides two built-in set types: the mutable /*set*/ type
and the immutable /*frozenset*/ .

```diff
->>> s=set(l)
->>> s
{'house cat', 't', 'e', 'tiger', 'wild cat', 'cheeta', 'kuguar', 'c', 'lion'}
->>> type(s)
<class 'set'>
->>> type(l)
<class 'list'>
->>> l
['tiger', 'lion', 'cheeta', 'wild cat', 'house cat', 'kuguar', 'c', 'e', 't']
->>> del s[1]
Traceback (most recent call last):
  File "<pyshell#161>", line 1, in <module>
    del s[1]
TypeError: 'set' object doesn't support item deletion
->>> s.remove("t")
->>> s.remove(s[2])
Traceback (most recent call last):
  File "<pyshell#163>", line 1, in <module>
    s.remove(s[2])
TypeError: 'set' object does not support indexing
->>> l.remove(l[2])
->>> 

```
## Sets

```diff

->>> S
{0, -29, 7, ('x', 11), 913, 'sun', frozenset({8, 4, 7}), 'lion', 'veil'}
->>> s
{'house cat', 'e', 'tiger', 'wild cat', 'cheeta', 'kuguar', 'c', 'lion'}
->>> S|s  # union
{0, 'house cat', -29, 7, ('x', 11), 'e', 'tiger', 913, 'sun', 'wild cat', frozenset({8, 4, 7}),
'cheeta', 'kuguar', 'lion', 'c', 'veil'}
->>> S&s # intersection
{'lion'}
->>> S-s # difference
{0, -29, 7, ('x', 11), 913, 'sun', frozenset({8, 4, 7}), 'veil'}
->>> S^s # symmetric difference
{0, 'house cat', -29, 7, ('x', 11), 'e', 'tiger', 913, 'sun', 'wild cat', frozenset({8, 4, 7}),
'cheeta', 'kuguar', 'c', 'veil'}
>>> 

```
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/sets-operationws.png][Set operations]]
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/sets-operationws.png]]

```diff
->>> if len(sys.argv) == 1 or sys.argv[1] in {"-h", "--help"}:
-	do something


```
### Set Methods and Operators

|Syntax | Description |
|-----------------|------------------------------------------------------------------|
|s.add(x) |Adds item x to set s if it is not already in s|
|s.clear() |Removes all the items from set s|
|s.copy() |Returns a shallow copy of set s|
|s.difference(t) or s - t |Returns a new set that has every item that is in set s| 
|s.difference_update(t) or s-=t |Removes every item that is in set t from set s|
|s.discard(x)|Removes item x from set s if it is in s ; see also *set.remove()*|
|s.intersection(t) or s & t|Returns a new set that has each item that is in both set s and set t|
|s.intersection_update(t) or s &= t|Makes set s contain the intersection of itself and set t|
|s.isdisjoint(t)|Returns True if set s s and t have no items in common|
|s.issubset(t) or s <= t|Returns True if set s is equal to or a subset of set t ; use s < t to test whether s is a proper subset of t|
|s.issuperset(t) or s >= t|Returns True if set s is equal to or a superset of set t ; use s > t to test whether s is a proper superset of t|
|s.pop() |Returns and removes a random item from set s ,or raises a KeyError exception if s is empty|
|s.remove(x) |Removes item x from set s , or raises a KeyError exception if x is not in s ; see also *set.discard()*|
|s.symmetric_difference(t) or s ^ t |Returns a new set that has every item that is in set s and every item that is in set t , but excluding items that are in both sets|
|s.symmetric_difference_update(t) or s ^= t|Makes set s contain the symmetric difference of itself and set t|
|s.union(t) or s \| t |Returns a new set that has all the items in set s and all the items in set t that are not in set s|
|s.update(t) or s \|= t| Adds every item in set t that is not in set s , to set s|

Valid also for list...

### Set Comprehensions
```diff
->>> plants = {"sunflowers","roses","maze"}
->>> type(plants)
<class 'set'>
->>> live={"sunflowers","roses","cat","dog","eagle"}
->>> animals = live - plants
->>> animals
{'cat', 'dog', 'eagle'}

->>> import os, sys
->>> files = os.listdir("/home/marta/")
->>> type(files)
<class 'list'>
->>> html = {x for x in files if x.lower().endswith((".htm", ".html"))}
->>> html
{'Editing Chapter 2_ Data types · MartaVohnoutovaBukovec_IOS-655-Python-a-Bash Wiki.html'}
>>> type(html)
<class 'set'>
```

### Frozen Sets
A frozen set is a set that, once created, cannot be changed.
frozen sets support 

|Operation |
|-------------------------------------------------------------|
|frozenset.copy() |
|frozenset.difference() ( - )|
|frozenset.intersection() ( & )|
|frozenset.isdisjoint()|
|frozenset.issubset() ( <= ; also < for proper subsets)|
|frozenset.issuperset() ( >= ; also > for proper supersets)|
|frozenset.union() ( | )|
|frozenset.symmetric_difference() ( ^ )|

If a binary operator is used with a set and a frozen set, the data type of the result is the same as the left-hand operand’s data type. So if f is a frozen set and s is a set, f & s will produce a frozen set and s & f will produce a set.

## Mapping Types
A mapping type is one that supports the membership operator ( in ) and the size function ( len() ), and is iterable. Mappings are collections of key–value items and provide methods for accessing items and their keys and values.
When iterated, unordered mapping types provide their items in an arbitrary order. Python 3.0 provides two unordered mapping types, the built-in dict type and the standard library’s collections.defaultdict type.

Only hashable objects may be used as dictionary keys, so immutable data types such as float , frozenset , int , str , and tuple can be used as dictionary keys, but mutable types such as dict , list , and set cannot. On the other hand, each key’s associated value can be an object reference referring to an object of any type, including numbers, strings, lists, sets, dictionaries, functions, and so on.

## Dictionaries
A dict is an unordered collection of zero or more key–value pairs whose keys are object references that refer to hashable objects, and whose values are object references referring to objects of any type. Dictionaries are mutable, so we can easily add or remove items, but since they are unordered they have no notion of index position and so cannot be sliced or strided.
[[https://github.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/blob/master/dictionary.png]]
```diff
->>> d1=dict({"id": 1948, "name": "Washer", "size": 3})
->>> d2=dict(id=1948, name="Washer", size=3)
->>> d3=dict([("id", 1948), ("name", "Washer"), ("size", 3)])
->>> d4=dict(zip(("id", "name", "size"), (1948, "Washer", 3)))
->>> d5={"id": 1948, "name": "Washer", "size": 3}
->>> d6=dict([(1, 1948), (2, 1969), (3, 2017)])
->>> d7=dict([(1, 1948), (2, [1988,"Washer",0xff]), (3, 3)])
->>> d8=dict([(1, 1948), (2, [1988,"Washer",0xff]), (3, 3)],d5)

->>> for i in d3.items():
-	print(i[0],i[1])

	
name Washer
size 3
id 1948

->>> d = {'x': 1, 'y': 2, 'z': 3}
->>> for key in d:
-	print( key, 'corresponds to', d[key])

	
x corresponds to 1
z corresponds to 3
y corresponds to 2
```
## Built-in Dictionary Functions and Methods

|Syntax| Description|
|---------------------|--------------------------------------------------------------------------|
|d.clear()| Removes all items from dict d |
|d.copy() |Returns a shallow copy of dict d 
|d.fromkeys(s, v) |Returns a dict whose keys are the items in sequence s and whose values are None or v if v is given|
|d.get(k) |Returns key k ’s associated value, or None if k isn’t in dict d ➤ 146|
|d.get(k, v) |Returns key k ’s associated value, or v if k isn’t in dict d |
|d.items() |Returns a view of all the (key, value) pairs in dict d |
|d.keys() |Returns a view of all the keys in dict d |
|d.pop(k) |Returns key k ’s associated value and removes the item whose key is k , or raises a KeyError exception if k isn’t in d |
|d.pop(k, v)| Returns key k ’s associated value and removes the item whose key is k , or returns v if k isn’t in dict d |
|d.popitem() |Returns and removes an arbitrary (key, value) pair from dict d , or raises a KeyError exception if d is empty |
|d.setdefault(k, v) |The same as the /*dict.get()*/ method, except that if the key is not in dict d , a new item is inserted with the key k , and with a value of None or of v if v is given 
|d.update(a) |Adds every (key, value) pair from a that isn’t in dict d to d , and for every key that is in both d and a , replaces the corresponding value in d with the one in a — a can be a dictionary, an iterable of (key, value) pairs, or keyword arguments| 
|d.values() |Returns a view of all the values in dict d|

### Dictionary functions 

|S.No.	|Function  |Description|
|--------|--------------------|-------------------------------------------------------------------------|
|1	|cmp(dict1, dict2)|No longer available in Python 3.|
|2	|len(dict)|Gives the total length of the dictionary. This would be equal to the number of items in the dictionary.|
|3	|str(dict)|Produces a printable string representation of a dictionary|
|4	|type(variable)|Returns the type of the passed variable. If passed variable is dictionary, then it would return a dictionary type.|

### Dictionary, lists etc. example
```diff
# dirwalk - example dirwalk2.py in /home/marta/IOS 655 Python a Bash/pokusy

import os
import fnmatch
import string as s
import codecs

words = {}
without = s.whitespace + s.punctuation +s.digits +  "'" + '"' + " " + "-"

for root, dir, files in os.walk("/home/marta/IOS 655 Python a Bash/pokusy"):
    for file in files:
        if file.endswith(".py"):
            for line in open(file,'r', encoding="ascii", errors="surrogateescape"):               
                for word in line.lower().split():
                    word = word.strip(without)
                    if len(word) > 2:
                        words[word] = words.get(word,0) + 1

for word in sorted(words):
    if words[word] > 1:
        print("'{0}' occurs {1}times".format(word, words[word]))

....
orig': 2, 'mkpasswd': 3, 'ocitnete': 3, 'w.close': 2, 'x00b': 60, 'str(hex(k': 1, 'minemenubar(self': 1, 'bearing=azimut).longitude': 12, 'm\udcc3\udcadst\udcc4\udc9b': 9}
->>> type(words)
<class 'dict'>
->>> words['mkpasswd']
3
->>> 
# prices values
# example.py
# /home/marta/IOS 655 Python a Bash/cookbook/python-cookbook-master/src/1/calculating_with_dictionaries
# Example of calculating with dictionaries

prices = {
   'ACME': 45.23,
   'AAPL': 612.78,
   'IBM': 205.55,
   'HPQ': 37.20,
   'FB': 10.75
}
```

# Find min and max price

```diff
min_price = min(zip(prices.values(), prices.keys()))
max_price = max(zip(prices.values(), prices.keys()))

print('min price:', min_price)
print('max price:', max_price)

print('sorted prices:')
prices_sorted = sorted(zip(prices.values(), prices.keys()))
for price, name in prices_sorted:
    print('    ', name, price)
```

Output is

```diff
min price: (10.75, 'FB')
max price: (612.78, 'AAPL')
sorted prices:
     FB 10.75
     HPQ 37.2
     ACME 45.23
     IBM 205.55
     AAPL 612.78

->>> price = dict(zip(prices.values(), prices.keys()))
->>> price
{10.75: 'FB', 205.55: 'IBM', 612.78: 'AAPL', 45.23: 'ACME', 37.2: 'HPQ'}
->>> prices.values()
dict_values([612.78, 45.23, 37.2, 10.75, 205.55])
->>> prices.items()
dict_items([('AAPL', 612.78), ('ACME', 45.23), ('HPQ', 37.2), ('FB', 10.75), ('IBM', 205.55)])
->>> prices.keys()
dict_keys(['AAPL', 'ACME', 'HPQ', 'FB', 'IBM'])
->>> 
```
## lambda, map, filter and reduce in Python
### lambda

lambda operator or lambda function is used for creating small, one-time and anonymous function objects in Python.

## Basic syntax
```diff
lambda arguments : expression
```
lambda operator can have any number of arguments, but it can have only one expression. It cannot contain any statements and it returns a function object which can be assigned to any variable.

### Example:
```diff
# Call the function
add(2, 3)  # Output: 5
```
Function in python:
```diff
def add(x, y): 
    return x + y
```  

Above function name is add, it expects two arguments x and y and returns their sum.

Let’s see how we can convert the above function into a _lambda_ function:
```diff
add = lambda x, y : x + y 
  
print add(2, 3) # Output: 5
```
In _lambda x, y: x + y_; x and y are arguments to the function and x + y is the expression which gets executed and its values is returned as output.

_lambda x, y: x + y_ returns a function object which can be assigned to any variable, in this case function object is assigned to the add variable.
```diff
type (add) # Output: function
```
If we check type of add, it is a function.

Mostly lambda functions are passed as parameters to a function which expects a function objects as parameter like map, reduce, filter functions

### map

### Basic syntax
```diff
map(function_object, iterable1, iterable2,...)
```
map functions expects a function object and any number of iterables like list, dictionary, etc. It executes the function_object for each element in the sequence and returns a list of the elements modified by the function object.

### Example:
```diff
def multiply2(x):
  return x * 2
```    
map(multiply2, [1, 2, 3, 4])  # Output [2, 4, 6, 8]

In the above example, map executes multiply2 function for each element in the list i.e. 1, 2, 3, 4 and returns [2, 4, 6, 8]

Let’s see how we can write the above code using map and _lambda_.
```diff
map(lambda x : x*2, [1, 2, 3, 4]) #Output [2, 4, 6, 8]
```
Just one line of code and that’s it.

### Iterating over a dictionary using map and lambda
```diff
dict_a = [{'name': 'python', 'points': 10}, {'name': 'java', 'points': 8}]
  
map(lambda x : x['name'], dict_a) # Output: ['python', 'java']
  
map(lambda x : x['points']*10,  dict_a) # Output: [100, 80]

map(lambda x : x['name'] == "python", dict_a) # Output: [True, False]
```
In the above example, each dict of dict_a will be passed as parameter to the lambda function. Result of lambda function expression for each dict will be given as output.

### Multiple iterables to the map function

We can pass multiple sequences to the map functions as shown below:
```diff
list_a = [1, 2, 3]
list_b = [10, 20, 30]
  
map(lambda x, y: x + y, list_a, list_b) # Output: [11, 22, 33]
```
Here, each i^th element of list_a and list_b will be passed as argument to the lambda function.

In Python3, map function returns an iterator or map object which gets lazily evaluated. Just like zip function is lazily evaluated. Lazily evaluation is explained in more detail in the zip function article

Neither we can access the elements of the map object with index nor we can use len() to find the length of the map object

We can force convert the map output i.e. the map object to list as shown below:
```diff
map_output = map(lambda x: x*2, [1, 2, 3, 4])
print(map_output) # Output: map object: <map object at 0x04D6BAB0>

list_map_output = list(map_output)

print(list_map_output) # Output: [2, 4, 6, 8]
```
### filter

### Basic syntax
```diff
filter(function_object, iterable)
```
filter function expects two arguments, function_object and an iterable. function_object returns a boolean value. function_object is called for each element of the iterable and filter returns only those element for which the function_object returns true.

Like _map _function, _filter _function also returns a list of element. Unlike _map _function _filter _function can only have one iterable as input.

### Example:
Even number using _filter _function
```diff
a = [1, 2, 3, 4, 5, 6]
filter(lambda x : x % 2 == 0, a) # Output: [2, 4, 6]
```
Filter list of dicts
```diff
dict_a = [{'name': 'python', 'points': 10}, {'name': 'java', 'points': 8}]

filter(lambda x : x['name'] == 'python', dict_a) # Output: [{'name': 'python', 'points': 10}]
```
Similar to _map_, _filter _function in Python3 returns a _filter _object or the iterator which gets lazily evaluated. Neither we can access the elements of the filter object with index nor we can use len() to find the length of the filter object.
```diff
list_a = [1, 2, 3, 4, 5]

filter_obj = filter(lambda x: x % 2 == 0, list_a) # filter object <filter at 0x4e45890>

even_num = list(filter_obj) # Converts the filer obj to a list

print(even_num) # Output: [2, 4]
```
## reduce
Reduce is a really useful function for performing some computation on a list and returning the result. It applies a rolling computation to sequential pairs of values in a list. For example, if you wanted to compute the product of a list of integers.
You need to iterate over the dictionary while reducing it with an initial value of zero.
Note, iterating over a dictionary, actually iterates over the keys so you need to index the dictionary to get the value
```diff
reduce(lambda x, key:x + h[key] * (h[key] - 1), h, 0)
```
Alternatively, as you are only interested in the values of the dictionary, caring least about the key, just iterate on the values of the dictionary

```diff
reduce(lambda x, value:x + value * (value - 1), h.values(), 0)
```
### Example
```diff
product = 1

list = [1, 2, 3, 4]
for num in list:
    product = product * num

from functools import reduce
product = reduce((lambda x, y: x * y), [1, 2, 3, 4])
```

### Explain the example
```diff
dic={'golden coin': 
              {'price': 100, 'weight': 50, 'amount': 200}, 
    'silver coin': 
              {'price': 10, 'weight': 20, 'amount': 1000}, 
    'ruby': 
              {'price': 1000, 'weight': 200, 'amount': 2}}

# Uses the list composition to make the key value pairs over a dictionary.
dict2list = lambda dic: [(k, v) for (k, v) in dic.items()]

# Use the built in dictionary constructor to convert the list.
list2dict = lambda lis: dict(lis)

# Example Usage follows:

dict1 = { 'a':1, 'b':2, 'c':3, 'd':4 }

# Filter function
is_even = lambda item: item[1] % 2 == 0
# Map functions
add_two = lambda item: (item[0], item[1] + 2)
add_sss = lambda item: ("%s SSS" % item[0], item[1])
# Reduce function
add_all = lambda x, y: ("%s %s" % (x[0], y[0]), x[1] + y[1])

# Make sure you have the [] around the reduce call.
list2dict([reduce(add_all, map(add_two, map(add_sss, filter(is_even, dict2list( dict1 )))))])
```
### Exaples of usage map,filter, reduce and others
In Python3, the functionality of _map _and _filter _was intentionally changed to return iterators, and _reduce _was removed from being a built-in and placed in _functools.reduce_.

So, for _filter _and _map_, you can wrap them with _list()_ to see the results like you did before.

```diff
->>> def f(x): return x % 2 != 0 and x % 3 != 0
...
->>> list(filter(f, range(2, 25)))
[5, 7, 11, 13, 17, 19, 23]
->>> def cube(x): return x*x*x
...
->>> list(map(cube, range(1, 11)))
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
->>> import functools
->>> def add(x,y): return x+y
...
->>> functools.reduce(add, range(1, 11))
55
->>>

->>> def f(x): return x % 2 != 0 and x % 3 != 0
...
->>> [i for i in range(2, 25) if f(i)]
[5, 7, 11, 13, 17, 19, 23]
->>> def cube(x): return x*x*x
...
->>> [cube(i) for i in range(1, 11)]
[1, 8, 27, 64, 125, 216, 343, 512, 729, 1000]
->>>
```

## csv2html
### I made my own simple program csv2html_marta.py

**Marta csv2html simple**

```diff
import sys
import csv

try:
    
    f_out = open("/home/marta/martacsv.html","w")

    f_out.write('<table border="1" style="table-layout: fixed">')
    f_out.write('<tr bgcolor="#00FF00">')
    f_out.write('<th width="15%">Name</th><th width="15%">Occupation</th>')
    f_out.write('<th width="15%">Phone</th><th width="15%">Opinion</th></tr>')
    
    for line in open("/home/marta/martacsv.csv",'r', encoding="ascii", errors="surrogateescape"): 
        f_out.write('<tr>')
        s = line.split(",")
        
        for i in s:
            f_out.write('<td>{} </td>'.format(i))
        f_out.write('</tr>')
    f_out.write('</table>')
    
    f_out.close()                    
    
except OSError as err:
    print("OS error: {0}".format(err))
```
## Files
Files are opened using the built-in open() function, which returns a “file object” (of type io.TextIOWrapper for text files). The open() function takes one mandatory argument—the filename, which may include a path—and up to six optional arguments, two of which we briefly cover here. The second argument is the mode—this is used to specify whether the file is to be treated as a text file or as a binary file, and whether the file is to be opened for reading, writing, appending, or a combination of these.

For text files, Python uses an encoding that is platform-dependent. Where possible it is best to specify the encoding using open() ’s encoding argument, so the syntaxes we normally use for opening files are these:

```diff
->>>fin = open(filename, encoding="utf8")        # for reading text
->>>fout = open(filename, "w", encoding="utf8")  # for writing text
```
Once a file is opened for reading in text mode, we can read the whole file into a single string using the file object’s read() method, or into a list of strings using the file object’s readlines() method. A very common idiom for reading line by line is to treat the file object as an iterator:

```diff
->>>for line in open(filename, encoding="utf8"):
-      process(line)
```
After opening the file must be also closed. The opening and close is good to use with Try - except handling.

See and explain the function 

```diff
import sys

sites = {}
for filename in sys.argv[1:]:
    for line in open(filename):
        i = 0
        while True:
            site = None
            i = line.find("http://", i)
            if i > -1:
                i += len("http://")
                for j in range(i, len(line)):
                    if not (line[j].isalnum() or line[j] in ".-"):
                        site = line[i:j].lower()
                        break
                if site and "." in site:
                    sites.setdefault(site, set()).add(filename)
                i = j
            else:
                break

```


We begin by creating an empty dictionary. Then we iterate over each file listed
on the command line and each line within each file. We must account for the
fact that each line may refer to any number of Web sites, which is why we keep
calling str.find() until it fails. If we find the string “http://”, we increment i
(our starting index position) by the length of “http://”, and then we look at each
succeeding character until we reach one that isn’t valid for a Web site’s name.
If we find a site (and as a simply sanity check, only if it contains a period), we
add it to the dictionary.


### Dictionary Comprehensions

A dictionary comprehension is an expression and a loop with an optional condition enclosed in braces, very 
 similar to a set comprehension. Like list and set comprehensions, two syntaxes are supported:

{keyexpression: valueexpression for key, value in iterable}
{keyexpression: valueexpression for key, value in iterable if condition}

```diff
->>>file_sizes = {name: os.path.getsize(name) for name in os.listdir(".")}
->>> file_sizes
{'METS_Archivematica.py': 7777, '327_zmena_pixelu3.py': 920, 'GC5JDGNo.txt': 4072, 'GC5TB1W_imaginarni_sendmail_ssl465_pokus2.py': 2301, 'image_change_format_and_resolution_pokus2_and_make_watermark.py': 1519
->>> type(file_sizes)
<class 'dict'>

->>> s = [(k, file_sizes[k]) for k in sorted(file_sizes, key=file_sizes.get, reverse=True)]
->>> s
[('Diary0002_watermark.tif', 43779222), ('Dopis Hindenburg.tif', 27879198), ('01-KfN1400010001_watermark.jpg', 6614857), ('Dopis Hindenburg_watermark.jpg', 2346677), ('6.zip', 1544925), ('tibia.jpg', 1245268),

->>> file_sizes = {name: os.path.getsize(name) for name in os.listdir(".")
if name.endswith(".tif") or name.endswith(".jpg")}
->>> file_sizes
{'Dopis Hindenburg_small.jpg': 42387, 'arcsight.jpg': 9294, '01-KfN1400010001_watermark.tif': 528000, '3.jpg': 4722, 'Dopis Hindenburg.tif': 27879198, '01-KfN1400010001_watermark.jpg': 6614857, 'tibia-watermarked.jpg': 339213, 'kdo2_watermark.jpg': 17844, 'Dopis Hindenburg_watermark.jpg': 2346677, 'baby_labut.jpg': 8678, '01-KfN1400010001-watermarked.tif': 8, 'brvnatka.jpg': 88393, 'Dopis Hindenburg.tif_small.jpg': 107001, 'logo_ju2_small.jpg': 79456, 'accept.jpg': 841, '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg': 123645, '01-KfN1400010001.tif': 535516, 'Diary0002_watermark.tif': 43779222, 'tibia.jpg': 1245268}

->>> inverted_file_sizes = {v: k for k, v in file_sizes.items()}
->>> inverted_file_sizes
{528000: '01-KfN1400010001_watermark.tif', 79456: 'logo_ju2_small.jpg', 8678: 'baby_labut.jpg', 841: 'accept.jpg', 8: '01-KfN1400010001-watermarked.tif', 6614857: '01-KfN1400010001_watermark.jpg', 1245268: 'tibia.jpg', 339213: 'tibia-watermarked.jpg', 9294: 'arcsight.jpg', 4722: '3.jpg', 42387: 'Dopis Hindenburg_small.jpg', 17844: 'kdo2_watermark.jpg', 2346677: 'Dopis Hindenburg_watermark.jpg', 43779222: 'Diary0002_watermark.tif', 88393: 'brvnatka.jpg', 107001: 'Dopis Hindenburg.tif_small.jpg', 535516: '01-KfN1400010001.tif', 123645: '5125a665-780a-4630-9e1a-0e06985ebb16_l.jpg', 27879198: 'Dopis Hindenburg.tif'}

```
Example to play with:
```diff
items = {'golden coin': {'price': 100, 'weight': 50, 'amount': 200}, 'silver coin': {'price': 10, 'weight': 20, 'amount': 1000} , 'ruby': {'price': 1000, 'weight': 200, 'amount': 2}}
```
Create a list from it.

### Default Dictionaries
Default dictionaries are dictionaries—they have all the operators and methods that dictionaries provide. What makes default dictionaries different from plain dictionaries is the way they handle missing keys; in all other respects they behave identically to dictionaries. (In object-oriented terms, defaultdict is a subclass of dict).

```diff
->>> import collections
->>> words = collections.defaultdict(int)

->>> type(words)
<class 'collections.defaultdict'>
->>> 
```

** program uniquewords2.py **

```diff
import string
import sys

words = {}
strip = string.whitespace + string.punctuation + string.digits + "\"'"
for filename in sys.argv[1:]:
    with open(filename) as file:
        for line in file:
            for word in line.lower().split():
                word = word.strip(strip)
                if len(word) > 2:
                    words[word] = words.get(word, 0) + 1
for word in sorted(words):
    print("'{0}' occurs {1} times".format(word, words[word]))


result

->>> marta@marta-ubuntu:~$ python3 /home/marta/IOS\ 655\ Python\ a\ -Bash/python3_summerfield/home/mark/books/programming-in-python/py30eg/uniquewords1.py -/home/marta/martacsv.csv
'accounts,(555)791-3471,"not' occurs 1 times
'again' occurs 1 times
'call' occurs 1 times
'director,(555)218-3981,said' occurs 1 times
'gave' occurs 1 times
'grayson,senior' occurs 1 times
'he's' occurs 1 times
'interested' occurs 2 times
'jim' occurs 1 times
'manager,(555)761-2385,"spoke' occurs 1 times
'melissa' occurs 1 times
'next' occurs 1 times
'potter,head' occurs 1 times
'prescilla' occurs 1 times
'referral' occurs 1 times
'tuesday' occurs 1 times
'week' occurs 1 times
'winston,development' occurs 1 times

```
The words default dictionary will never raise a KeyError . If we were to write x = words["xyz"] and there was no item with key "xyz" , when the access is attempted and the key isn’t found, the default dictionary will immediately create a new item with key "xyz" and value 0 (by calling int() ), and this value is what will be assigned to x.

### Ordered Dictionaries

The ordered dictionaries type— collections.OrderedDict —was introduced with Python 3.1 in fulfillment of PEP 372. Ordered dictionaries can be used as drop-in replacements for unordered dict s because they provide the same API. The difference between the two is that ordered dictionaries store their items in
the order in which they were inserted—a feature that can be very convenient.

```diff
->>> import collections
->>> d = collections.OrderedDict([('z', -4), ('e', 19), ('k', 7)])

->>> d
OrderedDict([('z', -4), ('e', 19), ('k', 7)])
->>> type(d)
<class 'collections.OrderedDict'>
->>> 

```
tasks = collections.OrderedDict()
tasks[8031] = "Backup"
tasks[4027] = "Scan Email"
tasks[5733] = "Build System"

It reminds e.g. registries...

Another type is Sorted Ordered Dictionary

Given a dictionary, d , we can convert it into a sorted
dictionary like this: d = collections.OrderedDict(sorted(d.items())) .

```diff
->>> d
OrderedDict([('z', -4), ('e', 19), ('k', 7)])

->>> d = collections.OrderedDict(sorted(d.items()))
->>> d
OrderedDict([('e', 19), ('k', 7), ('z', -4)])
->>> 

```

## Iterators and Iterable Operations and Functions
An iterable data type is one that can return each of its items one at a time. Any object that has an /__iter__() method/, or any sequence (i.e., an object that has a /__getitem__() method/ taking integer arguments starting from 0) is an iterable and can provide an iterator. An iterator is an object that provides a __next__() method which returns each successive item in turn, and raises a StopIteration
exception when there are no more items.
Exception in iteration is /StopIteration exception/.

*all() , any() , len() , min() , max() , and sum()*

```diff
->>> x.append("Marta")
->>> all(x)
True
->>> x
[-2, 9, 7, -4, 3, 'Marta']

->>> x.append(0)
->>> all(x)
False

# another example
->>> import re
->>> lit = {'B', 'C', 'a', 'c', 'd', 'f', 'g'}
->>> broken = {'A', 'D', 'G', 'e'}
->>> all(re.match('[A-Ga-g]', s) for s in lit | broken)
True

```
### enumetarate() 
very useful. I used it here

```diff
def trans_cipher(string,keyword,en):

    k = list(enumerate(keyword.upper()))    
    k = sorted(k, key=itemgetter(1))
    keys = [(i,k[i][0]) for i in range(len(k))]
    string_en=""

    if en:           
        for i in range(0,len(string),len(keys)):
            for j in keys:
                try:
                    string_en += string[i+j[1]]
                except IndexError:
                    pass
    else:
      
        keys = sorted(keys,key=getKey)        
        for i in range(0,len(string),len(keys)):
            for j in keys:
                try:
                    string_en += string[i+j[0]]
                except IndexError:
                    pass       
    
    return string_en                           

see

->>> keyword = "Python"
->>> k = list(enumerate(keyword.upper()))
->>> k
[(0, 'P'), (1, 'Y'), (2, 'T'), (3, 'H'), (4, 'O'), (5, 'N')]
->>> 

```
## Common Iterable Operators and Functions

|Syntax |Description|
|--------------------|---------------------------------------------------------------------------|
|s + t |Returns a sequence that is the concatenation of sequences **s** and **t**| 
|s * n| Returns a sequence that is int n concatenations of sequence **s**|
|x in i|Returns True if item **x** is in iterable **i** ; use not in to reverse the test|
|all(i)| Returns True if every item in iterable **i** evaluates to **True**|
|any(i) |Returns True if any item in iterable **i** evaluates to **True**|
|enumerate(i,start)|Normally used in **for** ... **in** loops to provide a sequence of (index, item) tuples with indexes starting at 0 or **start** ; see text|
|len(x) |Returns the length of **x** . If **x** is a collection it is the number of items; if **x** is a string it is the number of characters.|
|max(i, key) |Returns the biggest item in iterable **i** or the item with the biggest **key** value if a key function is given|
|min(i, key) |Returns the smallest item in iterable **i** or the item with the smallest key(item) value if a **key** function is given|
|range(start,stop,step)| Returns an integer iterator. With one argument (**stop**), the iterator goes from 0 to **stop**-1; with two arguments (**start**, **stop**) the iterator goes from **start** to **stop**-1; with three arguments it goes from start to **stop**-1 in steps of **step** |
|reversed(i)|Returns an iterator that returns the items from iterator **i** in reverse order|
|sorted(i,key,reverse)|Returns a list of the items from iterator **i** in sorted order; **key** is used to provide sorting mechanism.If **reverse** is True the sorting is done in reverse order.|
|sum(i,start)|Returns the sum of the items in iterable **i** plus **start** (which defaults to 0); i may not contain strings|
|zip(i1,..., iN)|Returns an iterator of tuples using the iterators **i1** to **iN**|

## Copying Collections

### Examples

**1. Check whether the key apple is present in dictionary price.**
```diff
->>> price = {"grape": 35, "apple": 50, "orange": 60}
->>> print("apple" in price.keys())
```
**2.  Check whether the key peach is present in dictionary price.**
```diff
->>> price = {"grape": 35, "apple": 50, "orange": 60}
->>> fruits = set(price.keys())
->>> print('peach' in fruits)
```
**3. Find the element with maximum length.** 
```diff
->>> languages = ('Python', 'C++', 'Java', 'Perl')
->>> print(max(languages, key = len))
```
** 4. Find the maximum number in the below list.** 
```diff
->>> numbers = [16, 29, 35, 90, 65, 167, 98]
->>> print(max(numbers))
```

**5. Find the number with highest last digit** 

```diff
->>> numbers = [16, 29, 35, 90, 65, 167, 98]
```
**Method 1**
```diff
def last(num):
    return num%10

->>> print (max(numbers, key=last))
```
**Method 2**
```diff
def last(num):
    num = str(num)
    return num[-1]

->>> print (max(numbers, key=last))
```
**5. Find the longest element in the list; in case of conflict find the one with highest first character**
```diff
->>> languages = ['Python', 'C++', 'Java', 'Perl', 'George']

def largest(lang):
    count = 0
    for i in lang:
        if i.lower() in "aeiou":
            count = count + 1
    return len(lang), count

->>> print (max(languages, key=largest))
```
**6. Print list elements along with their corresponding indices.**
```diff
->>> languages = ['Python', 'C++', 'Java', 'Perl']
->>> list1 = list(enumerate(languages))
->>> for num, lang in list1:
-          print ("{0} is at index {1}".format(lang, num))
```
**7. Assign student registration numbers starting from 11100 and print the names and corresponding numbers.**
```diff
->>> students = ['Alex', 'Veronika', 'Martin', 'Sowmya']

->>> for i in enumerate(students, 11100):
-    print ("{0}'s reg. number is {1}".format(i[1], i[0]))
```
**8. Enumerate dictionary keys.**
```diff
->>> profits = {"Google": 10.98, "Nokia": 3.45, "Siemens": 2.67}

->>> print(list(enumerate(profits.keys())))
```
### Reversing a tuple
```diff
->>> languages = ('Python', 'C++', 'Java', 'Perl', 'George']) 
->>> print(tuple(reversed(languages))) ('George', 'Perl', 'Java', 'C++', 'Python')

->>> names = ['d', 'b', 'a', 'c'] 
->>> marks = [10, 30, 20, 19] 
->>> print(list(zip(names, marks))) [('d', 10), ('b', 30), ('a', 20), ('c', 19)]

->>> prices = {'ACME': 45.23,  'AAPL': 612.78,  'IBM': 205.55,  'HPQ': 37.20,  'FB': 10.75  }

# another example
->>> a=[4, 5, 6, 7]
->>> b=[8, 9, 1, 12]
->>> c=[4,8,15,7]
->>> map(lambda i,j: i+j, a,b)
+<map object at 0x02DE2730>
->>> [ (lambda i,j: i+j) for i,j in zip(a,b)]
[<function <listcomp>.<lambda> at 0x02DE1F60>, <function <listcomp>.<lambda> at 0x02DE1FA8>, <function <listcomp>.<lambda> at 0x02DF9030>, <function <listcomp>.<lambda> at 0x02DF9078>]
->>> list(map(lambda i,j: i+j, a,b))
[12, 14, 7, 19]

```

### Find min and max price
```diff
->>> min_price = min(zip(prices.values(), prices.keys())) 
->>> print('min price:', min_price) min price: (10.75, 'FB')

->>> max_price = max(zip(prices.values(), prices.keys())) 
->>> print('max price:', max_price) max price: (612.78, 'AAPL')

->>> print('sorted prices:') 
->>> prices_sorted = sorted(zip(prices.values(), prices.keys())) 
->>> for price, name in prices_sorted: 
->>> print(' ', name, price) sorted prices: FB 10.75 HPQ 37.2 ACME 45.23 IBM 205.55 AAPL 612.78

->>> price = dict(zip(prices.values(), prices.keys())) 
->>> price {10.75: 'FB', 205.55: 'IBM', 612.78: 'AAPL', 45.23: 'ACME', 37.2: 'HPQ'}
```

### Programming Practice:
### HW6: Dictionary from file - moderate
The file tables.csv consists of multiplication tables corresponding to 1, 5, 10, and 15 with a separation of 3 tab-spaces between each column. Write a Python program to convert the file contents into a dictionary, where each dictionary element consists of a pair of multiplicands separated by a comma as the key and their product as the corresponding value as shown below.



{'1,1':1, '1,2':2, '1,3':3, '1,4':4, ..., '5,1':5, '5,2':10, ..., '15,8':120, '15,9':135, '15,10':150}

 	
[tables.csv](https://raw.githubusercontent.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/master/tables.csv)

### HW4: find words with the pattern - easy
Make the Python program which will:

From The dictionary txt file is here.  Find and print on the screen all the words from the file with the following pattern:

012324567    
Pattern are done like these e.g. ‘0.0.1.2.3’ [‘AARON’, ‘LLOYD’, ‘OOZED’]  

**7. The below dictionary ip_access consists of a list of IP addresses along with their number of access to a particular website. ip_access = {"48.21.210.112": 9, "110.48.210.54": 5, "180.237.190.30": 5}**

Sort the items on the basis of (i) IP addresses, (ii) number of attempts (if there is conflict use IP addresses as the tie breaker)

**8. In the below dictionary, sort the values in descending order, and display keys and values in the sorted order.** items = {'a': 34, 'cd': 68, 'gf': 25, 'me': 2.4, 'abc': -2.25, 'fg': -0.23}

Expected output: [('cd', 68), ('a', 34), ('gf', 25), ('me', 2.4), ('fg', -0.23), ('abc', -2.25)]

***How can I merge two Python dictionaries in a single expression?***
```diff
->>> x = {'a': 1, 'b': 2}
->>> y = {'b': 3, 'c': 4}
->>> z1=zip(x,y)
->>> z1
<zip object at 0x02DEA5A8>
->>> z1=dict(zip(x,y))
->>> z1
{'a': 'c', 'b': 'b'}  # WRONG
>>> z2=x.copy()
>>> z2.update(y)
>>> z2
{'a': 1, 'c': 4, 'b': 3}

->>> z3 = dict(x.items() | y.items())
->>> z3
{'a': 1, 'c': 4, 'b': 3}

->>> z4={**x,**y}  # python above v.3.5
{'a': 1, 'c': 4, 'b': 3}
->>> z4
{'a': 1, 'c': 4, 'b': 3}
```
In these examples, Python merges dictionary keys
in the order listed in the expression, overwriting 
duplicates from left to right.


 