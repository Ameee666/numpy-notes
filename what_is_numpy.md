# a library called numpy
## core: object ndarray
### 1.fixed size at creation, changing a array will create a new one and delete the original one
### 2.elements in a ndarray are required to be of the same data type, thus will be the same size in memory.
    EXCEPTION: one ndarray can have a array of objects which allow for arrays of different sized elements.
    Example: arr = np.array([1, "hello", [1,2,3], {"a":1}], dtype=object) cost: it is not so fast as C
### 3.Numpy arrays facilitate advanced mathematical and other types of operations on large numbers of data
### 4. it is used increasingly widely
## why is numpy fast
### vectorization describes the absense of explict looping, indexing,etc. these things is done behind the scene by optimized C code
### broadcasting  describes the implicit element-by-element behavior of operations. Moreover, it allows scalar and array to compute, or even two arrays in different sizes
## who else
### numpy supports function coding and oop coding