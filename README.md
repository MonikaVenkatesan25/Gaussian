# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner


## Algorithm:
1. Start the algorithm.
2. Import `os`, set `os.environ["OPENBLAS_NUM_THREADS"] = "1"`, and import `numpy` as `np` and `sys`.
3. Read the number of unknowns `n` as an integer and initialize `a = np.zeros((n, n + 1))` and `x = np.zeros(n)`.
4. Read the `n × (n + 1)` augmented matrix entries as floats using nested loops (`i` from `0` to `n - 1`, `j` from `0` to `n`).
5. For each pivot row `i` from `0` to `n - 1`, check if `a[i][i] == 0.0` and exit with `'Divide by zero detected!'` if true.
6. For each row `j` below `i` (`i + 1` to `n - 1`), compute `ratio = a[j][i] / a[i][i]` and update `a[j][k] = a[j][k] - ratio * a[i][k]` for `k` from `0` to `n`.
7. Compute the last unknown directly: `x[n - 1] = a[n - 1][n] / a[n - 1][n - 1]`.
8. Perform back substitution for `i` from `n - 2` down to `0` by subtracting `a[i][j] * x[j]` (`j` from `i + 1` to `n - 1`) from `a[i][n]` and dividing by `a[i][i]`.
9. Print each solved variable `Xi` formatted to two decimal places (`%0.2f`).
10. Stop the algorithm.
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

