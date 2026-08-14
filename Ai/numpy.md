# NumPy — Advanced Interview Preparation

## 0. Interview Relevance & Question Mapping

**NumPy** is a fundamental Python library for **numerical computing, data analysis, scientific computing, ML, and DL**.

Common interview areas:

* NumPy vs Python Lists
* `ndarray`
* Dimensions, shape, size, dtype
* Vectorization
* Broadcasting
* Indexing and slicing
* Copy vs View
* Reshaping
* Aggregation
* Universal functions (ufuncs)
* Memory layout
* Axis
* Linear algebra
* Random number generation
* NumPy in ML pipelines

---

# 1. Precise Definition

**NumPy (Numerical Python)** is an open-source Python library that provides an efficient **N-dimensional homogeneous array object (`ndarray`)** along with mathematical, statistical, linear-algebra, and numerical operations optimized for high-performance computation.

Core object:

```python
numpy.ndarray
```

Example:

```python
import numpy as np

arr = np.array([10, 20, 30, 40])
```

---

# 2. Why Does NumPy Exist?

Python lists are flexible but inefficient for large-scale numerical computation.

### Python List

```python
a = [1, 2, 3, 4]
b = [5, 6, 7, 8]

# Cannot directly perform element-wise arithmetic
```

### NumPy Array

```python
a = np.array([1, 2, 3, 4])
b = np.array([5, 6, 7, 8])

print(a + b)
```

Output:

```text
[ 6  8 10 12]
```

NumPy provides:

* Efficient memory utilization
* Fast numerical operations
* Vectorization
* Broadcasting
* Multidimensional arrays
* Mathematical functions
* Linear algebra
* Statistical operations

---

# 3. Internal Working

A NumPy `ndarray` primarily contains:

```text
ndarray
 │
 ├── Data Buffer
 │      ↓
 │   Actual elements
 │
 ├── dtype
 │      ↓
 │   Data type
 │
 ├── shape
 │      ↓
 │   Dimensions
 │
 ├── strides
 │      ↓
 │   Memory navigation
 │
 └── flags
        ↓
     Memory/layout information
```

Unlike a Python list:

```text
Python List
 ├── pointer → Python Integer
 ├── pointer → Python Integer
 ├── pointer → Python Integer
 └── pointer → Python Integer
```

NumPy generally stores homogeneous values in a **contiguous or strided memory buffer**, reducing Python-object overhead.

---

# 4. Core Components

## 4.1 ndarray

The central data structure.

```python
arr = np.array([1, 2, 3])
```

---

## 4.2 dtype

Defines the data type of array elements.

```python
arr = np.array([1, 2, 3], dtype=np.int32)

print(arr.dtype)
```

Example:

```text
int32
```

Common dtypes:

```text
int8
int16
int32
int64
float32
float64
bool
complex64
complex128
```

---

## 4.3 shape

Returns dimensions of the array.

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

print(arr.shape)
```

Output:

```text
(2, 3)
```

Meaning:

```text
2 rows
3 columns
```

---

## 4.4 ndim

Number of dimensions.

```python
arr.ndim
```

For:

```python
np.array([
    [1, 2],
    [3, 4]
])
```

Result:

```text
2
```

---

## 4.5 size

Total number of elements.

```python
arr.size
```

For a `(2, 3)` array:

```text
6
```

---

## 5. Creating NumPy Arrays

### `np.array()`

```python
arr = np.array([1, 2, 3])
```

### `np.zeros()`

```python
np.zeros((2, 3))
```

### `np.ones()`

```python
np.ones((2, 3))
```

### `np.full()`

```python
np.full((2, 3), 7)
```

### `np.arange()`

```python
np.arange(0, 10, 2)
```

Output:

```text
[0 2 4 6 8]
```

### `np.linspace()`

```python
np.linspace(0, 1, 5)
```

Output:

```text
[0.   0.25 0.5  0.75 1.  ]
```

### Identity Matrix

```python
np.eye(3)
```

---

# 6. Indexing and Slicing

```python
arr = np.array([10, 20, 30, 40, 50])
```

### Index

```python
arr[0]
```

```text
10
```

### Slice

```python
arr[1:4]
```

```text
[20 30 40]
```

### 2D Array

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

Access:

```python
arr[0, 1]
```

Output:

```text
2
```

---

# 7. Vectorization

One of the most important NumPy concepts.

Instead of:

```python
result = []

for x in arr:
    result.append(x * 2)
```

Use:

```python
result = arr * 2
```

This is called **vectorized computation**.

Conceptually:

```text
Python Loop
     ↓
Iteration in Python
     ↓
Python-level overhead
```

versus:

```text
NumPy Vectorization
        ↓
Array operation
        ↓
Optimized low-level implementation
        ↓
