Python is a highly abstracted and "loose" interpreted language. Source files are processed while they're executed and errors(even syntactic) may not happen unless the program reaches the part of the code with those errors. 

## Variables
Typing in python is dynamic and weak. Variables have implicit types but they are not bound to those types. 
```
#a is an int
a = 1
print(type(a))
#a is now a string 
a = '1'
print(type(a))
#types can sometimes be explicit
a = str(1)
print(type(a))
```

## Lists
Much like variables, lists (and similar structures) are also very loose in what they represent. 
```
#empty list
a = []
# lists with numbers and strings 
a = [1,2,'a']
#adds a new value by concatenating both lists
a += ['b']
print(a)
#adds a list to the list
a += [[1,2]]
#iterates though values and prints them and their types
for i in a:
 print(str(i) + ' ' + str(type(i)))
```

And, as lists are effectively just a bunch of sequential values, they can be accessed as if they were just sequential values.
```
#creates three variables from a list of three values
v1, v2, v3 = [1,2,3]
#turns them back into a list and prints it
print([v1,v2,v3])
#creates a list of three values 
l = [11,22,33]
#truncates list and updates values, the number of variables must match the number of values in the list 
v1, v2 = l[:2]
print([v1,v2])
```

## Dictionaries 
Python has dictionaries which are effectively hash functions that map a certain key to a value. 
```
#blank dictionary
d = {}
#dictionary with key-value pair 'a'->2
d = {'a':2}
#access value through key 
print(d['a'])
#modify and add keys
d['a'] = 1
d['b'] = 3
print(d)
```

## Objects 
Python can also be object oriented. Objects can be assigned arbitrary attributes at any point during execution. 
```
class Object:
 #initializes object
 def __init__(self, name):
  self.name = name
  print('object created')

o = Object('obj1')
print(o.name)
o.type = 'object type'
print(o.type)
```

# Functions
Functions in python can be treated as values and assigned to variables. 
```
#function with a default value of 'None'
def f(v = None):
 print('v = '+str(v))

f(1)
f()
f('a')

def callFunction(f):
 #tests if variable f is a function
 if callable(f):
  #calls function
  f()
 else:
  print('not a function')

callFunction(1)
callFunction(f)
```