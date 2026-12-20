# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
n = "google"
def palin(a):
    if a == a[::-1]:
        print("palindrome")
    else:
        print("Not A palindrome")
palin(n)

```
## Output
<img width="1760" height="990" alt="image" src="https://github.com/user-attachments/assets/43856db2-abb1-4bb0-b0b0-78333cf7a148" />

## Result
Therefore the given string "google" is not a palindrome.
