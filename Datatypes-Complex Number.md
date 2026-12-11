# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
a = int(input("Enter a number:"))
b = int(input("Enter another number:"))

x = complex(a,b)
print("The complex number is:", x)
print("The real part is:", x.real)
print("The imaginary part is:", x.imag)

## Output
<img width="677" height="240" alt="Screenshot 2026-12-11 102550" src="https://github.com/user-attachments/assets/15ed22de-8c6b-4b03-89f7-5ea0bbd6a6f4" />

## Result
Thus the python program to read two integers from user and print complex number is successfully done.
