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
