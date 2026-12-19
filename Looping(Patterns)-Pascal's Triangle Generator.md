# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```python

import math

# 2. Input the number of rows from the user

rows = int(input("Enter the number of rows: "))

# 3. Loop from 0 to the number of rows

for n in range(rows):

    # 4a. Print leading spaces to center-align the triangle
    
    print(" " * (rows - n - 1), end="")

    # 4b. Compute and print C(n, k) for each column in the row
    
    for k in range(n + 1):
    
        value = math.comb(n, k)
        
        print(value, end=" ")

    # 5. Move to the next line after each row
    
    print()
```
## Sample Output
```text
Enter the number of rows: 6
     1 
    1 1 
   1 2 1 
  1 3 3 1 
 1 4 6 4 1 
1 5 10 10 5 1 
```

## Result
Sucessfully wrote a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