Fast computation
```

---

# 8. Broadcasting

**Broadcasting** allows NumPy to perform arithmetic between arrays of compatible but different shapes.

Example:

```python
a = np.array([1, 2, 3])
b = 10

print(a + b)
```

Output:

```text
[11 12 13]
```

Conceptually:

```text
[1 2 3]
   +
[10 10 10]
   =
[11 12 13]
```

### 2D Example

```python
A = np.array([
    [1, 2, 3],
    [4, 5, 6]
])

B = np.array([10, 20, 30])

A + B
```

Result:

```text
[11 22 33]
[14 25 36]
```

### Broadcasting Rule

Dimensions are compatible when:

1. They are equal, or
2. One dimension is `1`, or
3. One dimension is missing.

---

# 9. Axis

`axis` determines the direction along which an operation is performed.

Given:

```python
arr = np.array([
    [1, 2, 3],
    [4, 5, 6]
])
```

### `axis=0`

Operate vertically/down the rows:

```python
np.sum(arr, axis=0)
```

Result:

```text
[5 7 9]
```

### `axis=1`

Operate horizontally/across columns:

```python
np.sum(arr, axis=1)
```

Result:

```text
[ 6 15]
```

Mental model:

```text
axis=0 → collapse rows
axis=1 → collapse columns
```

---

# 10. Reshaping

```python
arr = np.array([1, 2, 3, 4, 5, 6])

arr.reshape(2, 3)
```

Result:

```text
[
 [1, 2, 3],
 [4, 5, 6]
]
```

Important:

```text
6 elements → 2 × 3
```

Total element count must remain the same.

---

# 11. Copy vs View

This is a **frequent interview question**.

### View

A view shares the underlying data.

```python
a = np.array([1, 2, 3])

b = a[1:]

b[0] = 100

print(a)
```

Possible result:

```text
[1 100 3]
```

Because `b` references the same underlying memory.

### Copy

```python
b = a[1:].copy()
```

Now modifying `b` does not modify `a`.

### Interview Answer

> A **view** provides another way to access the same underlying data, whereas a **copy** creates an independent data buffer.

---

# 12. Mathematical Operations

```python
arr = np.array([1, 2, 3, 4])
```

```python
np.sum(arr)
np.mean(arr)
np.median(arr)
np.min(arr)
np.max(arr)
np.std(arr)
np.var(arr)
```

Example:

```python
np.mean(arr)
```

Output:

```text
2.5
```

---

# 13. Universal Functions — ufunc

NumPy provides **universal functions (ufuncs)** that operate element-wise on arrays.

Examples:

```python
np.sqrt(arr)
np.exp(arr)
np.sin(arr)
np.cos(arr)
np.log(arr)
```

Example:

```python
arr = np.array([1, 4, 9])

np.sqrt(arr)
```

Result:

```text
[1. 2. 3.]
```

---

# 14. Boolean Masking

Extremely important for **data analysis and ML**.

```python
arr = np.array([10, 20, 30, 40, 50])

arr[arr > 25]
```

Output:

```text
[30 40 50]
```

Conceptually:

```text
arr > 25

[False False True True True]
```

NumPy then selects elements where the mask is `True`.

---

# 15. Sorting

```python
arr = np.array([5, 2, 8, 1, 3])

np.sort(arr)
```

Output:

```text
[1 2 3 5 8]
```

For indices:

```python
np.argsort(arr)
```

---

# 16. Concatenation

```python
a = np.array([1, 2])
b = np.array([3, 4])

np.concatenate([a, b])
```

Output:

```text
[1 2 3 4]
```

Other operations:

```python
np.vstack()
np.hstack()
np.stack()
```

---

# 17. Linear Algebra

NumPy provides:

```python
np.dot()
np.matmul()
np.linalg.inv()
np.linalg.det()
np.linalg.eig()
np.linalg.solve()
```

Matrix multiplication:

```python
A = np.array([
    [1, 2],
    [3, 4]
])

B = np.array([
    [5, 6],
    [7, 8]
])

C = A @ B
```

`@` is the matrix multiplication operator.

---

# 18. Random Numbers

Modern NumPy code should generally use a `Generator`.

```python
rng = np.random.default_rng()

arr = rng.random(5)
```

Random integers:

```python
rng.integers(1, 10, size=5)
```

Normal distribution:

```python
rng.normal(0, 1, size=5)
```

---

# 19. NumPy vs Python List

| Feature                     | Python List          | NumPy Array         |
| --------------------------- | -------------------- | ------------------- |
| Data type                   | Can be heterogeneous | Usually homogeneous |
| Numerical computation       | Slower               | Faster              |
| Vectorization               | No                   | Yes                 |
| Broadcasting                | No                   | Yes                 |
| Multidimensional operations | Limited              | Native              |
| Memory efficiency           | Lower                | Generally higher    |
| Mathematical operations     | Limited              | Extensive           |
| ML/Data Science             | Less suitable        | Fundamental         |

---

# 20. NumPy vs Pandas

### NumPy

Primarily works with:

```text
Numerical arrays
Matrices
Mathematical operations
Linear algebra
```

### Pandas

Primarily works with:

```text
DataFrame
Series
Tabular data
Missing values
Data cleaning
Data manipulation
```

Relationship:

```text
Python
   │
   ├── NumPy
   │      ↓
   │   Numerical computation
   │
   └── Pandas
          ↓
       Tabular data
          ↓
       Uses NumPy internally
