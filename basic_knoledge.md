# quick start
## what is array
### definition
a structure for storing and retrieving data
### strictions
1.all elements of an arrray must be the of the same data type\n2.once created, the size of the array cannot be changed\n3.shape must be "rectangular", not"jagged"
## array fundmentals
### index: ndarray's index begin with 0
### ndarray is mutable
### slice is allowed like original python sequence
### two or higher dimentional array can be achieved by nested python sequence
### note: axis
this is a term used to disambiguate between the dimensionality of an array and the dimensionality of the data represented by the array. 
for instance a=np.array([[1,2,3,4],[2,3,4,5],[1,2,3,4]]) describes four points in 4_di space but has 2 axes
Additionally, a[1,2] refers to 4 in the 2nd []
### a nice mental model
it's natural to describe an element in matrix by the row index first and the column index second.
when an array is with greater dims.To think of the column index as coming last and the row index as second to last.
LOYAL to array not tensor or matrix or scalar
## array attributes
### .ndim
a = np.array([[1,2,3,4],[5,6,7,8],[9,10,11,12]])
a.ndim = 2 (2 axes)
### .shape
a.shape = (3,4)
len(a.shape) = a.ndim
### .size
total numbers in an array is .size
a.size = 12
### array's elements are of the same data type .dtype is used 
a.dtype
dtype('int64') int for integer, float for float pointing
## how to create basic arrays np.zeros(), np.ones(), np.empty(), np.arange(), np.linspace()
### np.zeros()
np.zeros(2)
>>> array([0.,0.])
### np.ones()
np.ones(2)
>>> array([1.,1.])
### np.empty()
generate a array with random elements
np.empty(2)
>>> array([i dont know, i dont know])
### np.arange()
generate an array with a range of elements
np.arange(5)
>>> array([0, 1, 2, 3, 4])
np.arange(2,9,2)
>>> array([2, 4, 6, 8])
### np.linspace
np.linspace(0,10,number = 5)
>>> array([ 0. ,  2.5,  5. ,  7.5, 10. ])
### specifying dtype with dtype=
a = np.zeros(2, dtype = np.int64)
>>> array([0, 0])
## adding, removing, and sorting elements
we start with arr = np.array([2, 1, 5, 3, 7, 4, 6, 8])
### np.sort()
return a sorted copy of an array in ascending order
argsort an indirect sort along a specified axis
lexsort an indirect stable sort on multiple keys
searchsort find elements in a sorted array
partition a partial order
### np.concatenate
to concatenate two arrays
## how to reshape an array
arr.reshape() will give a new shape without changing the data. Remember to make sure that new array has the SAME NUMBER OF ELEMENTS as the original way
arr = np.array([0, 1, 2, 3, 4, 5])
arr.reshape(3, 2)
>>> arr
>>> array([[0, 1],[2, 3],[4, 5]])
In addition, there is 3 order ,with np.reshape(name, tuple, order=__)C:in C_like index order, F: using Fortran-like order,A: A means to read/write the elements in Fortran-like index order if a is Fortran contiguous in memory, C-like order otherwise.
To put it simply: C means row_major while F means Column_major
## np.newaxis and np.expand_dims
we start with arr = np.array([1, 2, 3, 4, 5, 6])
### np.newaxis
it belongs to index grammar
a2 = arr[np.newaxis,:]
arr[np.newaxis,:] is a new object but share memory with arr
a2.shape
>>> (1,6)
a3 = arr[:,np.newaxis]
a3.shape
>>>(6,1)
### np.expand_dims
b = np.expand_dims(a, axis=1)
b.shape
(6,1)
c = np.expand_dims(a, axis=0)
c.shape
(1,6)

