# Algorithm for QR Decomposition
## Aim:
To implement QR decomposition algorithm using the Gram-Schmidt method.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
1.	Intialize the matrix Q and u
2.	The vector u and e is given by

    ![eqn1](./ex4.jpg)

    ![eqn2](./ex6.jpg)

    ![eqn3](./ex3.jpg)

3.	Obtain the Q matrix   
    ![eqn4](./ex1.jpg)
4.	Construct the upper triangular matrix R
    ![eqn5](./ex2.jpg)



## Program:
### Gram-Schmidt Method
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np


def format_matrix(M):
    M=np.where(np.abs(M)<1e-12,0.0,M)
    return str(M)
     
def QR_Decomposition(A):
    n,m=A.shape
    A=A.astype(float)
    Q=np.zeros((n,m))
    R=np.zeros((m,m))
    for j in range(m):
        v=A[:, j].copy()
        for i in range(j):
            R[i,j]=np.dot(Q[:, i], A[:, j])
            v=v-R[i,j]*Q[:, i]
        R[j,j]=np.linalg.norm(v)
        Q[:,j]=v/R[j,j]
    print("The Q Matrix is")
    print("",format_matrix(Q))
    print("The R Matrix is")
    print("",format_matrix(R))
a=np.array(eval(input()))
QR_Decomposition(a)






```

## Output

<img width="1181" height="486" alt="Screenshot 2026-12-07 202257" src="https://github.com/user-attachments/assets/b05d0317-708a-4eff-a4ae-a2b51ed8ed44" />



## Result
Thus the QR decomposition algorithm using the Gram-Schmidt process is written and verified the result.