```

---

# 21. NumPy in Machine Learning

Typical ML pipeline:

```text
Raw Data
   ↓
Pandas
   ↓
Data Cleaning
   ↓
NumPy Arrays
   ↓
Feature Engineering
   ↓
Scaling / Transformation
   ↓
Machine Learning Model
   ↓
Prediction
```

NumPy is heavily involved in:

* Feature matrices
* Numerical transformations
* Matrix multiplication
* Statistical operations
* Vector operations
* ML preprocessing
* Tensor-like numerical operations

---

# 22. Practical Example

```python
import numpy as np

marks = np.array([
    [80, 75, 90],
    [60, 70, 65],
    [90, 95, 92]
])

print("Shape:", marks.shape)
print("Average:", np.mean(marks, axis=1))
print("Subject Average:", np.mean(marks, axis=0))
print("Highest:", np.max(marks))
print("Lowest:", np.min(marks))
```

This demonstrates:

```text
ndarray
shape
axis
mean
max
min
```

---

# 23. Performance Concept

Why is NumPy faster than normal Python loops?

```text
Python Loop
    ↓
Python interpreter
    ↓
Repeated operations
    ↓
Python object overhead
```

NumPy:

```text
NumPy operation
      ↓
Vectorized implementation
      ↓
Compiled low-level code
      ↓
Efficient memory access
      ↓
Better performance
```

However, **NumPy is not automatically faster for every operation**. For very small arrays or operations that require complex Python-level logic, the overhead of creating/manipulating NumPy arrays can dominate.

---

# 24. Interview Questions & Answers

### Q1. What is NumPy?

**Answer:**
NumPy is a Python numerical-computing library centered around the multidimensional `ndarray` and optimized mathematical operations.

### Q2. What is `ndarray`?

**Answer:**
`ndarray` is NumPy's multidimensional homogeneous array data structure.

### Q3. Why is NumPy faster than Python lists?

**Answer:**
NumPy uses compact typed memory layouts and vectorized operations implemented largely in optimized compiled code, reducing Python interpreter and object-management overhead.

### Q4. What is broadcasting?

**Answer:**
Broadcasting is NumPy's mechanism for performing element-wise operations on arrays with compatible but different shapes.

### Q5. What is vectorization?

**Answer:**
Vectorization means expressing operations on entire arrays rather than explicitly iterating over individual elements in Python.

### Q6. Difference between `reshape()` and `resize()`?

**Answer:**

`reshape()` changes the shape representation while preserving the number of elements.

```python
arr.reshape(2, 3)
```

`resize()` can change the total size of the array and may add or remove elements.

### Q7. Difference between `axis=0` and `axis=1`?

**Answer:**

For a 2D array:

```text
axis=0 → operation down rows → produces one result per column
axis=1 → operation across columns → produces one result per row
```

### Q8. What is a NumPy view?

**Answer:**
A view is an array representation that accesses the underlying data without necessarily creating a new data buffer.

### Q9. What is `dtype`?

**Answer:**
`dtype` specifies the type and representation of elements stored in a NumPy array.

### Q10. What is the difference between `*` and `@`?

```python
A * B
```

performs **element-wise multiplication**.

```python
A @ B
```

performs **matrix multiplication**.

---

# 25. Advanced Interview Topics

For an **ML/Data Science/AI interview**, go beyond basic NumPy and study:

```text
NumPy
 │
 ├── ndarray internals
 │
 ├── dtype system
 │
 ├── shape / ndim / size
 │
 ├── strides
 │
 ├── contiguous memory
 │
 ├── C-order vs Fortran-order
 │
 ├── Broadcasting
 │
 ├── Vectorization
 │
 ├── Views vs Copies
 │
 ├── Advanced indexing
 │
 ├── Boolean masking
 │
 ├── Fancy indexing
 │
 ├── ufunc
 │
 ├── Reduction operations
 │
 ├── Axis semantics
 │
 ├── Linear algebra
 │
 ├── Random Generator
 │
 ├── Memory optimization
 │
 └── Performance optimization
```

**Most important interview concepts:** `ndarray → shape → axis → broadcasting → vectorization → indexing → view/copy → dtype → strides → memory layout`.
