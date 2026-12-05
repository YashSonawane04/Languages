# NumPy & Pandas Cheat Sheet

Reference built against the latest stable releases as of this writing: **NumPy 2.5.x** and **pandas 3.0.x**. Both libraries are backward-compatible for the core syntax below across recent 2.x/3.x versions, with callouts where recent versions changed defaults.

```bash
pip install numpy pandas
```

```python
import numpy as np
import pandas as pd
```

> **Pandas 3.0 note:** Copy-on-Write (CoW) is now the default behavior (chained assignment like `df[df.a > 0]['b'] = 1` no longer silently fails/works — it raises or is a no-op). PyArrow-backed string dtype (`str` / `"string[pyarrow]"`) is increasingly the default for text columns instead of `object`.

---

## Part 1 — NumPy

### 1.1 The Core Structure: `ndarray`

Everything in NumPy revolves around one class: **`numpy.ndarray`** — a fixed-type, N-dimensional, contiguous (usually) array.

| Attribute | Meaning | Example |
|-----------|---------|---------|
| `.shape` | Tuple of dimension sizes | `(3, 4)` |
| `.ndim` | Number of dimensions | `2` |
| `.size` | Total element count | `12` |
| `.dtype` | Data type of elements | `dtype('int64')` |
| `.itemsize` | Bytes per element | `8` |
| `.nbytes` | Total bytes (`size * itemsize`) | `96` |
| `.T` | Transposed view | — |
| `.flat` | 1D iterator over elements | — |

```python
a = np.array([[1, 2, 3], [4, 5, 6]])
a.shape     # (2, 3)
a.dtype     # dtype('int64')
a.ndim      # 2
```

### 1.2 Creating Arrays

| Function | Purpose | Example |
|----------|---------|---------|
| `np.array(obj)` | From list/tuple | `np.array([1, 2, 3])` |
| `np.zeros(shape)` | All zeros | `np.zeros((2, 3))` |
| `np.ones(shape)` | All ones | `np.ones((2, 3))` |
| `np.full(shape, val)` | Fill with value | `np.full((2, 2), 7)` |
| `np.empty(shape)` | Uninitialized (fast) | `np.empty((2, 2))` |
| `np.arange(start, stop, step)` | Like `range()` | `np.arange(0, 10, 2)` |
| `np.linspace(start, stop, n)` | `n` evenly spaced points | `np.linspace(0, 1, 5)` |
| `np.eye(n)` | Identity matrix | `np.eye(3)` |
| `np.identity(n)` | Identity matrix | `np.identity(3)` |
| `np.diag(v)` | Diagonal matrix / extract diagonal | `np.diag([1,2,3])` |
| `np.random.default_rng(seed)` | Modern RNG generator | see §1.9 |

```python
np.zeros((2, 3))          # 2x3 zeros
np.arange(0, 10, 2)        # [0 2 4 6 8]
np.linspace(0, 1, 5)        # [0. 0.25 0.5 0.75 1.]
```

### 1.3 Data Types (`dtype`)

| dtype | Description |
|-------|-------------|
| `int8`, `int16`, `int32`, `int64` | Signed integers |
| `uint8` ... `uint64` | Unsigned integers |
| `float16`, `float32`, `float64` | Floating point |
| `complex64`, `complex128` | Complex numbers |
| `bool_` | Boolean |
| `object_` | Arbitrary Python objects |
| `str_` / `unicode_` | Fixed-width strings |

```python
a = np.array([1, 2, 3], dtype=np.float32)
a = a.astype(np.int64)      # cast to another dtype
```

### 1.4 Indexing & Slicing

```python
a = np.arange(12).reshape(3, 4)

a[1, 2]          # single element -> row 1, col 2
a[1]              # entire row 1
a[:, 2]           # entire column 2
a[0:2, 1:3]       # sub-matrix (rows 0-1, cols 1-2)
a[::-1]            # reverse rows
a[a > 5]            # boolean mask -> 1D array of matches
a[[0, 2], [1, 3]]    # fancy indexing -> elements (0,1) and (2,3)
```

> **Key concept — Views vs. Copies:** Basic slicing (`a[1:3]`) returns a **view** (shares memory). Fancy/boolean indexing returns a **copy**. Use `.copy()` explicitly when you need an independent array.

