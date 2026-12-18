#  Snowpark  
```
**Snowpark** is Snowflake's framework for working with data in 
**Python, Java and Scala** instead of only SQL, 
**while the processing runs inside Snowflake**. 
You don't move data out to your laptop or a Spark cluster. 
Your code is sent to Snowflake's compute.
```
 
## Main parts

### 1. Snowpark DataFrame API
A Spark-like DataFrame library. You write Python, Java or Scala, Snowpark turns it into **SQL**, and Snowflake runs it on a virtual warehouse.
```python
from snowflake.snowpark import Session
from snowflake.snowpark.functions import col, sum as sum_

session = Session.builder.configs({
    "account": "...", "user": "...", "authenticator": "externalbrowser",
    "warehouse": "transform_wh", "database": "sales_db", "schema": "public"
}).create()

df = (session.table("sales")
        .filter(col("sale_date") >= "2025-01-01")
        .group_by("customer_id")
        .agg(sum_("amount").alias("total"))
        .sort(col("total").desc()))

df.show(10)                                   # runs in Snowflake
df.write.save_as_table("top_customers", mode="overwrite")
```
- **Lazy evaluation:** nothing runs until an action such as `show()`, `collect()` or `save_as_table()`.
- **No data leaves Snowflake** unless you call `collect()` or `to_pandas()`.

### 2. UDFs, UDTFs, UDAFs and stored procedures
Custom logic that **runs inside Snowflake**, next to the data:
```python
from snowflake.snowpark.functions import udf

@udf(name="clean_phone", replace=True, is_permanent=True, stage_location="@udf_stage")
def clean_phone(p: str) -> str:
    return "".join(ch for ch in p if ch.isdigit()) if p else None

session.sql("SELECT clean_phone(phone) FROM customers").show()
```
Once registered, the function can be called from SQL, BI tools or dbt.

### 3. Snowpark pandas API
Write **familiar pandas code**, but run it at scale in Snowflake. It's based on Modin.
```python
import modin.pandas as pd
import snowflake.snowpark.modin.plugin

df = pd.read_snowflake("SALES")
df.groupby("CUSTOMER_ID")["AMOUNT"].sum().nlargest(10)
```

### 4. Snowpark Connect for Apache Spark
A newer feature: run **existing PySpark code** on Snowflake's engine through Spark Connect, with few or no code changes.

### 5. Runtime and infrastructure
- **Packages:** you can use many open-source Python packages (pandas, scikit-learn, XGBoost and others) from the **Anaconda channel** or an artifact repository.
- **Snowpark-optimized warehouses:** high-memory warehouses for ML training and memory-heavy UDFs
- **Snowpark Container Services:** run **any Docker container** (custom apps, GPU models, APIs) inside Snowflake. It shares the Snowpark brand but is a separate service.

## Common uses
- **Data engineering:** transformations and pipelines written in Python instead of long SQL
- **Machine learning:** feature engineering, training and inference inside Snowflake. Snowflake ML builds on Snowpark.
- **Custom logic:** parsing, cleaning and business rules as UDFs usable from SQL
- **Migrating from Spark:** a similar DataFrame API, or Snowpark Connect for PySpark code
- **Apps:** Streamlit in Snowflake and Native Apps use Snowpark under the hood

## Compared with Spark
| | Snowpark | Apache Spark |
|---|---|---|
| Where code runs | Snowflake warehouses | Your Spark cluster (EMR, Databricks and others) |
| Cluster management | None, serverless-like | You size and manage clusters |
| Data movement | Stays in Snowflake | Read from or write to storage |
| Governance | Snowflake RBAC, Horizon policies | Separate setup |
| API | DataFrame API similar to Spark's | Native DataFrame/SQL |

**In short:** Snowpark lets developers and data scientists use Python (or Java or Scala) on Snowflake data with Snowflake's compute, security and governance, without exporting the data or managing a separate cluster.

**Snowpark is a developer framework that allows you to process data in Snowflake using Python, Java, or Scala through a DataFrame API.**

It allows developers to write data transformations in their preferred programming language while leveraging Snowflake's distributed compute engine.

