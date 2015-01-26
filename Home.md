## Welcome to the CSCI7222-DeepLearning wiki!
Homework2: handwriting digits recognition

***
1.Some python tricks learned today:
* To generate a numpy array from a string, use `map` function:

```python
import numpy as np
    
s = ".0 .0 .0 .0 .0 .0 .0 .0 .0 .0 .0 .0 .0 .0 \n"
ss = map(float,s.split())
l = np.array(ss)
```