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
```
num = int(input())

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if num == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="141" height="57" alt="image" src="https://github.com/user-attachments/assets/54f25f61-410f-4703-8007-f3a18c1c16b3" /><br>



<img width="175" height="63" alt="image" src="https://github.com/user-attachments/assets/709aad47-8a1c-4a01-89ac-4071296ce810" />


## Result

Thus, the Python program to check whether a given number is a palindrome using a while loop was executed successfully.