### 1.5 Reshaping & Combining

| Function/Method | Purpose |
|------------------|---------|
| `a.reshape(shape)` | Change shape (view if possible) |
| `a.ravel()` | Flatten to 1D (view if possible) |
| `a.flatten()` | Flatten to 1D (always a copy) |
| `a.T` / `np.transpose(a)` | Transpose axes |
| `np.concatenate([a, b], axis=0)` | Join along existing axis |
| `np.stack([a, b], axis=0)` | Join along a new axis |
| `np.vstack([a, b])` | Stack row-wise |
| `np.hstack([a, b])` | Stack column-wise |
| `np.split(a, n)` | Split into `n` equal parts |
| `a.squeeze()` | Remove size-1 dimensions |
| `a[:, np.newaxis]` | Add a new axis |

```python
a = np.arange(6).reshape(2, 3)
a.reshape(3, 2)
np.vstack([a, a])      # stack vertically -> (4, 3)
a[:, np.newaxis].shape  # (2, 1, 3)
```

### 1.6 Vectorized Operations & Broadcasting

```python
a = np.array([1, 2, 3])
b = np.array([10, 20, 30])

a + b            # element-wise: [11 22 33]
a * 2             # scalar broadcast: [2 4 6]
a ** 2             # element-wise power
np.sqrt(a)          # universal function (ufunc)
a > 1                 # boolean array: [False True True]
```

**Broadcasting rule:** shapes align from the right; dimensions of size 1 are stretched to match.

```python
matrix = np.ones((3, 4))
row    = np.array([1, 2, 3, 4])
matrix + row       # row is broadcast to every row of matrix -> (3, 4)
```

### 1.7 Common Universal Functions (ufuncs)

| Category | Functions |
|----------|-----------|
| Arithmetic | `np.add`, `np.subtract`, `np.multiply`, `np.divide`, `np.mod`, `np.power` |
| Trigonometric | `np.sin`, `np.cos`, `np.tan`, `np.arcsin` |
| Exponential/Log | `np.exp`, `np.log`, `np.log2`, `np.log10` |
| Rounding | `np.round`, `np.floor`, `np.ceil`, `np.trunc` |
| Comparison | `np.equal`, `np.greater`, `np.isclose` |
| Aggregation | `np.sum`, `np.mean`, `np.std`, `np.var`, `np.min`, `np.max` |
| Logical | `np.all`, `np.any`, `np.logical_and`, `np.where` |

```python
np.where(a > 1, "big", "small")     # conditional element-wise choice
np.sum(a, axis=0)                    # sum down columns
np.mean(a, axis=1)                    # mean across rows
```

### 1.8 Aggregations & the `axis` Concept

```python
m = np.arange(6).reshape(2, 3)
#  [[0, 1, 2],
#   [3, 4, 5]]

m.sum()          # 15   (all elements)
m.sum(axis=0)     # [3 5 7]   -> collapse rows, keep columns
m.sum(axis=1)      # [3 12]    -> collapse columns, keep rows
m.max(axis=0)       # column-wise max
m.argmax()            # index of max in flattened array
m.cumsum()             # running total
```

| Method | Description |
|--------|-------------|
| `.sum()` / `.mean()` | Total / average |
| `.std()` / `.var()` | Std deviation / variance |
| `.min()` / `.max()` | Extremes |
| `.argmin()` / `.argmax()` | Index of extremes |
| `.cumsum()` / `.cumprod()` | Running total / product |
| `.sort()` | In-place sort |
| `np.argsort(a)` | Indices that would sort array |
| `np.unique(a)` | Sorted unique elements |

### 1.9 Random Module (Modern API)

```python
rng = np.random.default_rng(seed=42)   # preferred generator (NumPy >= 1.17)

rng.random((2, 3))          # uniform floats in [0, 1)
rng.integers(0, 10, size=5)   # random ints
rng.normal(0, 1, size=1000)    # normal distribution
rng.choice([1, 2, 3], size=2, replace=False)
rng.shuffle(a)                    # in-place shuffle
```

### 1.10 Linear Algebra (`np.linalg`)

