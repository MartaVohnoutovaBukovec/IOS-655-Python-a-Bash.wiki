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
## 10 Examples to Master *args and **kwargs in Python

Functions are building blocks in Python. They take zero or more arguments and return a value. Python is pretty flexible in terms of how arguments are passed to a function. The *args and **kwargs make it easier and cleaner to handle arguments.
The important parts are “*” and “**”. You can use any word instead of args and kwargs but it is the common practice to use the words args and kwargs. Thus, there is no need for unnecessary adventures.
In this post, we will go over 10 examples that I think will make the concept of *args and **kwargs crystal clear.

#### Example 1
Consider the following function that sums up two numbers.
```diff
def addition(a, b):
   return a + b
print(addition(3,4))
7
```

This function sums up only two numbers. What if we want a function that sums up three or four numbers? We may not even want to put a constraint on the number of arguments that passes to the function.
In such cases, we can use *args as parameter.
*args allow a function to take any number of positional arguments.

```diff
def addition(*args):
   result = 0
   for i in args:
      result += i
   return result
```
The parameters passed to the addition function are stored in a tuple. Thus, we can iterate over the args variable.

```diff
print(addition())
0
print(addition(1,4))
5
print(addition(1,7,3))
11
```

#### Example 2
Before the second example, it is better to explain the difference between a positional argument and a key word argument.
Positional arguments are declared by a name only.
Keyword arguments are declared by a name and a default value.
When a function is called, values for positional arguments must be given. Otherwise, we will get an error.
If we do not specify the value for a keyword argument, it takes the default value.

```diff
def addition(a, b=2): #a is positional, b is keyword argument
   return a + b

print(addition(1))
3

def addition(a, b): #a and b are positional arguments
   return a + b

print(addition(1))

-TypeError: addition() missing 1 required positional argument: 'b'
```

We can do the second example now. It is possible to use the *args and named variables together. The following function prints the passed arguments accordingly.

```diff
def arg_printer(a, b, *args):
   print(f'a is {a}')
   print(f'b is {b}')
   print(f'args are {args}')

arg_printer(3, 4, 5, 8, 3)
a is 3
b is 4
args are (5, 8, 3)

```
The first two values are given to a and b. The remaining values are stored in the args tuple.

#### Example 3
Python wants us to put keyword arguments after positional arguments. We need to keep that in mind when calling a functions.
Consider the following example:

```diff
arg_printer(a=4, 2, 4, 5)
-SyntaxError: positional argument follows keyword argument
```

If we assign a value to a positional argument, it becomes a keyword argument. Since it is followed by positional arguments, we get a SyntaxError.


#### Example 4
In the following function, the option is a keyword argument (it has a default value).

```diff
def addition(a, b, *args, option=True):
   result = 0
   if option:
      for i in args:
      result += i
      return a + b + result
   else:
      return result
```

This function performs addition operation if option is True. Since the default value is True, the function returns the sum of the arguments unless option parameter is declared as False.

```diff
print(addition(1,4,5,6,7))
23
print(addition(1,4,5,6,7, option=False))
0
```
#### Example 5
The **kwargs collect all the keyword arguments that are not explicitly defined. Thus, it does the same operation as *args but for keyword arguments.
**kwargs allow a function to take any number of keyword arguments.
By default, **kwargs is an empty dictionary. Each undefined keyword argument is stored as a key-value pair in the **kwargs dictionary.

```diff
def arg_printer(a, b, option=True, **kwargs):
   print(a, b)
   print(option)
   print(kwargs)
arg_printer(3, 4, param1=5, param2=6)
3 4
True
{'param1': 5, 'param2': 6}
```

#### Example 6
We can use both *args and **kwargs in a function but *args must be put before **kwargs.

```diff
def arg_printer(a, b, *args, option=True, **kwargs):
   print(a, b)
   print(args)
   print(option)
   print(kwargs)
arg_printer(1, 4, 6, 5, param1=5, param2=6)
1 4
(6, 5)
True
{'param1': 5, 'param2': 6}
```

#### Example 7
We can pack and unpack variables using *args and **kwargs.

```diff
def arg_printer(*args):
   print(args)
```
If we pass a list to the function above, it will stored in args tuple as one single element.

```diff
lst = [1,4,5]
arg_printer(lst)
([1, 4, 5],)
```

If we put an asterisk before lst, the values in the list will be unpacked and stored in args tuple separately.

```diff
lst = [1,4,5]
arg_printer(*lst)
(1, 4, 5)
```

#### Example 8
We can pass multiple iterables to be unpacked together with single elements. All values will be stored in the args tuple.

```diff
lst = [1,4,5]
tpl = ('a','b',4)
arg_printer(*lst, *tpl, 5, 6)
(1, 4, 5, 'a', 'b', 4, 5, 6)
```

#### Example 9
We can do the packing and unpacking with keyword arguments as well.

```diff
def arg_printer(**kwargs):
   print(kwargs)
```

But the iterable that is passed as keyword arguments must be a mapping such as a dictionary.

