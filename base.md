## Print
print("hello world")

## variables
a = 10

### There is no ; and {} in python

## Arithmetic operator:

x = 5
x += 5
print(x) // 10

x /= 5
print(x) // 2.0

## Getting user input values:
inputData = input("Enter a input string");
print(inputData)

## Comments
Single line comment - "#" to add comments
Multiline comment -
"""
This is
multiple
line comment
"""

'''
This is
multiple
line comment
'''
Both " and ' works.

## Type conversions
Generally execution is from right to left only.

num_int = 123
num_fl = 1.23
print(type(num_int+num_fl)) // converts int to float

num_int = 123
num_fl = 1.23
print(type(num_fl + num_int)) // converts int to float

num_int = 123
num_fl = "apple"
print(num_fl+num_int) // TypeError: can only concatenate str (not "int") to str

num_int = 123
num_str = "234"
print(num_int + int(num_str)) // works -> 357

num_int = 123
num_str = "apple"
print(num_int + int(num_str)) // ValueError: invalid literal for int() with base 10: 'apple'

## Numeric data type
print(type(5))
print(type(5.0))
print(type(5 + 3j))

## List
my_list = [1,2,3]
my_list1 = [1,2, 2,5, "apple"]

## Accessing Elememts in the List
print(my_list[1])

Even -ve index can also be used to access elements.
The last element is -1, before that one is -2, and so on.

## Tuple - () brackets and the values cannot be changed.

my_list = (1,2,3)
my_list1 = (1,2, 2,5, "apple")

print(type(my_list[1]))

## Delete variable
del my_list

## Variables
All these ways we can store the string in a valiable
my_string = 'apple'
my_string1 = "apple"
my_string2 = """apple"""
print(my_string)
print(my_string1)
print(my_string2)

## Accessing values

my_string = 'apple'
my_string[0]
my_string[-1]

#slicing
string = my_string[0:3]
print(string)

## cod
my_string = 'jvlcode'
#slicing from 4th to 6th char
string = my_string[3:-1]
print(string)

## string concat
str1 = "helo"
print(str1 + str1) // helohelo

str1 = "helo"
print(str1 * 3) // helohelohelo

## sets - Duplicates not allowed {}

my_set = {1,2,3}
print(my_set)

my_set.add(4)
my_set.add(4)

print(my_set)

my_set.update([ 4, 7]) # {1, 2, 3, 4, 7}
my_set.update([ 7, 4]) # {1, 2, 3, 4, 7}
print(my_set)
#update adds elements and sorts them in ascending order

my_set.update("barath");
print(my_set) # {1, 2, 3, 4, 'r', 7, 't', 'b', 'a', 'h'}

my_set.remove(4); # remove the value from the set

##unions
A = {1,2,3}
B = {2,3,4,5}

##interescrtion
print(A | B) # or A.union(B) or B.union(A) {1,2,3,4,5}
print(A & B) # or A.intersection(B) or B.intersection(A) {2,3}

##set difference
print(A - B) # {1}

##set symetric difference
print(A^B) # {1,4,5}


## Dictionaltymy_dict = {}

my_dict1 = {1: "apple", 2: "ball"}
my_dict2 = {"name": "john", "age": 23} # dict supports string key as well

print(my_dict2["age"])
my_dict2["age"] = 34

print(my_dict2)

my_dict2["gender"] = "M"
print(my_dict2)

del my_dict2["gender"]
print(my_dict2)

## Range

nums = range(1,10)
print(list(nums)) # [1, 2, 3, 4, 5, 6, 7, 8, 9]
print(tuple(nums)) # (1, 2, 3, 4, 5, 6, 7, 8, 9)
print(set(nums)) # {1, 2, 3, 4, 5, 6, 7, 8, 9}

print(dict.fromkeys(nums, 10)) # {1: 10, 2: 10, 3: 10, 4: 10, 5: 10, 6: 10, 7: 10, 8: 10, 9: 10}

nums1 = range(1,10,2)
print(list(nums1)) # [1, 3, 5, 7, 9]