| Function | Purpose |
|----------|---------|
| `np.dot(a, b)` / `a @ b` | Matrix/dot product |
| `np.linalg.inv(a)` | Matrix inverse |
| `np.linalg.det(a)` | Determinant |
| `np.linalg.eig(a)` | Eigenvalues/eigenvectors |
| `np.linalg.solve(a, b)` | Solve `ax = b` |
| `np.linalg.norm(a)` | Vector/matrix norm |
| `np.linalg.svd(a)` | Singular value decomposition |

```python
A = np.array([[1, 2], [3, 4]])
b = np.array([5, 6])
x = np.linalg.solve(A, b)      # solves Ax = b
```

### 1.11 Structured & Masked Arrays

```python
# Structured array — rows with named, typed fields (like a lightweight table)
dt = np.dtype([("name", "U10"), ("age", "i4")])
people = np.array([("Alice", 30), ("Bob", 25)], dtype=dt)
people["age"]              # array([30, 25])

# Masked array — hides/ignores certain values (e.g., missing data)
ma = np.ma.masked_array([1, 2, -999, 4], mask=[0, 0, 1, 0])
ma.mean()                    # ignores masked -999
```

### 1.12 NumPy Concepts Summary

| Concept | Meaning |
|---------|---------|
| **Vectorization** | Operating on whole arrays instead of Python loops → much faster |
| **Broadcasting** | Implicit expansion of smaller arrays to match shapes |
| **View vs. Copy** | Slices share memory; fancy indexing/`.copy()` do not |
| **ufunc** | Element-wise function implemented in C for speed |
| **Axis** | The dimension an operation collapses/acts along |
| **dtype homogeneity** | All elements share one type — enables speed & memory efficiency |

---

## Part 2 — Pandas

### 2.1 Core Structures

| Structure | Description | Analogy |
|-----------|-------------|---------|
| `pd.Series` | 1D labeled array | A single column / dict-like |
| `pd.DataFrame` | 2D labeled table | Spreadsheet / SQL table |
| `pd.Index` | Immutable label array for rows/columns | Row/column names |
| `pd.MultiIndex` | Hierarchical index (multiple levels) | Nested row/column labels |
| `pd.Categorical` | Memory-efficient categorical data | Enum-like column |

```python
s = pd.Series([10, 20, 30], index=["a", "b", "c"])
df = pd.DataFrame({
    "name": ["Alice", "Bob"],
    "age": [30, 25]
})
```

### 2.2 Creating a DataFrame

| From | Syntax |
|------|--------|
| Dict of lists | `pd.DataFrame({"a": [1,2], "b": [3,4]})` |
| List of dicts | `pd.DataFrame([{"a":1,"b":2}, {"a":3,"b":4}])` |
| NumPy array | `pd.DataFrame(np.arange(6).reshape(2,3), columns=["x","y","z"])` |
| CSV file | `pd.read_csv("file.csv")` |
| Excel file | `pd.read_excel("file.xlsx")` |
| SQL query | `pd.read_sql(query, connection)` |
| JSON | `pd.read_json("file.json")` |
| Parquet | `pd.read_parquet("file.parquet")` |

```python
df.to_csv("out.csv", index=False)
df.to_excel("out.xlsx", index=False)
df.to_parquet("out.parquet")
```

### 2.3 Inspecting Data

```python
df.head(5)        # first 5 rows
df.tail(5)         # last 5 rows
df.info()           # dtypes, non-null counts, memory
df.describe()         # statistical summary (numeric columns)
df.shape                # (rows, cols)
df.columns                # Index of column names
df.dtypes                   # dtype per column
df.isna().sum()               # missing values per column
```

### 2.4 Selecting Data — `loc` vs `iloc`

| Accessor | Basis | Example |
|----------|-------|---------|
| `df[col]` | Column by label | `df["age"]` |
| `df.loc[]` | **Label**-based | `df.loc[0:2, "age"]` (inclusive end) |
| `df.iloc[]` | **Integer position**-based | `df.iloc[0:2, 1]` (exclusive end) |
| `df.at[row, col]` | Fast scalar access (label) | `df.at[0, "age"]` |
| `df.iat[row, col]` | Fast scalar access (position) | `df.iat[0, 1]` |