If you are familiar with Apache Spark, you can think of Snowpark as having a programming model similar to **PySpark**, with Snowflake executing the underlying data operations.

[Official Snowpark documentation](https://docs.snowflake.com/en/developer-guide/snowpark/index)

## 1. Why do we need Snowpark?

Traditionally, if you wanted to process Snowflake data using Python and Pandas, you might do the following:

```text
       Snowflake Database
               │
        Download data
               │
               ▼
        Python / Pandas
        Local processing
               │
         Upload results
               │
               ▼
       Snowflake Database
```

This approach introduces network overhead and local memory limitations.

With Snowpark:

```text
       Python / Java / Scala
               │
          Snowpark API
               │
               ▼
       ┌───────────────────┐
       │     Snowflake     │
       │                   │
       │  Query Optimizer  │
       │         │         │
       │  Virtual Warehouse│
       │         │         │
       │  Data Processing  │
       │         │         │
       │  Snowflake Tables │
       └───────────────────┘
```

The data processing happens inside Snowflake.

You can process billions of rows without downloading the entire dataset to your laptop.

## 2. Supported languages

| Language | Snowpark support |
|---|---|
| Python | Yes |
| Java | Yes |
| Scala | Yes |
| JavaScript | No Snowpark API |
| SQL | Native Snowflake execution |
| R | No native Snowpark API |

## 3. Snowpark Python example

Suppose you have an `EMPLOYEES` table.

| ID | NAME | DEPARTMENT | SALARY |
|---:|---|---|---:|
| 1 | John | IT | 120000 |
| 2 | Anna | HR | 90000 |
| 3 | Mike | IT | 150000 |
| 4 | David | Finance | 130000 |

### Traditional SQL

```sql
SELECT department,
       AVG(salary) AS avg_salary
FROM employees
WHERE salary > 100000
GROUP BY department
ORDER BY avg_salary DESC;
```

### Equivalent Snowpark Python

```python
from snowflake.snowpark.functions import col, avg

df = session.table("EMPLOYEES")

result = (
    df.filter(col("SALARY") > 100000)
      .group_by("DEPARTMENT")
      .agg(avg("SALARY").alias("AVG_SALARY"))
      .sort(col("AVG_SALARY").desc())
)

result.show()
```

Both approaches perform the computation inside Snowflake.

## 4. What is a Snowpark DataFrame?

A Snowpark DataFrame is a lazily evaluated representation of a relational dataset.

```python
df = session.table("EMPLOYEES")
```

This does not download the entire table into Python memory.

You can build a sequence of transformations:

```python
df1 = session.table("EMPLOYEES")

df2 = df1.filter(col("SALARY") > 100000)

df3 = df2.select("NAME", "SALARY")

df4 = df3.sort(col("SALARY").desc())
```

The transformations build a logical execution plan.

When you execute:

```python
df4.show()
```

Snowpark triggers execution.

This is called **lazy evaluation**.

```text
session.table()
      │
   filter()       ──┐
      │             │
   select()         ├── Build execution plan
      │             │
    sort()        ──┘
      │
    show()        ───── Execute query
      │
    Results
```

### Transformations vs. Actions

| Transformations (lazy) | Actions (trigger execution) |
|---|---|
| `filter()` | `show()` |
| `select()` | `collect()` |
| `join()` | `count()` |
| `group_by()` | `to_pandas()` |
| `sort()` | `save_as_table()` |
| `with_column()` | `first()` |
| `distinct()` | `to_local_iterator()` |

[Working with Snowpark DataFrames](https://docs.snowflake.com/en/developer-guide/snowpark/python/working-with-dataframes)

## 5. SQL vs. Snowpark vs. Pandas

| SQL | Snowpark Python | Pandas |
|---|---|---|
| `SELECT * FROM employees` | `session.table("EMPLOYEES")` | `pd.read_sql(...)` |
| `SELECT name` | `df.select("NAME")` | `df[["NAME"]]` |
| `WHERE salary > 100` | `df.filter(col("SALARY") > 100)` | `df[df.SALARY > 100]` |
| `DISTINCT` | `df.distinct()` | `df.drop_duplicates()` |
| `GROUP BY` | `df.group_by("DEPT")` | `df.groupby("DEPT")` |
| `ORDER BY` | `df.sort("SALARY")` | `df.sort_values("SALARY")` |
| `JOIN` | `df.join(df2, "ID")` | `df.merge(df2, on="ID")` |
| `LIMIT 10` | `df.limit(10)` | `df.head(10)` |
| `COUNT(*)` | `df.count()` | `len(df)` |

## 6. Snowpark vs. PySpark

This is a particularly interesting comparison for data engineers.

| Feature | Snowpark | PySpark |
|---|---|---|
| Execution engine | Snowflake | Apache Spark |
| Programming API | DataFrame | DataFrame |
| Lazy evaluation | Yes | Yes |
| Distributed processing | Yes | Yes |
| SQL support | Yes | Yes |
| Python UDFs | Yes | Yes |
| Compute infrastructure | Snowflake warehouse | Spark cluster or serverless Spark |
| Cluster management | Snowflake-managed | Deployment-dependent |
| RDD API | No | Yes |
| Primary ecosystem | Snowflake | Apache Spark |
| Native Snowflake integration | Yes | Through connectors |
| Open-source execution engine | No | Yes |

### PySpark

```python
from pyspark.sql.functions import col, avg

df = spark.table("employees")

result = (
    df.filter(col("salary") > 100000)
      .groupBy("department")
      .agg(avg("salary").alias("avg_salary"))
)

result.show()
```

### Snowpark

```python
from snowflake.snowpark.functions import col, avg

df = session.table("EMPLOYEES")

result = (
    df.filter(col("SALARY") > 100000)
      .group_by("DEPARTMENT")
      .agg(avg("SALARY").alias("AVG_SALARY"))
)

result.show()
```

The APIs look very similar.

**Snowpark does not require an Apache Spark cluster.** Snowflake provides the underlying execution engine.

## 7. How Snowpark works internally

Consider this Python code:

```python
df = session.table("ORDERS")

result = (
    df.filter(col("AMOUNT") > 1000)
      .select("ORDER_ID", "AMOUNT")
)

result.show()
```

Snowpark generates SQL conceptually equivalent to:

```sql
SELECT order_id, amount
FROM orders
WHERE amount > 1000
LIMIT 10;
```

The execution flow is:

```text
       Snowpark Python Code
                │
                ▼
          Logical Plan
                │
                ▼
          Generated SQL
                │
                ▼
       Snowflake Optimizer
                │
                ▼
       Distributed Execution
                │
                ▼
             Results
```

You can inspect the execution plan using:

```python
result.explain()
```

Snowpark also supports executing SQL directly:

```python
df = session.sql("""
    SELECT department,
           AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
""")

df.show()
```

## 8. Snowpark in stored procedures

This directly relates to your previous question about stored procedure languages.

Snowpark allows you to implement Python stored procedures inside Snowflake.

```sql
CREATE OR REPLACE PROCEDURE process_employees()
RETURNS VARCHAR
LANGUAGE PYTHON
RUNTIME_VERSION = '3.12'
PACKAGES = ('snowflake-snowpark-python')
HANDLER = 'main'
AS
$$
from snowflake.snowpark.functions import col

def main(session):

    df = session.table("EMPLOYEES")

    result = (
        df.filter(col("SALARY") > 100000)
          .select("NAME", "SALARY")
    )

    result.write.mode("overwrite").save_as_table(
        "HIGH_PAID_EMPLOYEES"
    )

    return "Processing completed"
$$;
```

Execute:

```sql
CALL process_employees();
```

Snowflake automatically provides the Snowpark `Session` object.

The procedure processes data and writes the results into another Snowflake table. In this example, overwrite mode replaces the destination table's existing contents.

## 9. Snowpark and Python UDFs

Snowpark also allows you to create Python user-defined functions.

```python
from snowflake.snowpark.functions import udf
from snowflake.snowpark.types import DoubleType

@udf(
    return_type=DoubleType(),
    input_types=[DoubleType()]
)
def calculate_bonus(salary):
    return salary * 0.10 if salary is not None else None
```

Use the function in a DataFrame:

```python
df = session.table("EMPLOYEES")

result = df.with_column(
    "BONUS",
    calculate_bonus(col("SALARY"))
)

result.show()
```

For simple arithmetic, a built-in Snowpark expression is preferable because it avoids Python UDF execution overhead.

```python
result = df.with_column(
    "BONUS",
    col("SALARY") * 0.10
)
```

## 10. Snowpark vs. Pandas

| Feature | Snowpark DataFrame | Traditional Pandas DataFrame |
|---|---|---|
| Data location | Snowflake | Local memory |
| Processing | Distributed warehouse | Local machine |
| Evaluation | Lazy | Generally eager |
| Dataset size | Warehouse-scale | Limited by local resources |
| SQL pushdown | Yes | No |
| Requires Snowflake connection | Yes | No |

Be careful with these operations:

```python
df.collect()
```

```python
df.to_pandas()
```

Both can transfer large amounts of data into the Python process.

For example, if a table contains 1 TB of data:

```python
# Potential memory problem
pdf = session.table("BIG_TABLE").to_pandas()
```

A better approach is to aggregate first:

```python
pdf = (
    session.table("BIG_TABLE")
    .group_by("COUNTRY")
    .agg(avg("AMOUNT").alias("AVG_AMOUNT"))
    .to_pandas()
)
```

Only the aggregated results are transferred.

## 11. Where can Snowpark code run?

- Local Python programs
- Jupyter Notebooks
- VS Code
- Snowflake Notebooks
- Snowflake Python stored procedures
- Apache Airflow jobs
- dbt Python models
- CI/CD pipelines

When running locally, your Python orchestration code executes locally while Snowpark DataFrame operations execute in Snowflake.

## 12. When should you use Snowpark instead of SQL?

| Requirement | Recommended approach |
|---|---|
| Simple SELECT queries | SQL |
| Standard joins and aggregations | SQL |
| Traditional ETL transformations | SQL or Snowpark |
| Complex programmatic logic | Snowpark |
| Dynamically generated transformations | Snowpark |
| Reusable Python libraries | Snowpark |
| Machine learning | Snowpark / Snowflake ML |
| Migrating PySpark pipelines | Consider Snowpark |
| Python stored procedures | Snowpark |
| Interactive analysis of small datasets | Pandas |

Snowpark is not inherently faster than equivalent SQL. Both can use the same Snowflake query optimizer and compute engine.

## 13. How Snowpark fits into the Snowflake ecosystem

```text
          PostgreSQL / Kafka / APIs
                      │
                      ▼
               Snowflake Openflow
                 Data ingestion
                      │
                      ▼
                  RAW TABLES
                      │
                   STREAMS
                      │
                      ▼
                 TASK GRAPH
                 Orchestration
                      │
             ┌────────┴────────┐
             ▼                 ▼
        SQL Procedures    Python Procedures
                               │
                           Snowpark
             │                 │
             └────────┬────────┘
                      ▼
              TRANSFORMED TABLES
                      │
                      ▼
                Analytics / ML
```

| Technology | Responsibility |
|---|---|
| Openflow | Data ingestion |
| Streams | Change tracking |
| Tasks | Execution scheduling |
| Task Graphs | Workflow orchestration |
| **Snowpark** | **Programmatic data processing** |
| Stored Procedures | Encapsulated executable logic |
| DCM | Database object deployment |
| Cortex Code | AI-assisted development |

 



Snowpark is a Snowflake developer framework that provides DataFrame APIs for Python, Java and Scala. It enables developers to build scalable data transformations, stored procedures, UDFs and machine learning pipelines using Snowflake's distributed compute infrastructure. Snowpark uses lazy evaluation and pushes supported data operations into Snowflake, minimizing data movement and eliminating the need for a separate Spark cluster.

**The easiest way to remember it:**

- **Pandas** — Python processing in local memory.
- **PySpark** — Python DataFrame processing using Apache Spark.
- **Snowpark** — Python DataFrame processing using Snowflake.
