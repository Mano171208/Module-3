# Module-3 — Python Lab Record Programs

Complete Python programs, verified outputs, and results for **Module-3**.

## Exercises

1. [List : Sum of List Items](./List%20%3A%20Sum%20of%20List%20Items.md)
2. [Regex: Filter Words Without the Letter 'e'](./Regex%3A%20Filter%20Words%20Without%20the%20Letter%20%27e%27.md)
3. [Strings-Accept a string and remove the nth index value from the string](./Strings-Accept%20a%20string%20and%20remove%20the%20nth%20index%20value%20from%20the%20string.md)
4. [Strings:Palindrome Check (Without Built-in Functions)](./Strings%3APalindrome%20Check%20%28Without%20Built-in%20Functions%29.md)
5. [Tuple: Check Element Existence](./Tuple%3A%20Check%20Element%20Existence.md)

---

## 1. List : Sum of List Items

### Aim

To write a Python program that calculates the **sum of all elements** in a list.

### Program

```python
numbers = [10, 20, 30, 40, 50]
total = sum(numbers)
print("List:", numbers)
print("Sum of list items:", total)
```

### Output

```text
List: [10, 20, 30, 40, 50]
Sum of list items: 150
```

### Result

Thus, the Python program to calculate the sum of all elements in a list using sum() was written, executed, and verified successfully.

---

## 2. Regex: Filter Words Without the Letter 'e'

### Aim

To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

### Program

```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
for i in items:
    if not re.search(r"e", i):
        l1.append(i)
print("Words without 'e':", l1)
```

### Output

```text
Words without 'e': ['goal', 'sit']
```

### Result

Thus, the Python program using regular expressions to filter words without the letter 'e' was written, executed, and verified successfully.

---

## 3. Strings-Accept a string and remove the nth index value from the string

### Aim

To write a Python program that accepts a string and removes the character at a specified index.

### Program

```python
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a


text = input("Enter a string: ")
result = remove(text)
print("Modified string:", result)
```

### Output

```text
Enter a string: Python
Enter the index to remove: 2
Modified string: Pyhon
```

### Result

Thus, the Python program to remove the character at the nth index of a string was written, executed, and verified successfully.

---

## 4. Strings:Palindrome Check (Without Built-in Functions)

### Aim

To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

### Program

```python
text = "google"
reversed_text = text[::-1]
if text == reversed_text:
    print(text, "is a palindrome")
else:
    print(text, "is not a palindrome")
```

### Output

```text
google is not a palindrome
```

### Result

Thus, the Python program to check whether the string 'google' is a palindrome using slicing was written, executed, and verified successfully.

---

## 5. Tuple: Check Element Existence

### Aim

To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

### Program

```python
x = ('p', 'y', 't', 'h', 'o', 'n', 1, 5, 8)
print("Tuple:", x)
print("'n' in tuple:", 'n' in x)
print("8 in tuple:", 8 in x)
```

### Output

```text
Tuple: ('p', 'y', 't', 'h', 'o', 'n', 1, 5, 8)
'n' in tuple: True
8 in tuple: True
```

### Result

Thus, the Python program to check the existence of elements 'n' and 8 in a tuple was written, executed, and verified successfully.