```python
df.loc[df["age"] > 25, ["name", "age"]]   # boolean + label selection
df.iloc[0:2, 0:1]                           # positional slicing
```

### 2.5 Filtering & Boolean Masks

```python
df[df["age"] > 25]
df[(df["age"] > 20) & (df["name"] == "Alice")]   # AND -> use &
df[(df["age"] < 20) | (df["age"] > 60)]            # OR  -> use |
df[df["name"].isin(["Alice", "Bob"])]
df[~df["name"].isin(["Alice"])]                       # NOT -> use ~
df.query("age > 25 and name == 'Alice'")               # query string syntax
```

### 2.6 Adding, Modifying, Dropping

```python
df["senior"] = df["age"] > 60              # add a column
df["age"] = df["age"] + 1                    # modify in place
df.drop(columns=["senior"], inplace=True)      # drop column
df.drop(index=[0], inplace=True)                # drop row
df.rename(columns={"age": "years"}, inplace=True)
df.assign(is_adult=lambda d: d["age"] >= 18)      # functional-style add
```

### 2.7 Handling Missing Data

| Method | Purpose |
|--------|---------|
| `df.isna()` / `df.notna()` | Boolean mask of missing/present |
| `df.dropna()` | Drop rows/cols with NaN |
| `df.fillna(value)` | Replace NaN with a value |
| `df.fillna(method="ffill")` | Forward-fill |
| `df.interpolate()` | Interpolate missing numeric values |
| `df.replace(old, new)` | General value replacement |

```python
df.fillna({"age": df["age"].mean()})
df.dropna(subset=["name"])
```

### 2.8 GroupBy — Split / Apply / Combine

```python
df.groupby("dept")["salary"].mean()
df.groupby("dept").agg({"salary": "mean", "age": "max"})
df.groupby("dept").agg(avg_salary=("salary", "mean"), max_age=("age", "max"))

for name, group in df.groupby("dept"):    # iterate over groups
    print(name, group.shape)

df.groupby("dept").apply(lambda g: g.sort_values("salary"))
```

| Aggregation Method | Purpose |
|---------------------|---------|
| `.sum()`, `.mean()`, `.median()` | Basic stats |
| `.count()`, `.size()` | Row counts |
| `.min()`, `.max()` | Extremes |
| `.agg([...])` | Multiple aggregations at once |
| `.transform(func)` | Same-shape output (broadcast back) |
| `.filter(func)` | Keep groups matching a condition |

### 2.9 Combining DataFrames

| Function | Purpose |
|----------|---------|
| `pd.concat([df1, df2])` | Stack along an axis (rows/cols) |
| `pd.merge(df1, df2, on="key")` | SQL-style join |
| `df1.join(df2)` | Join on index |

```python
pd.concat([df1, df2], axis=0, ignore_index=True)   # stack rows
pd.concat([df1, df2], axis=1)                         # stack columns

pd.merge(df1, df2, on="id", how="inner")   # how: inner/left/right/outer
```

| `how=` | Behavior |
|--------|----------|
| `"inner"` | Only matching keys in both |
| `"left"` | All left rows, matched right |
| `"right"` | All right rows, matched left |
| `"outer"` | All rows from both, NaN where unmatched |

### 2.10 Reshaping: Pivot, Melt, Stack

```python
df.pivot_table(values="salary", index="dept", columns="year", aggfunc="mean")
df.melt(id_vars=["name"], value_vars=["math", "science"], var_name="subject")
df.stack()      # columns -> rows (wide to long)
df.unstack()      # rows -> columns (long to wide)
df.pivot(index="date", columns="ticker", values="price")   # no aggregation
```

### 2.11 Applying Functions

```python
df["age"].apply(lambda x: x * 2)          # element-wise on a Series
df.apply(lambda row: row["age"] + 1, axis=1)   # row-wise on a DataFrame
df.applymap(lambda x: str(x))                     # element-wise on whole DataFrame (legacy)
df.map(lambda x: str(x))                            # Series.map / DataFrame.map (3.0+)
df["name"].str.upper()                                # vectorized string ops
df["date"].dt.year                                      # vectorized datetime ops
```

