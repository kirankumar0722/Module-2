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

Add code Here

<img width="531" height="300" alt="Screenshot 2026-12-19 223214" src="https://github.com/user-attachments/assets/14d82d49-1725-4aee-8848-36f5db1412de" />


## Output
<img width="363" height="202" alt="Screenshot 2026-12-19 223226" src="https://github.com/user-attachments/assets/4a0194d2-f415-4469-890c-7b314f0c5d4c" />

## Result
Successfully wrote To write a Python program that checks whether a given number is a **palindrome** using loops.
