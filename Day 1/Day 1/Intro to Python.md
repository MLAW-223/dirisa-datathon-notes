# Intro to Python

## Variables

Variables are containers that can hold values that we can use later.

```python
name = "maloma"
age = 21
salary = 3000.0
isHappy = False

print(name)  # Prints: maloma

# You can also display by just calling the variable name
age  # This works in interactive mode

Data Types

Type	Size	Description
boolean	1 bit	Stores True/False
byte	1 byte	Stores -128 to 127
short	2 bytes	Stores -32,768 to 32,767
char	2 bytes	Stores a single character
int	4 bytes	Stores whole numbers
float	4 bytes	Stores decimal numbers
double	8 bytes	Stores larger decimal numbers
long	8 bytes	Stores very large whole numbers
python

# Checking Variable Data Types

type1 = type(name)
type2 = type(age)
type3 = type(salary)
type4 = type(isHappy)

print(type1)  # <class 'str'>
print(type2)  # <class 'int'>
print(type3)  # <class 'float'>
print(type4)  # <class 'bool'>

# Arithmetic Operations

addition = 5 + 5
subtraction = 5 - 5
multiplication = 5 * 5
division = 5 / 5
exponent = 5 ** 5
parentheses = (5 + 5) * 5

print(addition)      # 10
print(subtraction)   # 0
print(multiplication)# 25
print(division)      # 1.0
print(exponent)      # 3125
print(parentheses)   # 50

Comparison Operators

Symbol	Description

=	Assignment (stores a value)
==	Is equal to?
!=	Is not equal to?
>	Greater than
<	Less than
>=	Greater than or equal to
<=	Less than or equal to
and	Both conditions must be true
or	At least one condition is true
not	Negates a condition (opposite)
python
'
# Functions - A block of code designed to perform a specific task
def check_happiness():
    isHappy = False
    return isHappy

print(check_happiness())  # False

def change_name(name):
    new_name = name.upper()
    return new_name

print(change_name("young bull"))  # YOUNG BULL

# IF Statements
weather = "cold"

if weather == "cold":
    print("wear a jersey its " + weather)
else:
    print("wear jeans the weather is not " + weather)

# Advanced IF Statements (ELIF)
grade = 56

if grade >= 80:
    print("Grade: A")
elif grade >= 70:
    print("Grade: B")
elif grade >= 60:
    print("Grade: C")
elif grade >= 50:
    print("Grade: D")
else:
    print("Grade: F")

# While Loop
i = 10

while i > 0:
    print(i)
    i = i - 1
print("Blast off!")

# For Loops
for i in range(10, 0, -1):
    print(i)
print("Blast off!")

# Lists - A variable that can hold more than one value
opiumMembers = ["Playboi carti", "Ken Carson", "Destroy Lonely", "Homixide Gang"]

# Getting the length of the list
print(len(opiumMembers))  # 4

# Indexing - choosing a specific value based on position
print(opiumMembers[0])    # Playboi carti
print(opiumMembers[1])    # Ken Carson

# Slicing - showing specific values in the list
print(opiumMembers[:2])   # First two: ['Playboi carti', 'Ken Carson']
print(opiumMembers[-2:])  # Last two: ['Destroy Lonely', 'Homixide Gang']
