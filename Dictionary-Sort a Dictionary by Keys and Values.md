#  Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

##  Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

##  Algorithm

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

## Program
items = {
    "banana": "yellow",
    "apple": "red",
    "cherry": "red"
}

sorted_by_keys = dict(sorted(items.items()))
sorted_by_values = dict(sorted(items.items(), key=lambda item: item[1]))

print("Original dictionary:", items)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)

## Sample Output
<img width="858" height="218" alt="image" src="https://github.com/user-attachments/assets/c8940d0c-bfa6-41c1-b87b-40e35c5bb246" />

## Result
The program sorts the dictionary alphabetically by keys and then by values.
