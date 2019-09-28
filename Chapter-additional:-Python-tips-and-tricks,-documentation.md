### What to look at 
[Practice, practice ....](https://py.checkio.org/)

### Theory of everything with Python
* [Moodle JU](https://elearning.jcu.cz)
* Mark Summerfield Programming in Python 3
* packtpub.com (graphics, plotting, Anaconda, Jupyter Notebook etc.)
* Python Digital Forensics Cookbook
* Dan Bader Python Tricks
* Machine learning with Python
* Artificial inteligence with Python
* Big data with Python
* SmartGrid Typhoon [Typhoon Python](https://pypi.org/project/Typhoon-HIL-API/)
* [MQTT protocol in Python](https://mqtt.org/tag/python)
* Biopython 
* [Mongo db and Python](https://realpython.com/introduction-to-mongodb-and-python/)
......

## Python tricks

#### How to sort a Python dict by value
```diff
# (== get a representation sorted by value)

->>> xs = {'a': 4, 'b': 3, 'c': 2, 'd': 1}

->>> sorted(xs.items(), key=lambda x: x[1])
[('d', 1), ('c', 2), ('b', 3), ('a', 4)]

# Or:

->>> import operator
->>> sorted(xs.items(), key=operator.itemgetter(1))
[('d', 1), ('c', 2), ('b', 3), ('a', 4)]
```
#### Different ways to test multiple flags at once in Python
```diff
x, y, z = 0, 1, 0

if x == 1 or y == 1 or z == 1:
    print('passed')

if 1 in (x, y, z):
    print('passed')

# These only test for truthiness:
if x or y or z:
    print('passed')

if any((x, y, z)):
    print('passed')
```
#### How can I merge two Python dictionaries in a single expression?

```diff
->>> x = {'a': 1, 'b': 2}
->>> y = {'b': 3, 'c': 4}
->>> z1=zip(x,y)
->>> z1
<zip object at 0x02DEA5A8>
->>> z1=dict(zip(x,y))
->>> z1
{'a': 'c', 'b': 'b'}  # WRONG
->>> z2=x.copy()
->>> z2.update(y)
->>> z2
{'a': 1, 'c': 4, 'b': 3}

->>> z3 = dict(x.items() | y.items())
->>> z3
{'a': 1, 'c': 4, 'b': 3}

->>> z4={**x,**y}  # python above v.3.5
{'a': 1, 'c': 4, 'b': 3}
->>> z4
{'a': 1, 'c': 4, 'b': 3}
```
In these examples, Python merges dictionary keys in the order listed in the expression, overwriting duplicates from left to right.