nums2 = range(5, 0, -1)
print(list(nums2)) # [5, 4, 3, 2, 1]

## if

num = 1
if num == 1:
    print(True)
elif num == 2:
    print("Not possible")
else:
    print(False)

## while
num = 1
while num < 10:
    num+= 1
    print(num)
print("while ends")

## For loop
nums = [1,2,3,4,5,6,7,8,9,10]
for value in nums:
    print(value)
print("loop ends")

## Break
a = "barath"

for i in a:
    if i == "a":
        break
    print(i)

# b

## continue
a = "barath"

for i in a:
    if i == "a":
        continue
    print(i)

#brth

## Function

def print_lines():
    print("Line 1")

print_lines()
#Line 1


def print_lines(a,b):
    return (a+b)

print(print_lines(5,6))

#Factorial of a number
def fact(x):
    if x == 1:
        return 1
    else:
        return x * (fact(x - 1))


print(fact(5))

## Lambda function - for small funcion

square = lambda x: x+2
print(square(5))

## Modules - Same like node, to import modules in another files

#File1:

def add(a,b):
    return a+b

#File2
import try1
## Use File1 module to call its add function
a = try1.add(4, 5)
print(a)

There is no export in the python. Use the file name. 
Irrespective where the file is, using filename, imports can be made.

## importing - selective imports

from math import pi

## Reading file

f = open("text.txt")
f = open("C:/Python/apps/text.txt")

mode in open file.
"r" - read file
"w" - write file, if not exists, create one
"x" - open file for creation. if file already exits, it fails.
"a" - Open fir appending at the end of the file without tuncating it. Create a new file if not exists.
"t" - open in text mode
"b" - open in binary mode
"+" - Open a file for updating (Reading and writing)

f = open("text.txt") #eq to r or rt
f = open("test.txt", "w") #write in text mode
f = open("img.bmp", "r+b") #read and write in binary mode

f = open("test.txt", encoding = "utf-8")

f.close() #perform file operations

## write file
f= open("demofile.txt", "a")
f.write("Now the file has more content")
f.close()

## read file
f= open("demofile.txt", "r", encoding = "utf-8")
f.read(4) #read first 4 data

## Exception handling
import sys

randomList = ["a", 1,2]

for entry in randomList:
    try:
        print("The entry is ", entry)
        r = 1/int(entry)
        break
    except:
        print("oops", sys.exc_info()[0], "occured")
        print("Next entry")
        print()
print("The reciprocal of ", entry, "is", r )

#o/p:
"""
The entry is  a
oops <class 'ValueError'> occured
Next entry

The entry is  1
The reciprocal of  1 is 1.0
"""

## Directory operations
import os

os.getcwd() # Present working directory
os.chdir("D:\\Hello") # chaning the current dir to D:Hello
os.listdir() # list all sub  directories amd files in that path
os.mkdir() #create new directory
os.rename("test", "tasty") #rename test to tasty
os.remove("old.txt") # deleted old.txt file

## class
For better organizing of the functions, propeties

class MyClass:
    "This is my class"
    a =  10
    def func(self):
        print("Hello")

print(MyClass.a)
print(MyClass.func)
print(MyClass.__doc__)

10
<function MyClass.func at 0x00000280A5A4C860>
This is my class

## Object
class MyClass:
    "This is my class"
    a =  10
    def func(self):
        print("Hello")

obj1 = MyClass()
print(obj1.a)

## Constructors

class ComplexNumber:
    def __init__(self, r= 0, i = 0):
        self.real = r
        self.imag = i

    def getData(self):
        print("{0} + {1}j".format(self.real, self.imag))

c1 = ComplexNumber(2,3)
c1.getData()

#2 + 3j

## Inheritance
class Mammal:
    def displayMammalFeatures(self):
        print("Mamal is a warm blooded animal")
    
class Dog(Mammal):
    def displayDogFeatures(self):
        print("Dog has 4 legs")

d = Dog()
d.displayDogFeatures()
d.displayMammalFeatures()

#Dog has 4 legs
#Mamal is a warm blooded animal

