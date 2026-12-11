# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner


## Algorithm:
1. Start the program.
2. Environment & Library Setup:
   - Import the `os` module and set `os.environ["OPENBLAS_NUM_THREADS"] = "1"` to restrict OpenBLAS to a single CPU thread.
   - Import `numpy` as `np` for matrix/vector creation and `sys` for exiting the program safely on invalid division.
3. Initialize Variables & Read Augmented Matrix:
   - Read the number of unknowns `n` as an integer using `int(input())`.
   - Create an $n \times (n+1)$ zero-initialized augmented matrix `a` (`np.zeros((n, n+1))`) and a 1D solution array `x` of size `n` (`np.zeros(n)`).
   - Use nested loops (`i` from `0` to `n-1`, `j` from `0` to `n`) to read each coefficient and constant term as a floating-point number into `a[i][j]`.
4. Forward Elimination (Convert to Upper Triangular Form):
   - Iterate `i` from `0` to `n-1`:
     - Zero-Pivot Check: If the diagonal pivot element `a[i][i] == 0.0`, terminate execution immediately using `sys.exit('Divide by zero detected!')`.
     - For each row `j` below the pivot (`i+1` to `n-1`):
       - Calculate the elimination multiplier `ratio = a[j][i] / a[i][i]`.
       - Update every element `k` across row `j` (`0` to `n`) using `a[j][k] = a[j][k] - ratio * a[i][k]` to zero out all entries below the main diagonal.
5. Back Substitution (Solve for Unknowns):
   - Compute the last variable directly: `x[n-1] = a[n-1][n] / a[n-1][n-1]`.
   - Iterate backward `i` from `n-2` down to `0`:
     - Initialize `x[i] = a[i][n]`.
     - For each already-solved variable `j` from `i+1` to `n-1`, subtract its contribution: `x[i] = x[i] - a[i][j] * x[j]`.
     - Divide by the diagonal coefficient to isolate the unknown: `x[i] = x[i] / a[i][i]`.
6. Display the Solution:
   - Loop `i` from `0` to `n-1` and print each unknown formatted to two decimal places (`X0 = ..., X1 = ...`).
7. Stop the program.

## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: Monika V
Register Number: 212225100028 
*/
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
import sys
n=int(input())
a=np.zeros((n,n+1))
x=np.zeros(n)
for i in range(n):
    for j in range(n+1):
        a[i][j]=float(input())
for i in range(n):
    if a[i][i]==0.0:
        sys.exit('Divide by zero detected!')
    for j in range(i+1,n):
        ratio=a[j][i]/a[i][i]
        for k in range(n+1):
            a[j][k]=a[j][k]-ratio * a[i][k]
x[n-1]=a[n-1][n]/a[n-1][n-1]
for i in range(n-2,-1,-1):
    x[i]=a[i][n]
    for j in range(i+1,n):
        x[i]=x[i]-a[i][j]*x[j]
    x[i]=x[i]/a[i][i]
for i in range(n):
    print('X'+str(i)+' = %0.2f'%(x[i]), end=' ')
```

## Output:
<img width="1150" height="704" alt="image" src="https://github.com/user-attachments/assets/4130160d-849c-4eec-84db-3471b6983182" />


## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

