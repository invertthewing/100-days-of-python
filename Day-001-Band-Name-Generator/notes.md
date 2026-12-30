# Day 001: Python Basics and Band Name Generator

## 1. Printing to the Console

The `print()` function displays information in the console.

Example:

```python
print("Hello World")
```

Output:
```text
Hello World
```

Anything inside quotation marks is treated as a string (text).

## 2. String Manipulation

String manipulation means working with and modifying strings.

### String Concatenation

String concatenation means joining two or more strings together.

The `+` operator joins strings.

Example:

```python
print("Hello" + "World")
```

Output:
```text
HelloWorld
```

To add a space between the words:

```python
print("Hello" + " " + "World")
```

Output:
```text
Hello World
```

### New Lines (\n)

The `\n` character creates a new line in a string.

Example:

```python
print("Hello\nWorld")
```

Output:
```text
Hello
World
```

Remember: `\n` is an escape sequence used to control how text is displayed.

## 3. Getting User Input

The `input()` function collects information entered by a user.

Example:

```python
name = input("What is your name? ")
print(name)
```

The question appears in the console, and the user's response is stored in the `name` variable.

Important: `input()` returns a string, even when the user enters a number.

## 4. Finding the Length of a String

The `len()` function counts the number of characters in a string.

Example:

```python
name = "Angela"
print(len(name))
```

Output:
```text
6
```

It counts letters, spaces and other characters.

## 5. Variables

A variable is a named reference used to store a value.

Example:

```python
name = "Angela"
age = 25
```

- `name` stores the string "Angela".
- `age` stores the number 25.
- `=` is the assignment operator. It assigns a value to a variable.

### Variable Naming Rules

1. Variable names cannot contain spaces.
2. They cannot begin with a number.
3. They can contain letters, numbers and underscores.
4. Python variable names are case-sensitive.
5. Use meaningful names that describe the stored value.

Example:

```python
user_name = "Angela"
```

## 6. Swapping Variables

Swapping variables means exchanging the values stored in two variables.

A temporary variable can hold one value while the other variable is reassigned.

Example:

```python
glass1 = "milk"
glass2 = "juice"

temp = glass1
glass1 = glass2
glass2 = temp

print(glass1)
print(glass2)
```

Output:
```text
juice
milk
```

Explanation:

1. `temp` temporarily stores the original value of `glass1`.
2. `glass1` receives the value of `glass2`.
3. `glass2` receives the original value stored in `temp`.

Remember: The temporary variable prevents the original value from being lost.

## 7. Common Python Errors

### SyntaxError

Occurs when Python cannot understand the structure or grammar of your code.

Example:

```python
print("Hello World"
```

The closing parenthesis is missing.

### NameError

Occurs when Python encounters a name that has not been defined.

Example:

```python
print(username)
```

If `username` was never defined, Python raises a NameError.

### IndentationError

Occurs when code has incorrect or inconsistent indentation.

Indentation refers to the spaces at the beginning of a line.

### Logic Error

Occurs when code runs but produces an incorrect result because the instructions or reasoning are wrong.

Example:

```python
length = 5
width = 3

area = length + width
```

The code runs, but the correct calculation for the area of a rectangle is multiplication, not addition.

## 8. Band Name Generator Project

### Concepts Used

- `print()` to display messages.
- `input()` to collect user responses.
- Variables to store user responses.
- String concatenation (`+`) to combine strings.
- `\n` to create new lines.

### How the Project Works

1. Displays a welcome message.
2. Asks the user which city they grew up in.
3. Asks for the name of their childhood pet.
4. Combines both responses to suggest a possible band name.

## 9. Quick Revision

| Python Concept | What It Does |
|---|---|
| `print()` | Displays information |
| `input()` | Collects user input |
| `len()` | Counts string characters |
| `\n` | Creates a new line |
| `+` | Joins strings |
| `=` | Assigns values |
| Variables | Store and reference values |

## 10. Personal Learning Reflection

Day 001 introduced the basic building blocks of Python.

I learned how to display information, collect user input, manipulate strings, create variables and identify common programming errors.

I also built my first Python project: the Band Name Generator.
