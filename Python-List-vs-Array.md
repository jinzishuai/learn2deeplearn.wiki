# List

Example initialization: 
```python
 a = [66.25, 333, 333, 1, 1234.5]
```

List operations: https://docs.python.org/3/tutorial/datastructures.html
* it is more flexible since it support operations such as `sort()`
* list can be   **heterogeneous** such as `ls=[1,"2",(3,4)]`

# Array
## Python Built-in Array = List
## The Array Class: Not Very Useful
https://docs.python.org/2/library/array.html
```python
import array
a = array.array('i', [1,2,3]) # i specifics integer array
```
It is not possible to have heterogeneous array such as `array.array('i', [1,2,3,"hello"])`.

## Numpy Array
```python
import numpy as np
a=np.array([1,2,3])
```

It is possible to have heterogenous numpy array like `a=np.array([1,2,3,"hello"])`, even unstructured one like `a=np.array([[1,2,3,"hello"],[11,12,"1:",14]])`.
### numpy.ndarray vs numpy.matrix

A matrix is a specialized 2-D array that retains its 2-D nature through operations. It has certain special operators, such as * (matrix multiplication) and ** (matrix power).

# Tuple
Creating a tuple is as simple as putting different comma-separated values. Optionally you can put these comma-separated values between parentheses also.
```python
>>> a=1,2,3,4
>>> b=(1,2,3,4)
>>> a==b
True
>>> a
(1, 2, 3, 4)
>>>
```
# Set

A set is an unordered collection with no duplicate elements.

```python
>>> basket = {'apple', 'orange', 'apple', 'pear', 'orange', 'banana'}
>>> basket
{'banana', 'apple', 'pear', 'orange'}
>>> basket[0]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'set' object does not support indexing
```