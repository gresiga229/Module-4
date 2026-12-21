# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
data = {"banana": "yellow", "apple": "red", "cherry": "crimson", "date": "brown"}

sorted_by_keys = dict(sorted(data.items()))
sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original Dictionary:", data)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```
## Sample Output
```
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'crimson', 'date': 'brown'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'crimson', 'date': 'brown'}
Sorted by Values: {'date': 'brown', 'cherry': 'crimson', 'apple': 'red', 'banana': 'yellow'}
```
<img width="1080" height="473" alt="image" src="https://github.com/user-attachments/assets/886cb098-926b-4eb2-b718-b83a1be369b4" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully and the output was verified.
