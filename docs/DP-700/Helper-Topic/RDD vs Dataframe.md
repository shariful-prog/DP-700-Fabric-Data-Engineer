### What is RDD?

RDD is a low-level distributed data structure in Spark that represents:

- A collection of objects (like tuples, lists, strings)
- Distributed across a cluster
- Immutable (cannot be changed)

#### RDD Example

```python
rdd = sc.parallelize([(1, "Alice"), (2, "Bob")])

filtered = rdd.filter(lambda x: x[0] == 1)
result = filtered.collect()

print(result)
```

#### Step-by-step explanation

##### Step 1: Create RDD

```python
sc.parallelize([(1, "Alice"), (2, "Bob")])
```

Description:

- Converts local data into a distributed dataset
- Spark splits data into partitions across workers

##### Step 2: Transformation (filter)

```python
rdd.filter(lambda x: x[0] == 1)
```

Description:

- Applies a function to each element
- x is a tuple like (1, "Alice")
- x[0] means first element (id)

##### Step 3: Action (collect)

```python
collect()
```

Description:

- Triggers execution
- Brings distributed data back to driver node

#### RDD Key Characteristics

- ❌ No schema (no column names)
- ❌ No structure awareness
- ❌ Manual data handling using indexes
- ✅ Very flexible for complex logic
- ⚠️ Less optimized performance

---

### What is DataFrame?

DataFrame is a high-level abstraction over RDD that represents:

- Data in tabular format (rows + columns)
- With schema (column names + types)
- Optimized by Spark engine

#### DataFrame Example

```python
df = spark.createDataFrame([(1, "Alice"), (2, "Bob")], ["id", "name"])

df.filter(df.id == 1).show()
```

#### Step-by-step explanation

##### Step 1: Create DataFrame

```python
createDataFrame(..., ["id", "name"])
```

Description:

- Converts data into a structured table
- Assigns column names (schema)
- Spark now understands meaning of data

##### Step 2: Filter using column

```python
df.filter(df.id == 1)
```

Description:

- Uses column name instead of index
- Spark understands id as a field
- No need to manually access positions

##### Step 3: Action (show)

```python
.show()
```

Description:

- Executes query
- Displays result in tabular format

#### DataFrame Key Characteristics

- ✅ Has schema (column names + types)
- ✅ Structured data (table format)
- ✅ Optimized execution (Catalyst optimizer)
- ✅ Faster performance
- ✅ Easier syntax (SQL-like)
- ❌ Less low-level control compared to RDD

---

### Is a DataFrame just a variable?

A DataFrame is not just a variable that holds data—it’s more like a distributed, structured data object managed by Spark.

When you write:

```python
df = spark.createDataFrame([(1, "Alice"), (2, "Bob")], ["id", "name"])
```

It looks like df is just storing data, but actually:

- df is a reference (handle) to a distributed dataset inside Spark
- The real data is spread across multiple machines (cluster)

#### What a DataFrame really is

A DataFrame is:

- A distributed table-like structure with schema (columns + types), managed by Spark’s execution engine.

#### Think of it like this

NOT like:

```python
df = spark.createDataFrame([(1, "Alice"), (2, "Bob")], ["id", "name"])
```

BUT like:

```python
df = "pointer to a huge table stored across a cluster"
```
