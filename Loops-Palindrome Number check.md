## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```python
# 1. Get input from the user and assign it to num

num = int(input("Enter a number: "))

# 2. Assign the value of num to a temporary variable temp

temp = num

# 3. Initialize rev to 0

rev = 0

# 4. Use a while loop to reverse the digits

while temp > 0:

    rev = (10 * rev) + (temp % 10)
    
    temp = temp // 10

# 5. Compare rev with num

if rev == num:

    print(f"{num} is a palindrome.")
    
else:

    print(f"{num} is not a palindrome.")
```    
## Output
```text
Enter a number: 11

11 is a palindrome.
```
## Result
Successfully wrote  a Python program that checks whether the given number is a **palindrome** using loops.
