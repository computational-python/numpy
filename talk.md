# Scientific libraries

---

layout: false

## What can you do with Python libraries

*Nobel Prize in economics was awarded to a Python convert*

<img height=200 src="https://qz.com/cdn-cgi/image/width=1920,quality=85,format=auto/https://assets.qz.com/media/8e8c31276a9297e12885d43e7a903441.jpg">


https://qz.com/1417145/economics-nobel-laureate-paul-romer-is-a-python-programming-convert/


*Instead of using Mathematica, Romer discovered that he could use a Jupyter
notebook for sharing his research. <mark>Jupyter notebooks</mark> are web
applications that allow programmers and researchers to share documents that
include code, charts, equations, and data. Jupyter notebooks allow for code
written in dozens of programming languages. For his research, Romer used
<mark>Python—the most popular language for data science and statistics.</mark>*

---

*Take a picture of a black hole*

<img height=200 src="https://content.cld.iop.org/journals/2041-8205/875/1/L4/revision4/apjlab0e85f15_lr.jpg">


https://doi.org/10.3847/2041-8213/ab0e85



*Software: DiFX (Deller et al. 2011), CALC, PolConvert (Martí-Vidal et al.  2016), HOPS (Whitney et al. 2004), CASA (McMullin et al. 2007), AIPS (Greisen 2003), ParselTongue (Kettenis et al. 2006), GNU Parallel (Tange 2011), GILDAS, eht-imaging (Chael et al. 2016, 2018), <mark>Numpy</mark> (van der Walt et al.  2011), <mark>Scipy</mark> (Jones et al. 2001), <mark>Pandas</mark> (McKinney 2010), Astropy (The Astropy Collaboration et al. 2013, 2018), <mark>Jupyter</mark> (Kluyver et al. 2016), <mark>Matplotlib</mark> (Hunter 2007).*


---

## What is a library?

* A file
* A directory
* Builtin
* Standard library (requires import)
* External libraries (requires install)

---

## Builtins