```diff
dct = {'param1':5, 'param2':8}
arg_printer(**dct)
{'param1': 5, 'param2': 8}
```

#### Example 10
If we also pass additional keyword arguments together with a dictionary, they will combined and stored in the kwargs dictionary.

```diff
dct = {'param1':5, 'param2':8}
arg_printer(param3=9, **dct)
{'param3': 9, 'param1': 5, 'param2': 8}
```

## Conclusion

**To summarize what we have covered:**
There are two types of arguments in a function which are positional arguments (declared by a name only) and keyword arguments (declared by a name and a default value).

When a function is called, values for positional arguments must be given. Keywords arguments are optional (they take the default value if not specified).

**args collects the positional arguments that are not explicitly defined and store them in a tuple
**kwargs does the same as **args but for keyword arguments. They are stored in a dictionary because keyword arguments are stored as name-value pairs.

Python does not allow positional arguments to follow keyword arguments. Thus, we first declare positional arguments and then keyword arguments.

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

## Deep copy and shallow copy Real Python Dan Bader

Shallow vs Deep Copying of Python Objects
by Dan Bader 9 Comments  advanced python

### Table of Contents

1. Making Shallow Copies
1. Making Deep Copies
1. Copying Arbitrary Python Objects
1. 3 Things to Remember

Assignment statements in Python do not create copies of objects, they only bind names to an object. For immutable objects, that usually doesn’t make a difference.

But for working with mutable objects or collections of mutable objects, you might be looking for a way to create “real copies” or “clones” of these objects.

Essentially, you’ll sometimes want copies that you can modify without automatically modifying the original at the same time. In this article I’m going to give you the rundown on how to copy or “clone” objects in Python 3 and some of the caveats involved.

Note: This tutorial was written with Python 3 in mind but there is little difference between Python 2 and 3 when it comes to copying objects. When there are differences I will point them out in the text.

Let’s start by looking at how to copy Python’s built-in collections. Python’s built-in mutable collections like lists, dicts, and sets can be copied by calling their factory functions on an existing collection:

```diff
-new_list = list(original_list)
-new_dict = dict(original_dict)
-new_set = set(original_set)
```

However, this method won’t work for custom objects and, on top of that, it only creates shallow copies. For compound objects like lists, dicts, and sets, there’s an important difference between shallow and deep copying:

A shallow copy means constructing a new collection object and then populating it with references to the child objects found in the original. In essence, a shallow copy is only one level deep. The copying process does not recurse and therefore won’t create copies of the child objects themselves.

A deep copy makes the copying process recursive. It means first constructing a new collection object and then recursively populating it with copies of the child objects found in the original. Copying an object this way walks the whole object tree to create a fully independent clone of the original object and all of its children.

I know, that was a bit of a mouthful. So let’s look at some examples to drive home this difference between deep and shallow copies.

Free Bonus: Click here to get access to a chapter from Python Tricks: The Book that shows you Python’s best practices with simple examples you can apply instantly to write more beautiful + Pythonic code.

### Making Shallow Copies
In the example below, we’ll create a new nested list and then shallowly copy it with the list() factory function:
```diff
>>> xs = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
>>> ys = list(xs)  # Make a shallow copy
```

This means ys will now be a new and independent object with the same contents as xs. You can verify this by inspecting both objects:

>>> xs
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
>>> ys
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
To confirm ys really is independent from the original, let’s devise a little experiment. You could try and add a new sublist to the original (xs) and then check to make sure this modification didn’t affect the copy (ys):

>>> xs.append(['new sublist'])
>>> xs
[[1, 2, 3], [4, 5, 6], [7, 8, 9], ['new sublist']]
>>> ys
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
As you can see, this had the expected effect. Modifying the copied list at a “superficial” level was no problem at all.

However, because we only created a shallow copy of the original list, ys still contains references to the original child objects stored in xs.

These children were not copied. They were merely referenced again in the copied list.

Therefore, when you modify one of the child objects in xs, this modification will be reflected in ys as well—that’s because both lists share the same child objects. The copy is only a shallow, one level deep copy:

>>> xs[1][0] = 'X'
>>> xs
[[1, 2, 3], ['X', 5, 6], [7, 8, 9], ['new sublist']]
>>> ys
[[1, 2, 3], ['X', 5, 6], [7, 8, 9]]
In the above example we (seemingly) only made a change to xs. But it turns out that both sublists at index 1 in xs and ys were modified. Again, this happened because we had only created a shallow copy of the original list.

Had we created a deep copy of xs in the first step, both objects would’ve been fully independent. This is the practical difference between shallow and deep copies of objects.

Now you know how to create shallow copies of some of the built-in collection classes, and you know the difference between shallow and deep copying. The questions we still want answers for are:

How can you create deep copies of built-in collections?
How can you create copies (shallow and deep) of arbitrary objects, including custom classes?
The answer to these questions lies in the copy module in the Python standard library. This module provides a simple interface for creating shallow and deep copies of arbitrary Python objects.

