### Delta-Parquet in Microsoft Fabric

In Microsoft Fabric, tabular data is commonly stored using the **Delta-Parquet** format. It combines the benefits of both Parquet and Delta Lake technologies.

#### 1. Core Technologies

##### Parquet

Parquet is a columnar storage file format optimized for analytics and big data processing. Instead of storing data row by row, Parquet stores data column by column, which provides:

- Faster query performance
- Better compression
- Reduced storage usage
- Efficient reading of specific columns

##### Example Representation

Traditional Row Storage:

| Id  | Name | Salary |
| --- | ---- | ------ |
| 1   | John | 5000   |
| 2   | Sara | 7000   |

In Parquet:

- All Id values are stored together
- All Name values are stored together
- All Salary values are stored together

This design makes analytical queries much faster.

##### Delta Lake

Delta Lake adds a transactional layer on top of Parquet files. It provides advanced capabilities such as:

- ACID transactions
- Data versioning
- Schema enforcement
- Time travel
- Better reliability for concurrent operations

Delta Lake maintains a transaction log that tracks all changes made to the data.

##### Delta-Parquet

Delta-Parquet means:

- The actual data is stored in Parquet files.
- Delta Lake manages those files using transaction logs.

So Fabric gets:

- Fast analytics from Parquet.
- Reliability and consistency from Delta Lake.

---

### 2. Why Fabric Uses Delta-Parquet

Using Delta-Parquet allows different Fabric services to work on the same data efficiently and consistently.

Benefits include:

- High performance analytics
- Scalable storage
- Reliable data updates
- Support for large datasets
- Seamless integration across Fabric workloads

---

### 3. Why Column Storage Is Faster for Analytics

Suppose you want to execute:

```sql
SELECT Salary FROM Employees
```

#### Traditional Row-Based Database

The system must read the entire row: Id, Name, Department, Salary for every single row in the dataset.

#### Parquet Columnar Database

The system reads only the Salary column block, bypassing other data entirely.

This significantly improves:

- Query speed
- Memory usage
- Storage efficiency

---

### 4. Understanding Tables in Delta Lake

In a traditional database (e.g., Microsoft SQL Server):

- A table is physically stored inside the database engine.
- Sales Table: Stored as internal pages (row storage inside the engine) where the engine manages everything.

You do not see the files, and you do not manage storage directly.

In Delta Lake:

- A table is NOT a single storage object. It is a folder of files and metadata.
- Sales Table: A folder in storage containing Parquet files (the data) and the \_delta_log (the transaction history).

---

### 5. What is inside the "Sales" table folder?

An example structure of a table folder looks like this:

```text
Sales/
├── part-0001.parquet
├── part-0002.parquet
├── part-0003.parquet
└── _delta_log/
```

#### A) Parquet files (actual data)

Each file contains columnar data.

Example (part-0002.parquet):

```text
SalesId: [1001, 1212, 1500]
Amount: [50, 70, 30]
Date: [...]
```

Data is split into columns, stored in compressed blocks, and optimized for analytical query access patterns.

#### B) Delta log (\_delta_log)

This is the "brain" of the table. It stores:

- Which files are valid
- Schema definition
- Inserts, updates, and deletes
- Version history

Example (Version 10):

```text
ADD part-0002.parquet
REMOVE part-0002-old.parquet
```

This metadata layer is what makes it a cohesive "table" instead of just a collection of loose files.

---

### 6. How SELECT Works

```sql
SELECT * FROM Sales
```

#### Step-by-Step Execution

##### Read Delta log

Find the latest version and retrieve the list of active files:

```text
part-0001.parquet
part-0002.parquet
part-0003.parquet
```

##### Read only those files

Directly access the list of active Parquet files.

##### Read only required columns

Apply the columnar format advantages to load only the requested columns.

##### Merge results

Combine the loaded columns and present the final dataset.

---

### 7. How UPDATE Works

```sql
UPDATE Sales
SET Amount = 90
WHERE SalesId = 1212
```

#### Step-by-Step Execution

##### Find which file contains the row

