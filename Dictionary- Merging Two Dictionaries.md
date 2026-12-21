## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"c": 30, "d": 4, "e": 5}


def merge():
    merged = {**dict1, **dict2}
    return merged


print("Dictionary 1:", dict1)
print("Dictionary 2:", dict2)
print("Merged Dictionary:", merge())
```
## Output
```
Dictionary 1: {'a': 1, 'b': 2, 'c': 3}
Dictionary 2: {'c': 30, 'd': 4, 'e': 5}
Merged Dictionary: {'a': 1, 'b': 2, 'c': 30, 'd': 4, 'e': 5}
```
<img width="967" height="601" alt="image" src="https://github.com/user-attachments/assets/7d3cf600-3290-470f-9915-c9feeb52d3ce" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator was executed successfully and the output was verified.
