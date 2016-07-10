# Key features of the language

* interpreted (speeds up development);
* object-oriented (full support with operators overloading);
* dynamic typing;
* built-in high-level data structures (tuples, lists, dictionaries and strings);
* extensive standard library and many free third party Python modules;
* Python is extensible: you can link Python programs to libraries that may only be available in binary form or you can link the Python interpreter into an application written in C and use it as an extension or command language for that application;
* available on all major platforms, installed by default (usually) on Unix systems.

# The Python Interpreter

### Unix
The Python interpreter is usually installed as `/usr/local/bin/python3.5`, but there are other possible places (depends on system`s configuration), `/usr/local/python` for example. 
Use `/usr/local/bin` in your Unix shell scripts to run Python interpreter.

### Windows
Usually installed into `C:\Python35`. 
To add this directory to your system path use the following command `set path=%path%;C:\python35`

Use `Control-D` or type `quit()` to close the interpreter.

The interpreter operates somewhat like the Unix shell: when called with standard input connected to a tty device, it reads and executes commands interactively; when called with a file name argument or with a file as standard input, it reads and executes a script from that file.

Examples:
```bash
python -c command [arg] ...
python -m module [arg] ...
```

## Argument Passing

When known to the interpreter, the script name and additional arguments thereafter are turned into a list of strings and assigned to the `argv` variable in the `sys` module. You can access this list by executing `import sys`. The length of the list is at least one; when no script and no arguments are given, `sys.argv[0]` is an empty string. When the script name is given as '-' (meaning standard input), `sys.argv[0]` is set to '-'. When `-c` command is used, `sys.argv[0]` is set to '-c'. When `-m` module is used, `sys.argv[0]` is set to the full name of the located module. Options found after -c command or -m module are not consumed by the Python interpreter’s option processing but left in `sys.argv` for the command or module to handle.

## Source Code Encoding
By default, Python source files are treated as encoded in UTF-8. In that encoding, characters of most languages in the world can be used simultaneously in string literals, identifiers and comments — although the standard library only uses ASCII characters for identifiers, a convention that any portable code should follow. To display all these characters properly, your editor must recognize that the file is UTF-8, and it must use a font that supports all the characters in the file.

It is also possible to specify a different encoding for source files. In order to do this, put one more special comment line right after the #! line to define the source file encoding:
```python
# -*- coding: encoding -*-
# -*- coding: utf-8 -*-
```

# Syntax Overview

* indention instead of parenthesis: Python uses spaces to distinguish code blocks vs `() or {}` in other languages
* `#` - single line comment

## Expressions

### Numbers

| Expression | Description | Example |
|:---:|---|:---:|
| `+ - *` | equivalent to mathematical operations | `(50 - 5*6) / 4` |
| `/` | `division` always returns a floating point number | `8 / 5` |
| `//` | `floor division` returns an integer result (discarding any fractional part) | `17 // 3 # == 5` |
| `%` |  calculates a remainder of division | `17 % 3 # == 2` |
| `**` | calculates `power` | `5 ** 2  # 5 squared` |
| `=` | used to `assign` a value to a variable | `height = 5 * 9` |
| `_` | available only in interactive mode of the interpreter and contains result of the last evaluated expression | `_ + 5`|

### Strings

| Expression | Description | Example |
|:---:|---|:---:|
| `''` or `""` | String declaration | `word = 'Python'` |
| `""" """` | multipleline String declaration | `print(""" your multipleline string """)` |
| `"""\ """` | new line characters are not included | `print("""\ your multipleline string without new line characters"""` |
| `+` | concatination of two Strings | `'un' + 'ium' # == 'unium'` |
| `*` | repeats String multiple times | `3 * 'un' # == 'ununun'` |
| `[]` | String indexing | `word[0]; word[-6]; word[4:]; word[-2:];` |
| \ | escape character | `'doesn\'t'  # use \' to escape the single quote...` |
| `\n \r \t` etc | special characters | `print('C:\some\name') # \n - new line` |
| `r''` |  raw strings (special characters are ignored) | `print(r'C:\some\name')` |
| `len()` | the built-in function `len()` returns the length of a string | `len(str)` |

## Control Flow Statements

### `if` statement
```python
x = int(input("Please enter an integer: "))
if x < 0:
    x = 0
    print('Negative changed to zero')
elseif x == 0:
    print('Zero')
elseif x == 1:
    print('Single')
else:
    print('More')
```

An `if ... elif ... elif ...` sequence is a substitute for the `switch` or `case` statements found in other languages.

### `while` loop

```python
a, b = 0, 1
while b < 10:
    print(b)
    a, b = b, a+b
```

### `for` loop

```python
# Measure some strings:
words = ['cat', 'window', 'defenestrate']
for w in words:
    print(w, len(w))
```
If you need to modify the sequence you are iterating over while inside the loop (for example to duplicate selected items), it is recommended that you first make a copy. Iterating over a sequence does not implicitly make a copy. The slice notation makes this especially convenient:
```python
for w in words[:]:  # Loop over a slice copy of the entire list.
    if len(w) > 6:
        words.insert(0, w)
```

#### The `range()` Function
`range()` generates arithmetic progressions
```python
for i in range(5):
    print(i)
"""
range(5, 10)
   5 through 9

range(0, 10, 3)
   0, 3, 6, 9

range(-10, -100, -30)
  -10, -40, -70

print(range(10))
  range(0, 10)

list(range(5))
  [0, 1, 2, 3, 4]
"""
a = ['Mary', 'had', 'a', 'little', 'lamb']
for i in range(len(a)):
    print(i, a[i])
```

### `break`, `continue` Statements and `else` Clauses on Loops
* `continue` statement continues with the next iteration of the loop
* `break` stops the execution of a loop
* loop’s `else` clause runs when no `break` occurs
```python
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            print(n, 'equals', x, '*', n//x)
            break
    else:
        # loop fell through without finding a factor
        print(n, 'is a prime number')
```

### `pass` Statements
The pass statement does nothing. It can be used when a statement is required syntactically but the program requires no action
```python
while True:
    pass  # Busy-wait for keyboard interrupt (Ctrl+C)

class MyEmptyClass:
    pass

def initlog(*args):
    pass   # Remember to implement this!
```

# Variables and Types

## Numbers
Python supports two types of numbers - integers and floating point numbers. (It also supports complex numbers as well as complex numbers.
The integer numbers (e.g. 2, 4, 20) have type `int`, the ones with a fractional part (e.g. 5.0, 1.6) have type `float`.

In addition to `int` and `float`, Python supports other types of numbers, such as `Decimal` and `Fraction`. Python also has built-in support for `complex numbers`, and uses the `j` or `J` suffix to indicate the imaginary part (e.g. `3+5j`).

```python
myint = 7

myfloat = 7.0
myfloat = float(7)

```

## Strings
Strings are defined either with a single quote or a double quotes.

Python strings cannot be changed — they are `immutable`. Therefore, assigning to an indexed position in the string results in an error.

```python
mystring = 'hello'
mystring = "hello"

mystring = "Don't worry about apostrophes"
```

# Data Structures

## Lists
Lists are a `mutable` type.

Lists can be written as a list of comma-separated values (items) between square brackets. Lists might contain items of different types, but usually the items all have the same type.

Like strings (and all other built-in sequence type), lists can be indexed and sliced.

```python
squares = [1, 4, 9, 16, 25]

squares[0]  # indexing returns the item
squares[-1]
squares[-3:]  # slicing returns a new list [9, 16, 25]
```

All slice operations return a new list containing the requested elements. This means that the following slice returns a new (shallow) copy of the list:
```python
squares[:] # [1, 4, 9, 16, 25]
```

Other operations:
```python
squares + [36, 49, 64, 81, 100] # == [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]

cubes = [1, 8]
cubes.append(216)  # add the cube of 6
cubes.append(7 ** 3)  # and the cube of 7

# clear the list by replacing all the elements with an empty list
letters[:] = []

letters = ['a', 'b', 'c', 'd']
len(letters) # == 4
```

## References

1. [The Python Tutorial](https://docs.python.org/3.5/tutorial/)
2. [The Python Standard Library](https://docs.python.org/3.5/library/index.html#library-index)
3. [The Python Language Reference](https://docs.python.org/3.5/reference/index.html#reference-index)