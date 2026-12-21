# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program

```python
def remove(text):
    n = int(input("Enter index: "))
    if n < 0 or n >= len(text):
        return "Index out of range"
    a = ""
    for i, char in enumerate(text):
        if i != n:
            a += char
    return a

text = input("Enter a word: ")
print(remove(text))
```

## Output

```text
Enter a word: science
Enter index: 2
scence
```

Additional test:

```text
Enter a word: abc
Enter index: 9
Index out of range
```

## Result

The zero-based position is skipped while copying the remaining characters.
