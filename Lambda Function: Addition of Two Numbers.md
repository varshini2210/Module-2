# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
```python
# 1. Get two integer inputs from the user

a = int(input("Enter the first integer: "))

b = int(input("Enter the second integer: "))

# 2. Define a lambda function f that returns a + b

f = lambda a, b: a + b

# 3. Call the function with the user inputs and print the result

print(f(a, b))
```
## Output
```text
Enter the first integer: 6

Enter the second integer: 11

17
```
## Result
Successfully wrote a Python program that defines a **lamda function** and take two arguements `a` and `b`, and returns their sum.