Delta Lake does not scan everything. Each Parquet file stores metadata like the minimum and maximum values for columns (e.g., min SalesId, max SalesId).

```text
file-1: SalesId 1-1000
file-2: SalesId 1001-2000 (Contains 1212)
file-3: SalesId 2001-3000
```

Only file-2 is touched.

##### Read that file (columnar read)

Read the columnar blocks of the target file.

```text
SalesId: [1001, 1212, 1500]
Amount: [50, 70, 30]
```

Rows are reconstructed logically by position in memory. Row index 2 represents:

```text
SalesId = 1212
Amount = 70
```

##### Apply update in memory

The engine changes the value of Amount to 90.

##### Rewrite file (IMPORTANT)

Delta Lake cannot edit Parquet files in place because they are immutable. Instead, it creates a new file:

```text
Old file: file-2.parquet
New file: file-2_v2.parquet
```

With updated contents:

```text
[1001, 1212, 1500]
[50, 90, 30]
```

##### Update Delta log

Create a new transaction log entry:

```text
REMOVE file-2.parquet
ADD file-2_v2.parquet
```

The system now behaves as if the old file never existed.

---

### 8. Why NOT update inside the file?

Parquet files are:

- Immutable: Cannot be safely modified in place.
- Compressed column blocks: Structured sequentially.
- Optimized for sequential I/O: Reading and writing blocks continuously.

Instead of editing a row inside a file, Delta Lake replaces the file entirely.

---

### 9. Columnar Update Clarification

Why not update only the Amount column if data is columnar?

Even though the storage layout is column-based, each Parquet file has a physical reality:

```text
Block 1: SalesId column data
Block 2: Amount column data
```

However:

- Blocks are compressed and interlinked.
- Row positions must stay perfectly consistent across columns.
- Updating even one column still requires rewriting the file structure safely.

Consequently, Delta Lake does not patch individual columns on disk. It reconstructs the rows in memory and rewrites the full file back in the columnar format.

---

### 10. Is This Expensive?

Yes, but context matters.

#### Expensive Case

- The update touches many files.
- The data lacks partitioning.
- The database experiences highly frequent individual row updates.

#### Efficient Case

- The data is properly partitioned (e.g., by Date or Region) so only 1-2 files are affected.
- The workload consists mostly of inserts rather than updates.

---

### 11. ADD COLUMN (Schema Evolution)

```sql
ALTER TABLE Sales ADD COLUMN Discount INT
```

#### Step-by-Step Execution

##### Metadata Update Only

The Delta log updates the schema in metadata:

```text
SalesId, Amount, Discount
```

No physical files are rewritten at this stage.

##### No File Rewrite

Existing files on disk remain in their original layout:

```text
SalesId, Amount
```

##### Logical Behavior at Query Time

When running:

```sql
SELECT * FROM Sales
```

old files naturally return NULL for the new Discount column.

##### Physical Update Happens Later

- New inserts will include the new column.
- Updated files will write out the new column structure.
- Maintenance operations like OPTIMIZE will rewrite old files to align with the new schema.

---

### 12. SQL Server vs. Delta Lake Comparison

| Feature / Operation | SQL Server                                          | Delta Lake                                               |
| ------------------- | --------------------------------------------------- | -------------------------------------------------------- |
| Underlying Concept  | "Table is storage" (managed internally by engine)   | "Table is a pointer to files" (metadata + Parquet files) |
| SELECT              | Reads pages from the storage engine                 | Reads active files listed in metadata                    |
| UPDATE              | Modifies the row directly inside the storage engine | Rewrites the affected file and updates metadata          |
| INSERT              | Appends rows to storage pages                       | Creates a new Parquet file and registers it in metadata  |
| ALTER COLUMN / ADD  | Changes internal page structures immediately        | Updates metadata only (schema evolution)                 |
| DELETE              | Marks rows as deleted or alters pages               | Rewrites affected files excluding deleted rows           |

---

### 13. Real-World Analogy (Google Drive)

#### SQL Server

You open a shared document, edit a single word inside it directly, and save.

#### Delta Lake

You download the file, make your changes, upload it as a new version, and update a folder index pointing to the latest version of that file.