### 2.12 Sorting & Ranking

```python
df.sort_values("age", ascending=False)
df.sort_values(["dept", "age"], ascending=[True, False])
df.sort_index()
df["age"].rank(method="min")
```

### 2.13 Time Series

```python
df["date"] = pd.to_datetime(df["date"])
df = df.set_index("date")

df.resample("M").mean()          # monthly resample & aggregate
df.rolling(window=3).mean()        # 3-period rolling average
df.shift(1)                           # lag by one period
pd.date_range("2026-01-01", periods=5, freq="D")
```

| Component | Purpose |
|-----------|---------|
| `pd.Timestamp` | Single point in time |
| `pd.Timedelta` | Duration between times |
| `pd.date_range()` | Generate a sequence of dates |
| `.dt` accessor | Access `.year`, `.month`, `.day`, `.weekday`, etc. |
| `.resample()` | Change time-series frequency |
| `.rolling()` | Sliding-window computations |

### 2.14 Categorical Data

```python
df["dept"] = df["dept"].astype("category")
df["dept"].cat.categories
df["dept"].cat.codes                 # integer codes behind the categories
df["level"] = pd.Categorical(df["level"], categories=["low","mid","high"], ordered=True)
```

### 2.15 MultiIndex (Hierarchical Indexing)

```python
arrays = [["A", "A", "B"], [1, 2, 1]]
idx = pd.MultiIndex.from_arrays(arrays, names=["letter", "num"])
s = pd.Series([10, 20, 30], index=idx)

s.loc["A"]              # select first level
s.loc[("A", 1)]           # select specific tuple
df.set_index(["dept", "year"])   # turn columns into a MultiIndex
df.swaplevel()                     # swap index levels
```

### 2.16 Window & Aggregation Method Reference

| Method | Description |
|--------|-------------|
| `.rolling(n)` | Fixed-size sliding window |
| `.expanding()` | Growing window from start |
| `.ewm(span=n)` | Exponentially weighted window |
| `.cumsum()` / `.cumprod()` | Running total / product |
| `.diff()` | Difference from previous row |
| `.pct_change()` | Percentage change row-to-row |

### 2.17 Pandas Concepts Summary

| Concept | Meaning |
|---------|---------|
| **Index alignment** | Operations between Series/DataFrames align by label automatically |
| **`loc` vs `iloc`** | Label-based vs. integer-position-based selection |
| **Vectorized string/datetime ops** | `.str` and `.dt` accessors avoid manual loops |
| **Copy-on-Write (CoW)** | Default since pandas 2.0/3.0 — avoids silent chained-assignment bugs |
| **Split-Apply-Combine** | The `groupby` paradigm for aggregation |
| **Wide vs. Long format** | `pivot`/`unstack` (long→wide) vs `melt`/`stack` (wide→long) |
| **dtype backends** | `object` (legacy) vs `"string[pyarrow]"` / nullable dtypes (`Int64`, `boolean`) for better performance & explicit missing-value support |

### 2.18 Nullable / Extension dtypes

```python
# Nullable integer/boolean types avoid the float-upcast problem
# when a column with missing values would otherwise become float
s = pd.array([1, 2, None], dtype="Int64")     # capital I = nullable
s = pd.array([True, False, None], dtype="boolean")

df = df.convert_dtypes()          # infer best nullable dtypes for all columns
```

---

## Quick Reference: NumPy vs. Pandas

| Need | Use |
|------|-----|
| Raw numeric N-D array, math-heavy | NumPy `ndarray` |
| Labeled 2D table with mixed types | Pandas `DataFrame` |
| Fast matrix/linear algebra | NumPy `np.linalg` |
| CSV/Excel/SQL I/O | Pandas `read_*` / `to_*` |
| Group-by aggregation | Pandas `groupby` |
| Broadcasting math across a grid | NumPy |
| Time series resampling/rolling stats | Pandas `.resample()` / `.rolling()` |
| Converting between the two | `df.to_numpy()` / `pd.DataFrame(array)` |

```python
arr = df.to_numpy()          # DataFrame -> ndarray
df2 = pd.DataFrame(arr, columns=["a", "b"])   # ndarray -> DataFrame
```