Making Deep Copies
Let’s repeat the previous list-copying example, but with one important difference. This time we’re going to create a deep copy using the deepcopy() function defined in the copy module instead:

>>> import copy
>>> xs = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
>>> zs = copy.deepcopy(xs)
When you inspect xs and its clone zs that we created with copy.deepcopy(), you’ll see that they both look identical again—just like in the previous example:

>>> xs
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
>>> zs
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
However, if you make a modification to one of the child objects in the original object (xs), you’ll see that this modification won’t affect the deep copy (zs).

Both objects, the original and the copy, are fully independent this time. xs was cloned recursively, including all of its child objects:

>>> xs[1][0] = 'X'
>>> xs
[[1, 2, 3], ['X', 5, 6], [7, 8, 9]]
>>> zs
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
You might want to take some time to sit down with the Python interpreter and play through these examples right about now. Wrapping your head around copying objects is easier when you get to experience and play with the examples firsthand.

By the way, you can also create shallow copies using a function in the copy module. The copy.copy() function creates shallow copies of objects.

This is useful if you need to clearly communicate that you’re creating a shallow copy somewhere in your code. Using copy.copy() lets you indicate this fact. However, for built-in collections it’s considered more Pythonic to simply use the list, dict, and set factory functions to create shallow copies.

Copying Arbitrary Python Objects
The question we still need to answer is how do we create copies (shallow and deep) of arbitrary objects, including custom classes. Let’s take a look at that now.

Again the copy module comes to our rescue. Its copy.copy() and copy.deepcopy() functions can be used to duplicate any object.

Once again, the best way to understand how to use these is with a simple experiment. I’m going to base this on the previous list-copying example. Let’s start by defining a simple 2D point class:

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f'Point({self.x!r}, {self.y!r})'
I hope you agree that this was pretty straightforward. I added a __repr__() implementation so that we can easily inspect objects created from this class in the Python interpreter.

Note: The above example uses a Python 3.6 f-string to construct the string returned by __repr__. On Python 2 and versions of Python 3 before 3.6 you’d use a different string formatting expression, for example:

def __repr__(self):
    return 'Point(%r, %r)' % (self.x, self.y)
Next up, we’ll create a Point instance and then (shallowly) copy it, using the copy module:

>>> a = Point(23, 42)
>>> b = copy.copy(a)
If we inspect the contents of the original Point object and its (shallow) clone, we see what we’d expect:

>>> a
Point(23, 42)
>>> b
Point(23, 42)
>>> a is b
False
Here’s something else to keep in mind. Because our point object uses immutable types (ints) for its coordinates, there’s no difference between a shallow and a deep copy in this case. But I’ll expand the example in a second.

Let’s move on to a more complex example. I’m going to define another class to represent 2D rectangles. I’ll do it in a way that allows us to create a more complex object hierarchy—my rectangles will use Point objects to represent their coordinates:

class Rectangle:
    def __init__(self, topleft, bottomright):
        self.topleft = topleft
        self.bottomright = bottomright

    def __repr__(self):
        return (f'Rectangle({self.topleft!r}, '
                f'{self.bottomright!r})')
Again, first we’re going to attempt to create a shallow copy of a rectangle instance:

rect = Rectangle(Point(0, 1), Point(5, 6))
srect = copy.copy(rect)
If you inspect the original rectangle and its copy, you’ll see how nicely the __repr__() override is working out, and that the shallow copy process worked as expected:

>>> rect
Rectangle(Point(0, 1), Point(5, 6))
>>> srect
Rectangle(Point(0, 1), Point(5, 6))
>>> rect is srect
False
Remember how the previous list example illustrated the difference between deep and shallow copies? I’m going to use the same approach here. I’ll modify an object deeper in the object hierarchy, and then you’ll see this change reflected in the (shallow) copy as well:

>>> rect.topleft.x = 999
>>> rect
Rectangle(Point(999, 1), Point(5, 6))
>>> srect
Rectangle(Point(999, 1), Point(5, 6))
I hope this behaved how you expected it to. Next, I’ll create a deep copy of the original rectangle. Then I’ll apply another modification and you’ll see which objects are affected:

>>> drect = copy.deepcopy(srect)
>>> drect.topleft.x = 222
>>> drect
Rectangle(Point(222, 1), Point(5, 6))
>>> rect
Rectangle(Point(999, 1), Point(5, 6))
>>> srect
Rectangle(Point(999, 1), Point(5, 6))
Voila! This time the deep copy (drect) is fully independent of the original (rect) and the shallow copy (srect).

We’ve covered a lot of ground here, and there are still some finer points to copying objects.

It pays to go deep (ha!) on this topic, so you may want to study up on the copy module documentation. For example, objects can control how they’re copied by defining the special methods __copy__() and __deepcopy__() on them.

3 Things to Remember
Making a shallow copy of an object won’t clone child objects. Therefore, the copy is not fully independent of the original.
A deep copy of an object will recursively clone child objects. The clone is fully independent of the original, but creating a deep copy is slower.
You can copy arbitrary objects (including custom classes) with the copy module.