~~~
>>> dir(__builtins__) #doctest: +SKIP
[
...
 'abs', 'all', 'a
ny', 'ascii', 'bin', 'bool', 'bytearray', 'bytes', 'callable', 'chr', 'classmetho
d', 'compile', 'complex', 'copyright', 'credits', 'delattr', 'dict', 'dir', 'divm
od', 'enumerate', 'eval', 'exec', 'exit', 'filter', 'float', 'format', 'frozenset
', 'getattr', 'globals', 'hasattr', 'hash', 'help', 'hex', 'id', 'input', 'int', 
'isinstance', 'issubclass', 'iter', 'len', 'license', 'list', 'locals', 'map', 'm
ax', 'memoryview', 'min', 'next', 'object', 'oct', 'open', 'ord', 'pow', 'print',
 'property', 'quit', 'range', 'repr', 'reversed', 'round', 'set', 'setattr', 'sli
ce', 'sorted', 'staticmethod', 'str', 'sum', 'super', 'tuple', 'type', 'vars', 'z
ip']                            

~~~

---

## Standard library

Included in all distributions, but requires an import statement for access

~~~
>>> import math
>>> math.pi
3.141592653589793

~~~

https://docs.python.org/3/library/

<img height="200" src="https://m.media-amazon.com/images/I/517+o9DVBqL._AC_UL436_.jpg">
<img height="200" src="https://m.media-amazon.com/images/I/718xn9vrebL._AC_UL436_.jpg">
<img height="200" src="https://m.media-amazon.com/images/I/513mJHxeseL._AC_UL436_.jpg">
---

## External Python libraries

- NumPy: 'Numerical python', linear algebra, https://www.numpy.org/

- Pandas: High-level library for tabular data, https://pandas.pydata.org/

- Matplotlib: fundamental plotting module, https://matplotlib.org/


<!--
If ModuleNotFoundError, install first

import sys
!conda install --yes --prefix {sys.prefix} numpy (or pandas or matplotlib)

import pandas (or numpy or matplotlib.pyplot) as pd (or np or plt)

-->


---

## Are you a math genius?

<img height=300 src="img/mathgenius.jpg" >

* First three rows a linear system of equations
* Identify the coefficient matrix and right-hand side
* Last line represents an expression of the solutions

$$
\begin{pmatrix}
3 &0 &0 \\\
1 &8 &0 \\\
0 &4 &-2
\end{pmatrix}
\begin{pmatrix}
a\\\ b \\\ c
\end{pmatrix}
=
\begin{pmatrix}
30\\\ 18 \\\ 2
\end{pmatrix}
$$
$$
a + 3b + c = ?
$$


---

### Linear Algebra in Python: NumPy

* Libraries provided by ``numpy`` provide computational speeds close to compiled languages
* Generally written in C
* From a user perspective they are imported as any python module
* https://www.numpy.org

---

### Creating arrays

* one- and two-dimensional

~~~
>>> import numpy
>>> a = numpy.zeros(3)
>>> a  #doctest: +NORMALIZE_WHITESPACE 
array([0., 0., 0.])
>>> b = numpy.zeros((3, 3))
>>> b  #doctest: +NORMALIZE_WHITESPACE 
array([[0., 0., 0.],
       [0., 0., 0.],
       [0., 0., 0.]])

~~~

---

### Copying arrays

~~~
>>> x = numpy.zeros(2)
>>> y = x
>>> x[0] = 1
>>> x
array([1., 0.])
>>> y
array([1., 0.])

~~~
    
Note that assignment (like lists) here is by reference

~~~
>>> x is y
True

~~~

Numpy array copy method

~~~
>>> y = x.copy()
>>> x is y
False

~~~

---

### Filling arrays

``linspace`` returns an array with sequence data

~~~
>>> numpy.linspace(0,1,6) #doctest: +NORMALIZE_WHITESPACE 
array([0. , 0.2, 0.4, 0.6, 0.8, 1. ])

~~~

``arange`` is a similar function
~~~
>>> numpy.arange(0, 1, 0.2) #doctest: +NORMALIZE_WHITESPACE 
array([0. , 0.2, 0.4, 0.6, 0.8])

~~~


---

### Arrays from list objects

~~~
>>> la=[1., 2., 3.]
>>> a=numpy.array(la)
>>> a
array([1., 2., 3.])

~~~

~~~
>>> lb=[4., 5., 6.]
>>> ab=numpy.array([la,lb])
>>> ab
array([[1., 2., 3.],
       [4., 5., 6.]])

~~~

---

### Arrays from file data:

* Using `numpy.loadtxt`


~~~
#a.dat
1 2 3
4 5 6
~~~

<!--
>>> with open('a.dat', 'w') as adat:
...     n = adat.write('1 2 3\n4 5 6\n')

-->

~~~
>>> a = numpy.loadtxt('a.dat')
>>> a
array([[1., 2., 3.],
       [4., 5., 6.]])

~~~
If you have a text file with only numerical data
arranged as a matrix: all rows have the same number of elements

---

### Reshaping

by changing the shape attribute

~~~
>>> ab.shape
(2, 3)
>>> ab = ab.reshape((6,))
>>> ab.shape
(6,)

~~~

with the reshape method

~~~
>>> ba = ab.reshape((3, 2))
>>> ba
array([[1., 2.],
       [3., 4.],
       [5., 6.]])

~~~
---

### Views of same data

* ab and ba are different objects but represent different views  of the same data

~~~
>>> ab[0] = 0
>>> ab
array([0., 2., 3., 4., 5., 6.])
>>> ba
array([[0., 2.],
       [3., 4.],
       [5., 6.]])

~~~
---

### Array indexing and slicing

like lists

* ``a[2: 4]`` is an array slice with elements ``a[2]`` and ``a[3]``
* ``a[n: m]`` has size ``m-n``
* ``a[-1]`` is the last element of ``a``
* ``a[:]`` are all elements of ``a``

---

### Matrix operations

From mathematics:

<p>
\[C_{ij} = \sum_k A_{ik}B_{kj}\]
</p>


explicit looping (slow):

~~~
import time

import numpy

n = 256
a = numpy.ones((n, n))
b = numpy.ones((n, n))
c = numpy.zeros((n, n))
t1 = time.time()
for i in range(n):
    for j in range(n):
        for k in range(n):
            c[i, j] += a[i, k]*b[k, j]
t2 = time.time()
print("Loop timing", t2-t1)
~~~

---

* using numpy

~~~
import time

import numpy

n = 256
a = numpy.ones((n, n))
b = numpy.ones((n, n))
t1 = time.clock()
c = a @ b
t2 = time.clock()
print("dot timing", t2-t1)
~~~

`@` is a matrix multiplication operator, same as

~~~
c = numpy.dot(a, b)
~~~

---
## The Fortran version

~~~
    INTEGER, PARAMETER :: N = 256
    REAL*8, DIMENSION(N,N) :: A, B, C
    ! Timing
    INTEGER :: T1, T2, RATE
    ! Initialize
    A = 1.0
    B = 1.0
    !
    CALL SYSTEM_CLOCK(COUNT_RATE=RATE)
    CALL SYSTEM_CLOCK(COUNT=T1)
    C = MATMUL(A, B)
    CALL SYSTEM_CLOCK(COUNT=T2)
    PRINT '(A, F6.2)', 'MATMUL timing',  DBLE(T2-T1)/RATE
    END
~~~
---

### More vector operations

* Scalar multiplication ``a * 2`` 
* Scalar addition ``a + 2``
* Power (elementwise) ``a**2``

Note that for objects of ``ndarray`` type, multiplication means elementwise multplication and not matrix multiplication

---

### Vectorized elementary functions

~~~
>>> v = numpy.arange(0, 1, .2)
>>> v
array([0. , 0.2, 0.4, 0.6, 0.8])

~~~
--
~~~
>>> numpy.cos(v)
array([1.        , 0.98006658, 0.92106099, 0.82533561, 0.69670671])

~~~
--
~~~
>>> numpy.sqrt(v)
array([0.        , 0.4472136 , 0.63245553, 0.77459667, 0.89442719])

~~~
--
~~~
>>> numpy.log(v) #doctest: +ELLIPSIS
...
array([       -inf, -1.60943791, -0.91629073, -0.51082562, -0.22314355])

~~~

---

## More linear algebra

* Solve a linear  system of equations
$$Ax = b$$

--


~~~
    x = numpy.linalg.solve(A, b)

~~~

--

* Determinant of a matrix

$$det(A)$$

--


~~~
    x = numpy.linalg.det(A)

~~~

---


* Inverse of a matrix 
$$A^{-1}$$

--

~~~
    x = numpy.linalg.inverse(A)

~~~

--

*  Eigenvalues  of a matrix

$$Ax = x\lambda$$

--

~~~
    x, l = numpy.linalg.eig(A)

~~~

---

## References

* https://www.numpy.org
* https://www.scipy-lectures.org/intro/numpy/index.html
* Videos: https://pyvideo.org/search.html?q=numpy

---


## Matplotlib

- The standard 2D-plotting library in Python
- Production-quality graphs
- Interactive and non-interactive use
- Many output formats
- Flexible and customizable

---

## First example

### The absolute minimum  you need to know

* You have a set of points (x,y) on file `data.txt`

~~~
-3.141593 -0.000000
-3.013364 -0.127877
-2.885136 -0.253655
...
3.141593 0.000000
~~~
--

* How do you get to  this

<img src="img/sin.png" height="250" />

---

### Next

* Import the plotting library

~~~
>>> import matplotlib.pyplot as plt
>>> import numpy as np

~~~

--

* Load the data from file

~~~
>>> data = np.loadtxt('data.txt') # doctest: +SKIP 

~~~
--

* Call the `plot` function

~~~
>>> plt.plot(data[:, 0], data[:, 1]) # doctest: +SKIP 

~~~
--

* Show the result

~~~
>>> plt.show() # doctest: +SKIP 

~~~

---

### Next? 

#### Refinement

* Change color, linestyle, linewidth
--


* Change window size (ylim)
--


* Change xticks
--


* Set title
--


* Multi-line plots
--


* Legends

---

### In practice

How do you do when need a particlar type of figure?

* Go to the matplotlib gallery: https://matplotlib.org/gallery
* Try some exercises at https://scipy-lectures.github.io/intro/matplotlib/matplotlib.html#other-types-of-plots-examples-and-exercises
* See also: https://realpython.com/python-matplotlib-guide/


