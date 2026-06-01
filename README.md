# Norm of a matrix

NAME: KIRUTHIKA N

REGISTRATION NUMBER: 212224230127

## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
  1. Get the input matrix using np.array()   
  2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:

# 1-Norm of a Matrix

```
'''
Program to find 2-norm of a matrix. 
Developed by: KIRUTHIKA N
RegisterNumber: 212224230127
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,1)
norm_of_matrix= "{:2f}".format(ans)
print(norm_of_matrix)
```


# 2-Norm of a Matrix
```'''
Program to find 2-norm of a matrix.
Developed by: KIRUTHIKA N
RegisterNumber: 212224230127
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,2)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)
```


# Infinity Norm of a Matrix
```'''
Program to find 2-norm of a matrix.
Developed by: KIRUTHIKA N
RegisterNumber: 212224230127
''' 
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
 
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,ord=np.inf)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)
```

## Output:
### 1-Norm of a Matrix
<img width="1229" height="344" alt="7 1" src="https://github.com/user-attachments/assets/7d223092-2e95-41e3-abb3-92c92f93dad3" />

### 2-Norm of a Matrix
<img width="1230" height="389" alt="7 2" src="https://github.com/user-attachments/assets/a043f70a-a920-4af2-a60d-4e514f9e7116" />


### Infinity Norm of a Matrix
<img width="1242" height="342" alt="7 3" src="https://github.com/user-attachments/assets/5ceb1cb9-2a3c-4f0b-8642-3545595b94e1" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
 
