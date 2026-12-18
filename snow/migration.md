## Migration
<https://www.snowflake.com/en/migrate-to-the-cloud/3-steps-accelerate-data-warehouse-migrations-snowflake/>

Snowflake AIM is Snowflake's migration and modernization platform. It brings together the capabilities of SnowConvert AI, the Snowpark Migration Accelerator and Datometry into a single, enhanced AI-powered platform.

If you've evaluated Snowflake migration tooling before, you probably know the name SnowConvert — so it's worth being clear about what happened to it. SnowConvert is no longer a standalone product. The IP from SnowConvert has become the deterministic code-conversion engine inside AIM, translating source SQL to Snowflake SQL the same way every time. AIM is the single migration product Snowflake offers, and it runs the entire workflow around that engine.

The AIM Migration Agent is how you drive it: an AI assistant that guides you through an end-to-end migration conversationally. It runs inside Snowflake CoCo, Snowflake's agentic development environment, and ships with the CLI. There's no separate download and no setup engagement; it installs its own dependencies on first run.

<https://dataconsultingfirms.com/insights/snowflake-migration-guide>

# SnowConvert AI

**SnowConvert AI** is Snowflake's **free migration tool**. It analyzes your existing database code and **automatically converts it to Snowflake**: tables, views, stored procedures, functions and scripts. The newer "AI" version adds **AI-assisted conversion and checking** on top of the rule-based conversion engine.


## What SnowConvert AI does

### 1. Assessment
- Scans your source code and produces an **inventory**: number of tables, views, procedures and lines of code
- Gives a **conversion readiness score** and complexity per object
- Shows **dependencies** between objects and what can't be converted automatically
- Helps you **estimate the effort and plan** the migration

### 2. Code conversion
- **DDL**: tables, views, sequences and constraints, with data types mapped
- **Procedural code**: e.g. T-SQL stored procedures, functions and triggers converted to **Snowflake Scripting (SQL)** or JavaScript
- **Scripts** such as Teradata BTEQ and SQL files
- It parses the code properly rather than doing find-and-replace, so it understands the logic

### 3. AI-assisted conversion and checking
- Uses **Snowflake Cortex AI** to handle code the rule-based engine can't convert
- **AI verification**: checks converted code and suggests fixes
- Explains issues and differences in plain language

### 4. Migration and validation (for some sources, e.g. SQL Server and Redshift)
- **Deploys** converted objects into your Snowflake account
- **Migrates data** from the source to Snowflake
- **Validates data**: compares row counts and values between source and target

### 5. Beyond database code (newer)
- Conversion of **ETL code** (e.g. SSIS packages) to Snowflake-native pipelines or dbt
- Repointing **BI reports** (e.g. Power BI) to Snowflake

## Supported sources
Commonly listed sources include **SQL Server**, Azure Synapse, **Oracle**, **Teradata**, Amazon **Redshift**, Google **BigQuery**, Netezza, Greenplum, Sybase IQ, PostgreSQL, Databricks SQL and Spark SQL/Hive. Check the docs for the current list and depth of support for each.

## Example: SQL Server (T-SQL) → Snowflake
**Source (T-SQL):**
```sql
CREATE PROCEDURE dbo.UpdateOrderStatus
  @OrderID INT,
  @Status  VARCHAR(20)
AS
BEGIN
  SET NOCOUNT ON;
  UPDATE dbo.Orders
  SET Status = @Status, ModifiedAt = GETDATE()
  WHERE OrderID = @OrderID;

  IF @@ROWCOUNT = 0
    RAISERROR('Order not found', 16, 1);
END
```

**Converted (Snowflake Scripting).** This is an illustration. Actual SnowConvert output differs in details and adds comments.
```sql
CREATE OR REPLACE PROCEDURE dbo.UpdateOrderStatus (ORDERID INT, STATUS VARCHAR(20))
RETURNS VARCHAR
LANGUAGE SQL
EXECUTE AS CALLER
AS
$$
DECLARE
  order_not_found EXCEPTION (-20001, 'Order not found');
BEGIN
  UPDATE dbo.Orders
  SET Status = :STATUS, ModifiedAt = CURRENT_TIMESTAMP()
  WHERE OrderID = :ORDERID;

  IF (SQLROWCOUNT = 0) THEN
    RAISE order_not_found;
  END IF;
END;
$$;
```

## Markers in the converted code
SnowConvert adds comments where you need to look:
| Marker | Meaning |
|---|---|
| **EWI** (Early Warning Issue) | Couldn't convert this fully. **Must review and fix.** |
| **FDM** (Functional Difference Message) | Converted, but may **behave slightly differently** in Snowflake |
| **PRF** (Performance Review) | Works, but could be **slow**. Consider rewriting. |

## How you use it
- **Desktop app** (Windows/macOS) and a **CLI**, plus integration with Snowflake's VS Code extension in newer versions
- It's **free**. You register for an access code.
- Typical workflow: **extract the code** from the source (scripts are provided for this) → **assess** → **convert** → **fix EWIs** → **deploy** → **migrate and validate the data** → test

## How it fits the SQL Server migration discussed earlier
| Task | Tool |
|---|---|
| Convert DDL, views, stored procedures and functions | **SnowConvert AI** |
| Move the data (bulk) | **AWS Glue** → S3 → `COPY INTO` (or SnowConvert's own data migration) |
| Ongoing changes until cutover | **AWS DMS** CDC, or Snowflake Openflow / connectors |
| Check that the data matches | SnowConvert data validation, or your own count and checksum scripts |

## Limitations
- **Not 100% automatic.** Complex procedures, dynamic SQL, cursors and some system functions often need manual work.
- **Converted code still needs testing.** "Compiles" doesn't mean "gives the same results."
- Code that converts to a **line-by-line translation** of procedural logic may run slowly. Sometimes it's better to rewrite it as set-based SQL.
- AI-assisted features use **Cortex**, which may cost Snowflake credits.

**In short:** SnowConvert AI handles most of the code migration (assessment, conversion and, for some sources, data migration and validation), so your team can focus on the parts that need human judgment.

**SnowConvert AI is Snowflake's AI-powered database migration tool** that automates the conversion of database schemas, SQL code, stored procedures, functions and other database objects from existing database platforms to Snowflake.

It can also migrate data from supported source databases, including Microsoft SQL Server.

It is particularly useful when migrating legacy enterprise data warehouses and databases.

[Official SnowConvert AI documentation](https://docs.snowflake.com/en/migrations/snowconvert-docs/general/about)

## 1. What problem does SnowConvert AI solve?

Suppose your SQL Server environment contains:

- 2,000 tables
- 500 views
- 300 stored procedures
- 150 user-defined functions
- 100,000 lines of T-SQL code
- 20 TB of data

Manually converting all these objects into Snowflake-compatible SQL would require significant development and testing effort.

SnowConvert AI automates much of this process.

```text
          Microsoft SQL Server
                   │
       Tables, Views, Procedures
       Functions, SQL Scripts
                   │
                   ▼
        ┌─────────────────────┐
        │   SnowConvert AI    │
        │                     │
        │  Code assessment    │
        │  Syntax conversion  │
        │  Data type mapping  │
        │  Dependency analysis│
        │  AI remediation     │
        │  Test generation    │
        │  Data migration     │
        └──────────┬──────────┘
                   │
                   ▼
          Snowflake SQL Code
                   │
             Review / Test
                   │
                   ▼
               Snowflake
```

## 2. Supported source platforms

Examples of supported source technologies include:

- Microsoft SQL Server
- Oracle
- Teradata
- Amazon Redshift
- PostgreSQL
- IBM Db2
- Google BigQuery
- Azure Synapse Analytics

The supported object types, AI conversion capabilities and data migration features vary by source platform.

For **Microsoft SQL Server**, Snowflake lists the following capabilities:

| Capability | Supported |
|---|---|
| Table conversion | Yes |
| View conversion | Yes |
| Stored procedure conversion | Yes |
| Function conversion | Yes |
| Direct database connection | Yes |
| Extraction scripts | Yes |
| Data migration | Yes |
| Deployment to Snowflake | Yes |
| AI code conversion | Yes |

[SnowConvert AI supported technologies](https://docs.snowflake.com/en/migrations/snowconvert-docs/general/about)

## 3. Example — SQL Server table conversion

### Original SQL Server DDL

```sql
CREATE TABLE dbo.Customers (
    CustomerID INT IDENTITY(1,1) PRIMARY KEY,
    CustomerName NVARCHAR(200) NOT NULL,
    Email NVARCHAR(255),
    Balance MONEY,
    IsActive BIT,
    CreatedDate DATETIME DEFAULT GETDATE()
);
```

### Illustrative Snowflake equivalent

```sql
CREATE TABLE CUSTOMERS (
    CUSTOMERID NUMBER(10,0) AUTOINCREMENT PRIMARY KEY,
    CUSTOMERNAME VARCHAR(200) NOT NULL,
    EMAIL VARCHAR(255),
    BALANCE NUMBER(19,4),
    ISACTIVE BOOLEAN,
    CREATEDDATE TIMESTAMP_NTZ
        DEFAULT CURRENT_TIMESTAMP()
);
```

SnowConvert can automate many of these conversions.

| SQL Server | Snowflake |
|---|---|
| `INT` | `NUMBER(10,0)` |
| `NVARCHAR` | `VARCHAR` |
| `MONEY` | `NUMBER(19,4)` |
| `BIT` | `BOOLEAN` |
| `DATETIME` | `TIMESTAMP_NTZ` |
| `GETDATE()` | `CURRENT_TIMESTAMP()` or equivalent |
| `IDENTITY` | `AUTOINCREMENT` |

Some semantic differences require review. For example, a Snowflake standard table does not enforce primary key uniqueness.

## 4. Example — Stored procedure conversion

### SQL Server T-SQL

```sql
CREATE PROCEDURE dbo.GetCustomerBalance
    @CustomerID INT
AS
BEGIN
    DECLARE @Balance DECIMAL(18,2);

    SELECT @Balance = SUM(Amount)
    FROM dbo.Orders
    WHERE CustomerID = @CustomerID;

    SELECT ISNULL(@Balance, 0) AS Balance;
END;
```

### Illustrative Snowflake Scripting equivalent

```sql
CREATE OR REPLACE PROCEDURE GetCustomerBalance(
    P_CUSTOMERID NUMBER
)
RETURNS TABLE (BALANCE NUMBER(18,2))
LANGUAGE SQL
AS
$$
DECLARE
    RES RESULTSET;
BEGIN
    RES := (
        SELECT
            COALESCE(SUM(AMOUNT), 0)::NUMBER(18,2)
                AS BALANCE
        FROM ORDERS
        WHERE CUSTOMERID = :P_CUSTOMERID
    );

    RETURN TABLE(RES);
END;
$$;
```

Execute:

```sql
CALL GetCustomerBalance(101);
```

These examples illustrate the expected conversion. Actual generated code may differ.

## 5. Common T-SQL conversions

| SQL Server T-SQL | Snowflake SQL |
|---|---|
| `ISNULL(a,b)` | `COALESCE(a,b)` |
| `GETDATE()` | `CURRENT_TIMESTAMP()` |
| `LEN()` | `LENGTH()` with trailing-space considerations |
| `NEWID()` | `UUID_STRING()` |
| `TOP 10` | `LIMIT 10` or `TOP 10` |
| `CHARINDEX()` | `CHARINDEX()` or `POSITION()` |
| `CONVERT()` | `CAST()` or conversion functions |
| `TRY_CONVERT()` | `TRY_CAST()` or `TRY_TO_*()` |
| `#TempTable` | Temporary table |
| `DECLARE @x INT` | `DECLARE x INTEGER` |
| `WHILE` | Snowflake Scripting `WHILE` |
| `TRY...CATCH` | `EXCEPTION` handling |
| `EXEC` procedure | `CALL` |
| Dynamic SQL | `EXECUTE IMMEDIATE` |
| `CROSS APPLY` | Often `LATERAL` |
| `NOLOCK` | Remove and review isolation semantics |

## 6. What does AI add to SnowConvert?

SnowConvert combines automated code conversion with AI-assisted remediation.

### Automated conversion

- SQL syntax conversion.
- Data type mapping.
- Database object conversion.
- Detection of unsupported functionality.
- Identification of behavioral differences.

### AI-assisted conversion

- Suggesting solutions for unsupported SQL constructs.
- Rewriting complex procedural logic.
- Resolving conversion issues.
- Generating test cases.
- Assisting with functional validation.

SnowConvert reports conversion problems using categories including:

| Acronym | Meaning |
|---|---|
| EWI | Errors, Warnings and Issues |
| FDM | Functional Difference Messages |

These help identify code requiring additional attention.

## 7. Migration assessment

One useful feature is assessing the migration effort before starting implementation.

An illustrative assessment might look like this:

| Object type | Total | Automatically converted | Requires review |
|---|---:|---:|---:|
| Tables | 2,000 | 1,980 | 20 |
| Views | 500 | 460 | 40 |
| Stored procedures | 300 | 210 | 90 |
| Functions | 150 | 120 | 30 |
| **Total** | **2,950** | **2,770** | **180** |

These are hypothetical numbers, not guaranteed conversion rates.

An assessment helps estimate:

- Migration complexity.
- Manual development effort.
- Testing requirements.
- Unsupported features.
- Project duration and staffing.

## 8. SnowConvert AI vs. AWS Glue vs. AWS DMS

This is particularly relevant to your previous questions about SQL Server migration.

| Feature | SnowConvert AI | AWS Glue | AWS DMS |
|---|---|---|---|
| Schema conversion | Primary capability | Custom implementation | Limited basic mapping |
| Stored procedure conversion | Yes | No native conversion | No native conversion |
| View conversion | Yes | Custom implementation | Limited |
| T-SQL rewriting | Yes | No native conversion | No |
| AI-assisted remediation | Yes | Not its primary purpose | No |
| Initial data migration | Yes, supported sources | Yes | Yes |
| Custom transformations | Limited compared with Spark | Excellent | Limited |
| Continuous CDC | Use a dedicated pipeline | Custom implementation | Native |
| PySpark processing | No | Yes | No |
| Migration assessment | Yes | Custom implementation | Separate assessment capabilities |

## 9. SnowConvert AI vs. Cortex Code

Both use AI, but they address different development needs.

| Feature | SnowConvert AI | Cortex Code |
|---|---|---|
| Primary purpose | Database migration | General Snowflake development |
| Bulk legacy SQL conversion | Specialized | AI-assisted |
| Migration assessment | Built-in capabilities | Can assist |
| T-SQL conversion | Specialized | Can assist |
| Generate new SQL | Migration-focused | Yes |
| Develop Snowpark code | Limited focus | Yes |
| Debug existing pipelines | Limited focus | Yes |
| Optimize Snowflake queries | Migration-focused | Yes |
| Develop DCM projects | Indirect workflow | Yes |

## 10. Recommended architecture for your SQL Server migration

Since you want to use **AWS Glue without AWS DMS**, I would combine SnowConvert AI with your native SQL Server CDC implementation.

```text
                  MS SQL SERVER
                        │
          ┌─────────────┴──────────────┐
          │                            │
    Schema and Code                   Data
          │                            │
          ▼                            ▼
    SnowConvert AI             SQL Server Native CDC
          │                            │
    Convert T-SQL                  LSN Tracking
          │                            │
          ▼                            ▼
    Snowflake SQL                  AWS Glue
          │                         PySpark
          ▼                            │
       Git Repo                        ▼
          │                       Amazon S3
          ▼                         Parquet
      DCM / CI-CD                      │
          │                            ▼
          │                     Snowflake Staging
          │                            │
          │                          MERGE
          │                            │
          └──────────────┬─────────────┘
                         ▼
                     SNOWFLAKE
```

### Division of responsibilities

| Migration activity | Tool |
|---|---|
| Analyze SQL Server database | SnowConvert AI |
| Convert table definitions | SnowConvert AI |
| Convert views | SnowConvert AI |
| Convert T-SQL stored procedures | SnowConvert AI |
| Resolve complex conversion issues | SnowConvert AI / Cortex Code |
| Version control | Git |
| Manage Snowflake object deployments | DCM, after adapting definitions |
| Initial data extraction | AWS Glue |
| Capture incremental changes | SQL Server native CDC |
| Track LSN checkpoints | Snowflake control tables |
| Transform data | AWS Glue PySpark |
| Persist historical batches | Amazon S3 |
| Apply inserts, updates and deletes | Snowflake MERGE |
| Validate migrated data | AWS Glue + Snowflake SQL |
| Schedule pipelines | EventBridge / Step Functions |

## 11. What still requires manual review?

Even with AI-assisted conversion, pay particular attention to:

- SQL Server clustered and nonclustered indexes.
- Triggers.
- SQL Server Agent jobs.
- SSIS packages.
- Linked servers.
- Dynamic SQL.
- Cursors and row-by-row processing.
- Transaction isolation and locking.
- Identity column behavior.
- Collation and case sensitivity.
- Primary and foreign key enforcement.
- Cross-database dependencies.
- SQL Server-specific system functions.

Some legacy functionality is better redesigned using Snowflake-native features such as Streams, Tasks, Dynamic Tables, Snowpark and Hybrid Tables.

## Bottom line

**SnowConvert AI is a database migration accelerator that automates legacy database code conversion, assessment, remediation, testing and supported data migration.**

For your specific project, I would use:

- **SnowConvert AI** — schema and stored procedure migration.
- **AWS Glue** — initial data loading and incremental CDC processing.
- **SQL Server native CDC** — transaction log-based change capture.
- **Snowflake MERGE** — target synchronization.
- **DCM + Git** — deployment and version control.
- **Cortex Code** — subsequent development and optimization.

This architecture allows you to migrate SQL Server to Snowflake without requiring AWS DMS.

# Migrating from SQL Server to Snowflake with AWS Glue

<https://snowflakewiki.medium.com/migrating-from-sql-server-to-snowflake-handling-collation-and-constraints-b38f3390fa81>

<https://blog.devgenius.io/python-byte-loading-data-to-snowflake-from-sql-server-07a45986b21d>

## Architecture
There are two common designs. **Option A is recommended**, especially for large tables:

```
Option A (recommended):
SQL Server ──JDBC──► Glue Spark job ──Parquet──► S3 ──COPY INTO / Snowpipe──► Snowflake

Option B (simpler, smaller tables):
SQL Server ──JDBC──► Glue Spark job ──Snowflake connector──► Snowflake
```

**Why staging in S3 is better:**
- `COPY INTO` is the fastest and cheapest way to load Snowflake.
- You keep a copy of the extracted data, so you can reload or debug without querying SQL Server again.
- Extraction and loading become separate steps.

## Step 1: Prerequisites and network
- **Glue reaching SQL Server:** the Glue connection runs inside your **VPC**.
  - SQL Server on **RDS or EC2**: same VPC, or VPC peering
  - **On-premises**: Site-to-Site VPN or Direct Connect into that VPC
  - The **security group** needs a self-referencing inbound rule (all TCP) and must allow port **1433** to SQL Server.
- **An S3 VPC gateway endpoint** so Glue can write to S3.
- **NAT gateway or AWS PrivateLink**, only for Option B, so Glue can reach Snowflake.
- **Credentials in AWS Secrets Manager**, never in the script.
- **A SQL Server login** with read access (`db_datareader`).

## Step 2: Convert the schema and create tables in Snowflake
Create the target tables yourself instead of letting tools guess. **SnowConvert**, Snowflake's free migration tool, can convert SQL Server DDL and T-SQL code automatically.

Key type mappings:

| SQL Server | Snowflake |
|---|---|
| `INT`, `BIGINT`, `SMALLINT`, `TINYINT` | `NUMBER(38,0)` (or `INT`) |
| `DECIMAL(p,s)`, `NUMERIC(p,s)` | `NUMBER(p,s)` |
| `MONEY` | `NUMBER(19,4)` |
| `FLOAT`, `REAL` | `FLOAT` |
| `BIT` | `BOOLEAN` |
| `VARCHAR`, `NVARCHAR`, `NVARCHAR(MAX)`, `TEXT` | `VARCHAR` |
| `DATE` | `DATE` |
| `DATETIME`, `DATETIME2`, `SMALLDATETIME` | `TIMESTAMP_NTZ` |
| `DATETIMEOFFSET` | `TIMESTAMP_TZ` |
| `TIME` | `TIME` |
| `UNIQUEIDENTIFIER` | `VARCHAR(36)` |
| `VARBINARY`, `IMAGE` | `BINARY` |
| `XML` | `VARCHAR` (or parse into `VARIANT`) |
| `IDENTITY` column | `NUMBER` (keep the source values), or `AUTOINCREMENT` for new rows |

```sql
CREATE DATABASE IF NOT EXISTS ANALYTICS;
CREATE SCHEMA IF NOT EXISTS ANALYTICS.RAW;

CREATE TABLE ANALYTICS.RAW.ORDERS (
  ORDER_ID      NUMBER(38,0) NOT NULL,
  CUSTOMER_ID   NUMBER(38,0),
  ORDER_DATE    TIMESTAMP_NTZ,
  AMOUNT        NUMBER(19,4),
  IS_PAID       BOOLEAN,
  ROW_GUID      VARCHAR(36),
  MODIFIED_AT   TIMESTAMP_NTZ,
  CONSTRAINT PK_ORDERS PRIMARY KEY (ORDER_ID)
);
```

## Step 3: Set up Snowflake to read from S3 (Option A)
```sql
-- 1. Storage integration (secure access to S3 without keys)
CREATE STORAGE INTEGRATION s3_sqlserver_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::<account_id>:role/snowflake-s3-read'
  STORAGE_ALLOWED_LOCATIONS = ('s3://my-migration-bucket/sqlserver/');

DESC INTEGRATION s3_sqlserver_int;
-- Copy STORAGE_AWS_IAM_USER_ARN and STORAGE_AWS_EXTERNAL_ID
-- into the IAM role's trust policy in AWS.

-- 2. File format and stage
CREATE FILE FORMAT ANALYTICS.RAW.PARQUET_FMT TYPE = PARQUET;

CREATE STAGE ANALYTICS.RAW.SQLSERVER_STAGE
  URL = 's3://my-migration-bucket/sqlserver/'
  STORAGE_INTEGRATION = s3_sqlserver_int
  FILE_FORMAT = ANALYTICS.RAW.PARQUET_FMT;
```

## Step 4: Create the Glue connections
In **Glue → Data connections**:
1. **SQL Server (JDBC) connection** `sqlserver-conn`:
   - URL: `jdbc:sqlserver://<host>:1433;databaseName=SalesDB`
   - Credentials: a Secrets Manager secret
   - Network: your VPC, the subnet with a route to SQL Server, and the security group from Step 1
2. **Snowflake connection** `snowflake-conn`, only for Option B: the account URL and a secret containing the user and password or key pair.

**IAM role for the Glue job:** `AWSGlueServiceRole`, plus read access to the secrets and read/write access to the S3 bucket.

## Step 5: Glue job for the full load
A **Spark job** (Glue 4.0 or later, Python) that loops over a list of tables and reads each one **in parallel**:

```python
import sys
from awsglue.utils import getResolvedOptions
from awsglue.context import GlueContext
from awsglue.job import Job
from pyspark.context import SparkContext

args = getResolvedOptions(sys.argv, ["JOB_NAME", "S3_TARGET"])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args["JOB_NAME"], args)

# Timestamps as microseconds in Parquet: avoids old INT96 format issues
spark.conf.set("spark.sql.parquet.outputTimestampType", "TIMESTAMP_MICROS")

# Tables to migrate: (source table, split column for parallel reads, partitions)
TABLES = [
    ("dbo.Orders",    "OrderID",    16),
    ("dbo.Customers", "CustomerID",  4),
    ("dbo.Products",  "ProductID",   2),
]

for table, split_col, n_parts in TABLES:
    dyf = glueContext.create_dynamic_frame.from_options(
        connection_type="sqlserver",
        connection_options={
            "useConnectionProperties": "true",
            "connectionName": "sqlserver-conn",
            "dbtable": table,
            "hashfield": split_col,          # split the read into parallel queries
            "hashpartitions": str(n_parts),
        },
        transformation_ctx=f"src_{table}",
    )

    name = table.split(".")[-1].lower()
    (dyf.toDF()
        .write.mode("overwrite")
        .parquet(f"{args['S3_TARGET']}/{name}/"))

    print(f"Exported {table}: {dyf.count()} rows")

job.commit()
```

**Tuning tips:**
- Use **G.1X or G.2X workers**. More workers plus `hashpartitions` means more parallel reads.
- Don't set `hashpartitions` so high that it overloads the SQL Server. **Run big extracts off-hours** or against a **read replica**.
- For very large tables, split the export by date range across several runs.

## Step 6: Load into Snowflake

### Option A: COPY INTO from S3
```sql
COPY INTO ANALYTICS.RAW.ORDERS
FROM @ANALYTICS.RAW.SQLSERVER_STAGE/orders/
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE   -- SQL Server "OrderID" matches Snowflake "ORDER_ID"? No: names must match ignoring case
ON_ERROR = ABORT_STATEMENT;
```
⚠️ `MATCH_BY_COLUMN_NAME` ignores **case** only. If the Snowflake column names differ from SQL Server's (e.g. `OrderID` vs `ORDER_ID`), either keep the same names in Snowflake or rename the columns in the Glue job before writing:
```python
df = dyf.toDF()
df = df.toDF(*[c.upper() for c in df.columns])            # same names, uppercase
# or rename explicitly: df = df.withColumnRenamed("OrderID", "ORDER_ID")
```

For **continuous loads**, use **Snowpipe** with S3 event notifications instead of running `COPY` yourself.

### Option B: write directly from Glue to Snowflake
Replace the Parquet write with:
```python
glueContext.write_dynamic_frame.from_options(
    frame=dyf,
    connection_type="snowflake",
    connection_options={
        "connectionName": "snowflake-conn",
        "sfDatabase": "ANALYTICS",
        "sfSchema": "RAW",
        "sfWarehouse": "LOAD_WH",
        "dbtable": name.upper(),
        "preactions": f"TRUNCATE TABLE IF EXISTS RAW.{name.upper()};",
    },
)
```

## Step 7: Incremental loads after the first full load
**Option 1: Glue job bookmarks.** This works when a column only ever increases, such as an identity ID or `ModifiedAt`:
```python
dyf = glueContext.create_dynamic_frame.from_options(
    connection_type="sqlserver",
    connection_options={
        "useConnectionProperties": "true",
        "connectionName": "sqlserver-conn",
        "dbtable": "dbo.Orders",
        "jobBookmarkKeys": ["ModifiedAt"],
        "jobBookmarkKeysSortOrder": "asc",
    },
    transformation_ctx="orders_incr",   # required for bookmarks
)
```
Enable bookmarks in the job settings (`--job-bookmark-option job-bookmark-enable`).

Then **MERGE** the changes in Snowflake, loading them first into a staging table:
```sql
COPY INTO RAW.ORDERS_STG FROM @RAW.SQLSERVER_STAGE/orders_incr/
  MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;

MERGE INTO RAW.ORDERS t
USING RAW.ORDERS_STG s
  ON t.ORDER_ID = s.ORDER_ID
WHEN MATCHED THEN UPDATE SET
  t.CUSTOMER_ID = s.CUSTOMER_ID, t.ORDER_DATE = s.ORDER_DATE,
  t.AMOUNT = s.AMOUNT, t.IS_PAID = s.IS_PAID, t.MODIFIED_AT = s.MODIFIED_AT
WHEN NOT MATCHED THEN INSERT
  (ORDER_ID, CUSTOMER_ID, ORDER_DATE, AMOUNT, IS_PAID, ROW_GUID, MODIFIED_AT)
  VALUES (s.ORDER_ID, s.CUSTOMER_ID, s.ORDER_DATE, s.AMOUNT, s.IS_PAID, s.ROW_GUID, s.MODIFIED_AT);

TRUNCATE TABLE RAW.ORDERS_STG;
```

⚠️ **Glue does not capture deletes.** If source rows get deleted, or you need true change data capture (CDC), consider:
- **AWS DMS** with SQL Server CDC → S3 → Snowpipe → MERGE. This is the usual AWS tool for ongoing replication.
- Snowflake's own connectors (e.g. **Openflow** / the SQL Server connector), if you're not tied to AWS tools.

A common pattern is **Glue for the one-time bulk load and DMS for ongoing CDC** until cutover.

## Step 8: Orchestration
- **Glue workflow**: export job → `COPY` step → validation
- Or **AWS Step Functions** / **MWAA (Airflow)** for retries, branching and alerts
- Keep the list of tables in a **config file in S3 or a DynamoDB table** instead of hard-coding it

## Step 9: Validation
Compare source and target for every table:
```sql
-- SQL Server
SELECT COUNT(*) AS cnt, SUM(CAST(Amount AS DECIMAL(38,4))) AS total,
       MIN(OrderDate) AS min_dt, MAX(OrderDate) AS max_dt
FROM dbo.Orders;

-- Snowflake
SELECT COUNT(*) AS cnt, SUM(AMOUNT) AS total,
       MIN(ORDER_DATE) AS min_dt, MAX(ORDER_DATE) AS max_dt
FROM ANALYTICS.RAW.ORDERS;
```
Also check:
- **Row counts per table** (automate this with a script)
- **Sums of numeric columns** and **min/max dates**
- **Null counts** in key columns
- **Spot checks** of random rows by primary key
- **Special characters** (Unicode in `NVARCHAR`) and **time zones** in timestamps

## Common pitfalls

| Issue | Fix |
|---|---|
| Glue can't connect to SQL Server | Security group self-referencing rule, routing to on-premises, port 1433 open |
| Job slow or SQL Server overloaded | Tune `hashfield`/`hashpartitions`, use a read replica, run off-hours |
| Timestamps shifted by hours | Keep everything in UTC. Map `DATETIMEOFFSET` to `TIMESTAMP_TZ`. |
| Column names don't match in `COPY` | Same names in Snowflake, or rename in Glue |
| `MONEY` / `DECIMAL` precision lost | Define exact `NUMBER(p,s)` in Snowflake |
| Deletes not migrated | Use DMS CDC or a periodic full reconciliation |
| Stored procedures and views | Glue moves data only. Convert T-SQL code with **SnowConvert** or by hand. |

## Summary plan
1. Set up the network, secrets and IAM.
2. Convert the DDL and create tables in Snowflake (SnowConvert helps).
3. Run a Glue job: SQL Server → Parquet in S3, with parallel reads.
4. `COPY INTO` Snowflake (or Snowpipe).
5. Run incremental loads with bookmarks plus `MERGE`, or DMS for CDC.
6. Validate counts and checksums.
7. Cut over: stop writes to SQL Server, run a final incremental load, validate, and switch the applications.


# ChatGPT: Migrating Microsoft SQL Server to Snowflake using AWS Glue

AWS Glue provides native connectors for both Microsoft SQL Server and Snowflake. You can create a serverless ETL pipeline using **AWS Glue, PySpark, JDBC and the Snowflake connector**.

AWS Glue supports native Snowflake integration starting with Glue 4.0.

## 1. Migration architecture

There are two common approaches.

### Option A — Direct migration

```text
    Microsoft SQL Server
    (On-premises or AWS RDS)
              │
              │ JDBC
              ▼
     ┌──────────────────┐
     │     AWS Glue     │
     │                  │
     │     PySpark      │
     │   Data mapping   │
     │  Transformation  │
     └────────┬─────────┘
              │
              │ Snowflake Connector
              ▼
         Snowflake
              │
              ▼
        Target Tables
```

### Option B — Migration with Amazon S3 staging

```text
      Microsoft SQL Server
                │
               JDBC
                │
                ▼
           AWS Glue
                │
             Parquet
                │
                ▼
            Amazon S3
                │
           COPY INTO
                │
                ▼
       Snowflake Staging
                │
              MERGE
                │
                ▼
       Snowflake Target
```

| Feature | Direct migration | S3 staging |
|---|---|---|
| Implementation | Simpler | More components |
| Intermediate data retention | No explicit landing layer | Yes |
| Replay failed loads | Requires re-extraction or retained staging | Easier |
| Historical snapshots | Additional work | Supported |
| Data auditing | More limited | Easier |
| Large enterprise migration | Supported | Recommended for replayability |
| Additional S3 storage | No user-managed landing layer | Yes |

**My recommendation:** Use direct Glue-to-Snowflake integration for straightforward migrations. Use S3 with Parquet for large enterprise migrations requiring auditing, recovery and replay.

## 2. AWS components required

| AWS service | Purpose |
|---|---|
| AWS Glue | ETL processing |
| AWS Glue Connections | SQL Server and Snowflake connectivity |
| AWS Secrets Manager | Database credentials |
| Amazon S3 | Glue scripts, temporary files and optional staging |
| AWS IAM | Permissions |
| Amazon CloudWatch | Logging and monitoring |
| AWS VPC | Network connectivity |
| AWS Glue Workflow | Job orchestration |
| AWS Step Functions | Optional advanced orchestration |
| AWS DMS | Optional continuous CDC |

## 3. Step 1 — Configure SQL Server connection

Navigate to:

**AWS Glue → Data connections → Create connection**

Select JDBC and configure the SQL Server connection.

| Property | Example |
|---|---|
| Connection name | `sqlserver-connection` |
| Database engine | Microsoft SQL Server |
| Host | `sqlserver.example.com` |
| Port | `1433` |
| Database | `SalesDB` |
| Authentication | SQL Server credentials |
| Secret | AWS Secrets Manager |
| VPC | `migration-vpc` |
| Subnet | Private subnet |

Example JDBC URL:

```text
jdbc:sqlserver://sqlserver.example.com:1433;databaseName=SalesDB;encrypt=true;trustServerCertificate=false
```

### Network connectivity

If SQL Server is on-premises:

```text
On-premises SQL Server
          │
     VPN / Direct Connect
          │
        AWS VPC
          │
     Private Subnet
          │
       AWS Glue
          │
    NAT Gateway or PrivateLink
          │
       Snowflake
```

Ensure that:

- Glue can reach SQL Server on its configured TCP port.
- Glue can reach Snowflake over HTTPS.
- Security groups permit Glue worker communication.
- Glue can access S3 and Secrets Manager.
- SQL Server's TLS certificate is trusted.

[AWS Glue JDBC documentation](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-connect-jdbc-home.html)

## 4. Step 2 — Configure Snowflake connection

Create another AWS Glue connection using the **Snowflake** connector.

| Property | Example |
|---|---|
| Connection name | `snowflake-connection` |
| Snowflake URL | `myorg-myaccount.snowflakecomputing.com` |
| Database | `MIGRATION_DB` |
| Schema | `STAGING` |
| Warehouse | `ETL_WH` |
| Role | `GLUE_ETL_ROLE` |
| Authentication | Key-pair authentication |
| Credentials | AWS Secrets Manager |

AWS Glue supports Snowflake password, OAuth and key-pair authentication. For production, I recommend key-pair authentication or OAuth.

Attach the appropriate connections to your Glue job.

[AWS Glue Snowflake connector documentation](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-connect-snowflake-home.html)

## 5. Step 3 — Prepare Snowflake

Create the database, schemas and compute warehouse.

```sql
CREATE DATABASE IF NOT EXISTS MIGRATION_DB;

CREATE SCHEMA IF NOT EXISTS MIGRATION_DB.STAGING;

CREATE SCHEMA IF NOT EXISTS MIGRATION_DB.PRODUCTION;

CREATE WAREHOUSE IF NOT EXISTS ETL_WH
    WAREHOUSE_SIZE = 'SMALL'
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
```

### SQL Server source table

```sql
CREATE TABLE dbo.Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName NVARCHAR(200),
    Email NVARCHAR(200),
    Country VARCHAR(50),
    Balance DECIMAL(18,2),
    IsActive BIT,
    ModifiedDate DATETIME2
);
```

### Snowflake target table

```sql
CREATE TABLE IF NOT EXISTS
MIGRATION_DB.PRODUCTION.CUSTOMERS (
    CUSTOMERID NUMBER(10,0) NOT NULL,
    CUSTOMERNAME VARCHAR(200),
    EMAIL VARCHAR(200),
    COUNTRY VARCHAR(50),
    BALANCE NUMBER(18,2),
    ISACTIVE BOOLEAN,
    MODIFIEDDATE TIMESTAMP_NTZ,

    PRIMARY KEY (CUSTOMERID)
);
```

### Snowflake staging table

```sql
CREATE TRANSIENT TABLE IF NOT EXISTS
MIGRATION_DB.STAGING.CUSTOMERS_STAGE
LIKE MIGRATION_DB.PRODUCTION.CUSTOMERS;
```

Remember that Snowflake standard tables do not enforce primary key uniqueness.

## 6. SQL Server to Snowflake data type mapping

| SQL Server | Snowflake |
|---|---|
| `TINYINT` | `NUMBER(3,0)` |
| `SMALLINT` | `NUMBER(5,0)` |
| `INT` | `NUMBER(10,0)` |
| `BIGINT` | `NUMBER(19,0)` |
| `BIT` | `BOOLEAN` |
| `DECIMAL(p,s)` | `NUMBER(p,s)` |
| `NUMERIC(p,s)` | `NUMBER(p,s)` |
| `MONEY` | `NUMBER(19,4)` |
| `FLOAT` | `FLOAT` |
| `REAL` | `FLOAT` |
| `CHAR` | `VARCHAR` |
| `VARCHAR` | `VARCHAR` |
| `NVARCHAR` | `VARCHAR` |
| `VARCHAR(MAX)` | `VARCHAR` with suitable size |
| `TEXT` | `VARCHAR` |
| `DATE` | `DATE` |
| `TIME` | `TIME` |
| `DATETIME` | `TIMESTAMP_NTZ` |
| `DATETIME2` | `TIMESTAMP_NTZ` |
| `DATETIMEOFFSET` | `TIMESTAMP_TZ` |
| `UNIQUEIDENTIFIER` | `VARCHAR(36)` |
| `VARBINARY` | `BINARY` |
| `ROWVERSION` | `BINARY(8)` |
| `TIMESTAMP` | `BINARY(8)` |
| `XML` | `VARCHAR` or parsed `VARIANT` |
| JSON stored in `NVARCHAR` | `VARCHAR` or parsed `VARIANT` |

**Important:** SQL Server `TIMESTAMP` is a binary row-version value. It is unrelated to Snowflake's date/time `TIMESTAMP` type.

Also validate timestamp precision, Unicode, decimal precision and large-object sizes during migration.

## 7. Step 4 — AWS Glue PySpark full-load job

The following example uses the native AWS Glue SQL Server and Snowflake connectors.

It assumes the connections, credentials, permissions and staging table have already been configured.

```python
import sys

from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from awsglue.context import GlueContext
from awsglue.job import Job
from awsglue.dynamicframe import DynamicFrame

from pyspark.context import SparkContext
from pyspark.sql.functions import col

# Initialize Glue
args = getResolvedOptions(sys.argv, ["JOB_NAME"])

sc = SparkContext.getOrCreate()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

job = Job(glueContext)
job.init(args["JOB_NAME"], args)

# ---------------------------------------
# 1. Read SQL Server table
# ---------------------------------------

source = glueContext.create_dynamic_frame.from_options(
    connection_type="sqlserver",
    connection_options={
        "useConnectionProperties": "true",
        "connectionName": "sqlserver-connection",
        "dbtable": "dbo.Customers"
    },
    transformation_ctx="sqlserver_source"
)

# ---------------------------------------
# 2. Convert DynamicFrame to DataFrame
# ---------------------------------------

df = source.toDF()

df.printSchema()

# ---------------------------------------
# 3. Transform and map columns
# ---------------------------------------

df = df.select(
    col("CustomerID")
        .cast("decimal(10,0)")
        .alias("CUSTOMERID"),

    col("CustomerName")
        .cast("string")
        .alias("CUSTOMERNAME"),

    col("Email")
        .cast("string")
        .alias("EMAIL"),

    col("Country")
        .cast("string")
        .alias("COUNTRY"),

    col("Balance")
        .cast("decimal(18,2)")
        .alias("BALANCE"),

    col("IsActive")
        .cast("boolean")
        .alias("ISACTIVE"),

    col("ModifiedDate")
        .cast("timestamp")
        .alias("MODIFIEDDATE")
)

# ---------------------------------------
# 4. Convert back to DynamicFrame
# ---------------------------------------

target = DynamicFrame.fromDF(
    df,
    glueContext,
    "snowflake_target"
)

# ---------------------------------------
# 5. Write to Snowflake staging
# ---------------------------------------

glueContext.write_dynamic_frame.from_options(
    frame=target,
    connection_type="snowflake",
    connection_options={
        "connectionName": "snowflake-connection",
        "sfDatabase": "MIGRATION_DB",
        "sfSchema": "STAGING",
        "sfWarehouse": "ETL_WH",
        "sfRole": "GLUE_ETL_ROLE",
        "dbtable": "CUSTOMERS_STAGE"
    },
    transformation_ctx="snowflake_sink"
)

job.commit()
```

This is a full-load example. Run it against an empty staging table. For repeatable production jobs, isolate each batch using a batch ID or a dedicated staging table to prevent duplicate loads.

## 8. Step 5 — Merge staging into production

After Glue successfully loads and validates the staging data, execute a Snowflake `MERGE`.

```sql
MERGE INTO MIGRATION_DB.PRODUCTION.CUSTOMERS AS T
USING MIGRATION_DB.STAGING.CUSTOMERS_STAGE AS S
ON T.CUSTOMERID = S.CUSTOMERID

WHEN MATCHED THEN
UPDATE SET
    T.CUSTOMERNAME = S.CUSTOMERNAME,
    T.EMAIL = S.EMAIL,
    T.COUNTRY = S.COUNTRY,
    T.BALANCE = S.BALANCE,
    T.ISACTIVE = S.ISACTIVE,
    T.MODIFIEDDATE = S.MODIFIEDDATE

WHEN NOT MATCHED THEN
INSERT (
    CUSTOMERID,
    CUSTOMERNAME,
    EMAIL,
    COUNTRY,
    BALANCE,
    ISACTIVE,
    MODIFIEDDATE
)
VALUES (
    S.CUSTOMERID,
    S.CUSTOMERNAME,
    S.EMAIL,
    S.COUNTRY,
    S.BALANCE,
    S.ISACTIVE,
    S.MODIFIEDDATE
);
```

Before merging, verify that each source primary key appears only once in the staging batch.

You can execute this SQL through a Snowflake stored procedure invoked by your orchestration pipeline.

## 9. Incremental migration

For a large database, repeatedly reloading all rows is expensive.

There are four common migration strategies.

| Strategy | Inserts | Updates | Deletes |
|---|---|---|---|
| Full snapshot with reconciliation | Yes | Yes | Yes |
| Increasing primary key | Yes | No | No |
| Modified timestamp | Yes | Yes | No |
| CDC | Yes | Yes | Yes |

### Approach A — Timestamp-based incremental loading

Assume SQL Server maintains a reliable `ModifiedDate` column.

```sql
SELECT *
FROM dbo.Customers
WHERE ModifiedDate >= '2026-01-01T00:00:00'
  AND ModifiedDate <  '2026-01-02T00:00:00';
```

In your Glue job:

```python
from datetime import datetime

# Normally retrieved from a control table
low = datetime(2026, 1, 1)
high = datetime(2026, 1, 2)

query = f"""
SELECT
    CustomerID,
    CustomerName,
    Email,
    Country,
    Balance,
    IsActive,
    ModifiedDate
FROM dbo.Customers
WHERE ModifiedDate >= '{low.isoformat()}'
  AND ModifiedDate < '{high.isoformat()}'
"""

source = glueContext.create_dynamic_frame.from_options(
    connection_type="sqlserver",
    connection_options={
        "useConnectionProperties": "true",
        "connectionName": "sqlserver-connection",
        "dbtable": "dbo.Customers",
        "sampleQuery": query
    },
    transformation_ctx="incremental_source"
)
```

Despite its name, Glue's `sampleQuery` option can execute a custom SQL extraction query.

### Watermark control table

```sql
CREATE TABLE MIGRATION_DB.STAGING.ETL_WATERMARK (
    TABLE_NAME VARCHAR,
    LAST_SUCCESSFUL_WATERMARK TIMESTAMP_NTZ,
    LAST_RUN_TIME TIMESTAMP_NTZ,
    STATUS VARCHAR,
    ROWS_PROCESSED NUMBER
);
```

The workflow becomes:

```text
Read previous watermark
          │
Capture upper watermark
          │
Extract changed SQL Server rows
          │
Load Snowflake staging
          │
Validate batch
          │
MERGE into production
          │
Update watermark
```

Only advance the watermark after a successful merge. For production, account for late commits using an overlap window with deduplication or a source change-tracking mechanism.

### Approach B — AWS Glue Job Bookmarks

Glue job bookmarks can track incremental JDBC extraction using suitable monotonically increasing bookmark keys.

```python
connection_options={
    "useConnectionProperties": "true",
    "connectionName": "sqlserver-connection",
    "dbtable": "dbo.Customers",
    "jobBookmarkKeys": ["CustomerID"],
    "jobBookmarkKeysSortOrder": "asc"
}
```

Enable job bookmarks in the Glue job configuration.

This approach is appropriate for append-only tables with reliable increasing IDs. It will miss updates to existing IDs and physical deletes.

Glue does not support combining JDBC `sampleQuery` with job bookmarks for the same extraction.

## 10. Continuous migration using CDC

For production systems with ongoing inserts, updates and deletes, consider combining AWS DMS with AWS Glue.

```text
          SQL Server
               │
          Transaction Log
               │
               ▼
            AWS DMS
          Full Load + CDC
               │
               ▼
             Amazon S3
          Parquet CDC files
               │
               ▼
            AWS Glue
        Transform / Deduplicate
               │
               ▼
       Snowflake Staging
               │
               ▼
              MERGE
               │
               ▼
       Production Tables
```

Example CDC records:

| OP | CUSTOMERID | CUSTOMERNAME | BALANCE |
|---|---:|---|---:|
| I | 101 | John | 500 |
| U | 102 | Anna | 750 |
| D | 103 | Mike | 0 |

After ordering and deduplicating CDC events to obtain the latest applicable state per key, use:

```sql
MERGE INTO CUSTOMERS T
USING CUSTOMERS_CDC_STAGE S
ON T.CUSTOMERID = S.CUSTOMERID

WHEN MATCHED AND S.OP = 'D' THEN
    DELETE

WHEN MATCHED AND S.OP IN ('I', 'U') THEN
    UPDATE SET
        T.CUSTOMERNAME = S.CUSTOMERNAME,
        T.BALANCE = S.BALANCE

WHEN NOT MATCHED AND S.OP IN ('I', 'U') THEN
    INSERT (
        CUSTOMERID,
        CUSTOMERNAME,
        BALANCE
    )
    VALUES (
        S.CUSTOMERID,
        S.CUSTOMERNAME,
        S.BALANCE
    );
```

This simplified example assumes full row images for updates and correctly ordered CDC batches.

If you want a Glue-only solution, Glue can also query SQL Server CDC change tables directly, provided CDC is enabled and you implement reliable LSN checkpointing.

## 11. Migrating hundreds of tables

Avoid creating a separate Glue script for every table.

Use a **metadata-driven migration framework**.

### Configuration table

| Source table | Target table | Load type | Primary key | Watermark |
|---|---|---|---|---|
| dbo.Customers | CUSTOMERS | Incremental | CustomerID | ModifiedDate |
| dbo.Orders | ORDERS | Incremental | OrderID | UpdatedAt |
| dbo.Products | PRODUCTS | Full | ProductID | — |
| dbo.Countries | COUNTRIES | Full | CountryID | — |
| dbo.Transactions | TRANSACTIONS | CDC | TransactionID | LSN |

Parameterize the Glue job:

```python
args = getResolvedOptions(
    sys.argv,
    [
        "JOB_NAME",
        "SOURCE_TABLE",
        "TARGET_TABLE",
        "LOAD_TYPE",
        "PRIMARY_KEY",
        "WATERMARK_COLUMN"
    ]
)
```

Orchestrate execution using AWS Step Functions or Glue Workflows.

```text
          Migration Controller
                    │
           Read configuration
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
   Glue Job      Glue Job     Glue Job
   Customers     Orders       Products
       │            │            │
       └────────────┼────────────┘
                    ▼
             Data Validation
                    │
                    ▼
              Audit Logging
                    │
                    ▼
              Notifications
```

Limit concurrency according to SQL Server's ability to handle simultaneous extraction queries.

## 12. Performance optimization for large tables

### Parallel JDBC extraction

By default, a JDBC extraction may become a bottleneck.

AWS Glue supports partitioned JDBC reads.

```python
source = glueContext.create_dynamic_frame.from_options(
    connection_type="sqlserver",
    connection_options={
        "useConnectionProperties": "true",
        "connectionName": "sqlserver-connection",
        "dbtable": "dbo.Orders",
        "hashfield": "OrderID",
        "hashpartitions": "8"
    },
    transformation_ctx="orders_source"
)
```

Conceptually:

```text
            SQL Server Orders
                    │
     ┌────┬────┬────┼────┬────┬────┬────┐
     ▼    ▼    ▼    ▼    ▼    ▼    ▼    ▼
    P1   P2   P3   P4   P5   P6   P7   P8
     │    │    │    │    │    │    │    │
     └────┴────┴────┼────┴────┴────┴────┘
                    ▼
               Glue Spark
                    │
                    ▼
                Snowflake
```

### Additional recommendations

- Use a well-distributed partition column.
- Push filters and column selection into SQL Server.
- Avoid unnecessary `df.collect()` and `df.toPandas()`.
- Use Parquet with compression for S3 staging.
- Avoid producing thousands of small files.
- Use bulk loading instead of row-by-row inserts.
- Monitor CPU and I/O pressure on SQL Server.
- Establish a consistent source snapshot when migrating actively changing tables.
- Avoid `NOLOCK` for migration extracts requiring accurate results.

## 13. Data validation after migration

Always reconcile source and target data using the same logical snapshot.

### Row count

SQL Server:

```sql
SELECT COUNT_BIG(*)
FROM dbo.Customers;
```

Snowflake:

```sql
SELECT COUNT(*)
FROM MIGRATION_DB.PRODUCTION.CUSTOMERS;
```

### Aggregate validation

```sql
SELECT
    COUNT(*) AS row_count,
    COUNT(DISTINCT CustomerID) AS distinct_ids,
    MIN(CustomerID) AS min_id,
    MAX(CustomerID) AS max_id,
    SUM(Balance) AS total_balance,
    MIN(ModifiedDate) AS min_date,
    MAX(ModifiedDate) AS max_date
FROM Customers;
```

### Duplicate detection

```sql
SELECT
    CUSTOMERID,
    COUNT(*) AS CNT
FROM MIGRATION_DB.PRODUCTION.CUSTOMERS
GROUP BY CUSTOMERID
HAVING COUNT(*) > 1;
```

### Validation checklist

| Validation | Purpose |
|---|---|
| Row counts | Detect missing or additional rows |
| Distinct primary keys | Detect duplicates |
| NULL counts | Detect conversion problems |
| SUM and AVG | Validate numeric values |
| MIN and MAX | Validate boundaries |
| Row-level normalized hashes | Detect content differences |
| Foreign key validation | Detect orphan records |
| Unicode validation | Detect encoding problems |
| Timestamp validation | Detect precision and timezone problems |

## 14. What about SQL Server stored procedures and other objects?

AWS Glue primarily handles data extraction and transformation. A complete database migration also requires object conversion.

| SQL Server object | Snowflake equivalent |
|---|---|
| Tables | Standard or Hybrid Tables |
| T-SQL stored procedures | Snowflake Scripting or Snowpark Python |
| Views | Snowflake Views |
| SQL Server Agent Jobs | Snowflake Tasks or Glue Workflows |
| SSIS packages | AWS Glue jobs |
| Clustered indexes | Evaluate Snowflake clustering |
| Nonclustered indexes | Evaluate Search Optimization |
| Identity columns | IDENTITY or sequences |
| Triggers | Redesign using Streams, Tasks or application logic |
| Partitioned tables | Automatic micro-partitioning and optional clustering |
| CDC | AWS DMS or SQL Server CDC extraction |
| Database deployment | Snowflake DCM |

Do not automatically recreate every SQL Server index as a Snowflake clustering key. Evaluate the actual analytical query workload first.

## 15. Recommended production migration strategy

I would implement the migration in six phases.

| Phase | Activities |
|---|---|
| 1. Assessment | Inventory tables, sizes, dependencies and data types |
| 2. Schema conversion | Generate Snowflake DDL and deploy using DCM |
| 3. Initial load | Parallel extraction using Glue and Parquet |
| 4. Incremental synchronization | CDC or watermark-based Glue jobs |
| 5. Validation | Reconcile counts, aggregates and individual records |
| 6. Cutover | Complete final synchronization, validate and switch consumers |

For a large production migration, my preferred architecture would be:

```text
           Microsoft SQL Server
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
       AWS Glue              AWS DMS
       Full Load               CDC
          │                     │
          └──────────┬──────────┘
                     ▼
                  Amazon S3
                   Parquet
                     │
                  AWS Glue
               Transformation
                     │
                     ▼
              Snowflake RAW
                     │
                MERGE / Tasks
                     │
                     ▼
           Snowflake Production
                     │
                     ▼
              BI / Analytics
```

The initial snapshot and CDC starting position must be coordinated to avoid gaps or duplicate changes.

**AWS Glue handles the data processing, AWS DMS optionally handles transaction-log-based change capture, and Snowflake handles the analytical storage and downstream transformations.**

The code examples are implementation templates. They have not been executed against your SQL Server or Snowflake environment.


# Implementing CDC from SQL Server to Snowflake using AWS Glue without AWS DMS

You can implement **Change Data Capture (CDC) using SQL Server's native CDC functionality, AWS Glue PySpark, and Snowflake MERGE**, without AWS DMS, Kafka or Debezium.

The key is to use SQL Server's **Log Sequence Number (LSN)** as a watermark for incremental extraction.

This approach captures:

- INSERT operations
- UPDATE operations
- DELETE operations
- Multiple changes to the same record
- Transaction commit ordering through LSNs
- Recovery from failed ETL jobs

## 1. Architecture

```text
                Microsoft SQL Server
        ┌─────────────────────────────────┐
        │                                 │
        │         dbo.Customers           │
        │               │                 │
        │        Transaction Log          │
        │               │                 │
        │       SQL Server CDC Job        │
        │               │                 │
        │     cdc.dbo_Customers_CT        │
        │                                 │
        └───────────────┬─────────────────┘
                        │
                       JDBC
                        │
                        ▼
              ┌───────────────────┐
              │     AWS Glue      │◄─────────────┐
              │                   │              │
              │ Read previous LSN │              │
              │ Get maximum LSN   │              │
              │ Extract changes   │              │
              │ Transform data    │              │
              └─────────┬─────────┘              │
                        │                        │
                 Snowflake Connector             │
                        │                        │
                        ▼                        │
          ┌──────────────────────────────┐       │
          │          Snowflake           │       │
          │                              │       │
          │      CUSTOMERS_STAGE         │       │
          │             │                │       │
          │           MERGE              │       │
          │             │                │       │
          │         CUSTOMERS            │       │
          │                              │       │
          │       CDC_CONTROL ────────────┼───────┘
          │       CDC_AUDIT              │
          └──────────────────────────────┘
```

AWS Glue can be scheduled every 5, 10, 15 or 60 minutes, depending on your latency requirements.

This is a **micro-batch CDC architecture**.

## 2. SQL Server incremental extraction options

Before implementing CDC, compare the available alternatives.

| Feature | ModifiedDate | ROWVERSION | Change Tracking | Native CDC |
|---|---|---|---|---|
| Captures INSERT | Yes | Yes | Yes | Yes |
| Captures UPDATE | Yes | Yes | Yes | Yes |
| Captures DELETE | No | No | Yes | Yes |
| Captures previous values | No | No | No | Yes |
| Captures multiple changes per row | No | No | No | Yes |
| Transaction log-based change capture | No | No | No | Yes |
| Requires dedicated change tables | No | No | Internal | Yes |
| Requires application changes | Possibly | Possibly | No | No |
| Suitable for full CDC | Limited | Limited | Partial | Excellent |

For this implementation, I recommend **SQL Server native CDC with LSN-based checkpointing**.

## 3. Step 1 — Enable CDC in SQL Server

Assume an existing database called `SalesDB`.

### Enable CDC at database level

```sql
USE SalesDB;
GO

EXEC sys.sp_cdc_enable_db;
GO
```

Verify:

```sql
SELECT
    name,
    is_cdc_enabled
FROM sys.databases
WHERE name = 'SalesDB';
```

### Source table

```sql
CREATE TABLE dbo.Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName NVARCHAR(200),
    Email NVARCHAR(200),
    Country VARCHAR(50),
    Balance DECIMAL(18,2),
    ModifiedDate DATETIME2
);
```

### Enable CDC at table level

```sql
EXEC sys.sp_cdc_enable_table
    @source_schema = N'dbo',
    @source_name = N'Customers',
    @role_name = N'cdc_reader',
    @supports_net_changes = 1;
GO
```

Grant the Glue database user membership in the CDC gating role and the required source-column permissions.

For a conventional self-managed SQL Server installation, ensure SQL Server Agent is running so that CDC capture and cleanup jobs operate correctly.

### Verify CDC configuration

```sql
SELECT
    name,
    is_tracked_by_cdc
FROM sys.tables
WHERE name = 'Customers';
```

```sql
EXEC sys.sp_cdc_help_change_data_capture;
```

SQL Server creates CDC objects including:

```text
cdc.dbo_Customers_CT
cdc.fn_cdc_get_all_changes_dbo_Customers
cdc.fn_cdc_get_net_changes_dbo_Customers
cdc.lsn_time_mapping
```

The default capture instance name is `dbo_Customers`.

## 4. Step 2 — Understand the CDC change table

Execute some test transactions.

```sql
INSERT INTO dbo.Customers
VALUES (
    101,
    'John',
    'john@gmail.com',
    'USA',
    1000,
    SYSDATETIME()
);
```

```sql
UPDATE dbo.Customers
SET Balance = 1500,
    ModifiedDate = SYSDATETIME()
WHERE CustomerID = 101;
```

```sql
DELETE FROM dbo.Customers
WHERE CustomerID = 101;
```

After SQL Server CDC processes the transaction log, inspect the change table.

```sql
SELECT *
FROM cdc.dbo_Customers_CT
ORDER BY __$start_lsn, __$seqval, __$operation;
```

Illustrative output:

| LSN | Operation | CustomerID | Balance |
|---|---:|---:|---:|
| LSN100 | 2 | 101 | 1000 |
| LSN101 | 3 | 101 | 1000 |
| LSN101 | 4 | 101 | 1500 |
| LSN102 | 1 | 101 | 1500 |

### CDC metadata columns

| Column | Description |
|---|---|
| `__$start_lsn` | Transaction commit LSN |
| `__$end_lsn` | Reserved metadata field |
| `__$seqval` | Sequence value within a transaction |
| `__$operation` | Type of change |
| `__$update_mask` | Bitmap identifying changed columns |

### CDC operation codes

| `__$operation` | Meaning |
|---:|---|
| 1 | DELETE |
| 2 | INSERT |
| 3 | UPDATE — before image |
| 4 | UPDATE — after image |

These codes apply to the change table and all-changes function. The net-changes function also supports operation code `5`, described below.

## 5. Step 3 — Understand LSN-based extraction

An LSN is a binary value identifying a position in SQL Server's transaction log.

SQL Server provides several useful CDC functions.

| Function | Purpose |
|---|---|
| `sys.fn_cdc_get_min_lsn()` | Earliest available LSN for the capture instance |
| `sys.fn_cdc_get_max_lsn()` | Highest LSN processed by CDC |
| `sys.fn_cdc_increment_lsn()` | Next LSN after a specified LSN |
| `sys.fn_cdc_map_lsn_to_time()` | Convert LSN to commit time |
| `sys.fn_cdc_map_time_to_lsn()` | Find LSN corresponding to a time |
| `cdc.fn_cdc_get_all_changes_*()` | Return individual changes |
| `cdc.fn_cdc_get_net_changes_*()` | Return net changes per key |

### Get minimum and maximum LSN

```sql
SELECT
    sys.fn_cdc_get_min_lsn('dbo_Customers') AS min_lsn,
    sys.fn_cdc_get_max_lsn() AS max_lsn;
```

### Convert LSN to hexadecimal text

LSNs are `BINARY(10)` values.

For easier transfer between SQL Server, Glue and Snowflake, store them as fixed-length hexadecimal strings.

```sql
SELECT
    CONVERT(
        VARCHAR(22),
        sys.fn_cdc_get_max_lsn(),
        1
    ) AS max_lsn;
```

Example:

```text
0x00000027000000AB0003
```

### Incremental extraction algorithm

```text
Run 1
--------------------------------
FROM LSN = 100
TO   LSN = 200
Save checkpoint = 200

Run 2
--------------------------------
FROM LSN = increment(200)
TO   LSN = 350
Save checkpoint = 350

Run 3
--------------------------------
FROM LSN = increment(350)
TO   LSN = 480
Save checkpoint = 480
```

The numbers above are simplified for illustration.

**SQL Server CDC query boundaries are inclusive.** Always use `sys.fn_cdc_increment_lsn()` to calculate the next lower boundary.

[Microsoft CDC query documentation](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/work-with-change-data-sql-server?view=sql-server-ver17)

## 6. Step 4 — All changes vs. net changes

SQL Server provides two different CDC extraction strategies.

### Option A — Get all changes

```sql
DECLARE @from_lsn BINARY(10);
DECLARE @to_lsn BINARY(10);

SET @from_lsn =
    sys.fn_cdc_get_min_lsn('dbo_Customers');

SET @to_lsn =
    sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_all_changes_dbo_Customers(
    @from_lsn,
    @to_lsn,
    'all update old'
);
```

Suppose a customer balance changes three times.

| CustomerID | Operation | Balance |
|---:|---|---:|
| 101 | INSERT | 100 |
| 101 | UPDATE | 200 |
| 101 | UPDATE | 300 |
| 101 | UPDATE | 400 |

All changes are available.

Use this approach for:

- Audit history.
- Slowly Changing Dimension Type 2.
- Event history.
- Historical reconstruction.

### Option B — Get net changes

```sql
DECLARE @from_lsn BINARY(10);
DECLARE @to_lsn BINARY(10);

SET @from_lsn =
    sys.fn_cdc_get_min_lsn('dbo_Customers');

SET @to_lsn =
    sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_net_changes_dbo_Customers(
    @from_lsn,
    @to_lsn,
    'all with merge'
);
```

Result:

| CustomerID | Operation | Balance |
|---:|---:|---:|
| 101 | 5 | 400 |

With the `'all with merge'` option, SQL Server returns the following operation codes:

| Code | Meaning | Snowflake action |
|---:|---|---|
| 1 | DELETE | DELETE |
| 5 | INSERT or UPDATE | UPSERT |

**For replicating the current state of SQL Server tables into Snowflake, I recommend `get_net_changes` with `'all with merge'`.**

This simplifies the downstream MERGE and avoids sending intermediate updates that are unnecessary for a current-state replica.

[Microsoft net changes documentation](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/cdc-fn-cdc-get-net-changes-capture-instance-transact-sql?view=sql-server-ver17)

## 7. Step 5 — Create Snowflake tables

### Production table

```sql
CREATE TABLE IF NOT EXISTS CUSTOMERS (
    CUSTOMERID NUMBER(10,0) NOT NULL,
    CUSTOMERNAME VARCHAR(200),
    EMAIL VARCHAR(200),
    COUNTRY VARCHAR(50),
    BALANCE NUMBER(18,2),
    MODIFIEDDATE TIMESTAMP_NTZ,
    PRIMARY KEY (CUSTOMERID)
);
```

### CDC staging table

```sql
CREATE TRANSIENT TABLE IF NOT EXISTS CUSTOMERS_CDC_STAGE (
    CUSTOMERID NUMBER(10,0),
    CUSTOMERNAME VARCHAR(200),
    EMAIL VARCHAR(200),
    COUNTRY VARCHAR(50),
    BALANCE NUMBER(18,2),
    MODIFIEDDATE TIMESTAMP_NTZ,

    CDC_OPERATION NUMBER,
    CDC_LSN VARCHAR(22),
    BATCH_ID VARCHAR(36)
);
```

### CDC control table

```sql
CREATE TABLE IF NOT EXISTS CDC_CONTROL (
    SOURCE_TABLE VARCHAR NOT NULL,
    CAPTURE_INSTANCE VARCHAR NOT NULL,
    LAST_LSN VARCHAR(22),
    LAST_BATCH_ID VARCHAR(36),
    LAST_SUCCESS_TIME TIMESTAMP_LTZ,
    STATUS VARCHAR,
    PRIMARY KEY (SOURCE_TABLE)
);
```

Initialize the control record once:

```sql
INSERT INTO CDC_CONTROL (
    SOURCE_TABLE,
    CAPTURE_INSTANCE,
    LAST_LSN,
    STATUS
)
VALUES (
    'dbo.Customers',
    'dbo_Customers',
    NULL,
    'INITIAL_LOAD_REQUIRED'
);
```

### CDC audit table

```sql
CREATE TABLE IF NOT EXISTS CDC_AUDIT (
    BATCH_ID VARCHAR(36),
    SOURCE_TABLE VARCHAR,
    FROM_LSN VARCHAR(22),
    TO_LSN VARCHAR(22),
    ROWS_EXTRACTED NUMBER,
    START_TIME TIMESTAMP_LTZ,
    END_TIME TIMESTAMP_LTZ,
    STATUS VARCHAR,
    ERROR_MESSAGE VARCHAR
);
```

## 8. Step 6 — Initial full load

This is a critical part of CDC implementation.

Enabling SQL Server CDC does not automatically capture all existing rows.

You must perform an initial snapshot.

### Recommended sequence

```text
1. Enable SQL Server CDC
             │
2. Capture starting LSN (L0)
             │
3. Extract existing SQL Server data
             │
4. Load Snowflake target
             │
5. Validate initial load
             │
6. Save L0 as initial checkpoint
             │
7. Extract CDC changes after L0
             │
8. MERGE into Snowflake
```

Capture `L0` **before** starting the full extraction.

Changes occurring during the initial load can then be replayed.

Use a consistent source snapshot or a controlled write pause for the initial extraction. Ensure CDC retention is long enough to cover the entire initial migration and catch-up period.

For a strict point-in-time baseline, coordinate the snapshot and CDC boundary carefully, then validate the resulting replica before publishing it to consumers.

## 9. Step 7 — AWS Glue PySpark implementation

The following implementation uses:

- AWS Glue SQL Server JDBC connection.
- AWS Glue native Snowflake connector.
- Snowflake Python connector for control queries and transactional MERGE.
- AWS Secrets Manager for Snowflake control connection credentials.
- Application-managed LSN checkpoints.

### Glue job configuration

| Parameter | Value |
|---|---|
| Glue version | 4.0 or later |
| Job type | Spark |
| Language | Python |
| Job bookmarks | Disabled |
| Maximum concurrent runs | 1 |
| SQL Server connection | `sqlserver-connection` |
| Snowflake connection | `snowflake-connection` |
| Additional Python module | `snowflake-connector-python` |

Use a compatible, pinned connector version validated against your Glue runtime.

### 9.1 Initialize the job

```python
import sys
import json
import uuid
import re
import boto3
import snowflake.connector

from awsglue.context import GlueContext
from awsglue.job import Job
from awsglue.utils import getResolvedOptions
from awsglue.dynamicframe import DynamicFrame

from pyspark.context import SparkContext
from pyspark.sql.functions import col, lit
from pyspark import StorageLevel

args = getResolvedOptions(sys.argv, ["JOB_NAME"])

sc = SparkContext.getOrCreate()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

job = Job(glueContext)
job.init(args["JOB_NAME"], args)

batch_id = str(uuid.uuid4())

source_table = "dbo.Customers"
capture_instance = "dbo_Customers"
```

### 9.2 Connect to Snowflake

This example assumes a Secrets Manager JSON secret containing valid Snowflake Python connector arguments, including the database, schema, warehouse, account and authentication settings.

```python
def get_snowflake_connection():

    client = boto3.client("secretsmanager")

    response = client.get_secret_value(
        SecretId="snowflake-control-secret"
    )

    config = json.loads(response["SecretString"])

    return snowflake.connector.connect(**config)


sf_conn = get_snowflake_connection()
cursor = sf_conn.cursor()
```

For production, use key-pair or OAuth authentication with a dedicated least-privilege service identity.

### 9.3 Read the previous LSN

```python
cursor.execute("""
    SELECT LAST_LSN
    FROM CDC_CONTROL
    WHERE SOURCE_TABLE = %s
""", (source_table,))

rows = cursor.fetchall()

if len(rows) != 1:
    raise RuntimeError("Expected exactly one CDC control row")

last_lsn = rows[0][0]

if last_lsn is None:
    raise RuntimeError("Initial full load required")

if not re.fullmatch(r"0x[0-9A-Fa-f]{20}", last_lsn):
    raise ValueError("Invalid checkpoint LSN")

print("Previous LSN:", last_lsn)
```

### 9.4 Create a reusable SQL Server extraction function

```python
def read_sqlserver(query):

    return glueContext.create_dynamic_frame.from_options(
        connection_type="sqlserver",
        connection_options={
            "useConnectionProperties": "true",
            "connectionName": "sqlserver-connection",
            "dbtable": "dbo.Customers",
            "sampleQuery": query
        }
    ).toDF()
```

AWS Glue's `sampleQuery` option allows a custom SQL query to execute against the JDBC source.

[AWS Glue JDBC connection options](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-connect-jdbc-home.html)

### 9.5 Get the CDC extraction boundaries

```python
boundary_query = f"""
SELECT
    CONVERT(
        VARCHAR(22),
        sys.fn_cdc_get_min_lsn('dbo_Customers'),
        1
    ) AS MIN_LSN,

    CONVERT(
        VARCHAR(22),
        sys.fn_cdc_get_max_lsn(),
        1
    ) AS MAX_LSN,

    CONVERT(
        VARCHAR(22),
        sys.fn_cdc_increment_lsn(
            CONVERT(BINARY(10), '{last_lsn}', 1)
        ),
        1
    ) AS FROM_LSN
"""

boundary = read_sqlserver(boundary_query).first()

min_lsn = boundary["MIN_LSN"]
max_lsn = boundary["MAX_LSN"]
from_lsn = boundary["FROM_LSN"]

print("Minimum LSN:", min_lsn)
print("Maximum LSN:", max_lsn)
print("From LSN:", from_lsn)
```

Validate the CDC window.

```python
def lsn_value(value):

    if not value or not re.fullmatch(
        r"0x[0-9A-Fa-f]{20}", value
    ):
        raise ValueError(f"Invalid LSN: {value}")

    return int(value, 16)


if lsn_value(min_lsn) == 0:
    raise RuntimeError(
        "Capture instance unavailable or inaccessible"
    )

if lsn_value(last_lsn) > lsn_value(max_lsn):
    raise RuntimeError(
        "Source LSN moved backwards; investigate source reset"
    )

if lsn_value(from_lsn) < lsn_value(min_lsn):
    raise RuntimeError(
        "CDC retention gap detected. Reinitialization required."
    )
```

### 9.6 Extract CDC changes

```python
cdc_query = f"""
SELECT
    CustomerID AS CUSTOMERID,
    CustomerName AS CUSTOMERNAME,
    Email AS EMAIL,
    Country AS COUNTRY,
    Balance AS BALANCE,
    ModifiedDate AS MODIFIEDDATE,

    __$operation AS CDC_OPERATION,

    CONVERT(
        VARCHAR(22),
        __$start_lsn,
        1
    ) AS CDC_LSN

FROM cdc.fn_cdc_get_net_changes_dbo_Customers(
    CONVERT(BINARY(10), '{from_lsn}', 1),
    CONVERT(BINARY(10), '{max_lsn}', 1),
    'all with merge'
)
"""
```

Only execute the query if an extractable interval exists.

```python
has_window = (
    lsn_value(from_lsn) <= lsn_value(max_lsn)
)

if has_window:

    df = read_sqlserver(cdc_query)

    df = df.withColumn(
        "BATCH_ID",
        lit(batch_id)
    )

    df = df.persist(StorageLevel.MEMORY_AND_DISK)

    row_count = df.count()

    print("Changes extracted:", row_count)
```

Using `persist()` avoids unnecessary repeated SQL Server reads for normal Spark actions.

### 9.7 Write CDC changes to Snowflake staging

```python
if has_window and row_count > 0:

    dynamic_frame = DynamicFrame.fromDF(
        df,
        glueContext,
        "cdc_changes"
    )

    glueContext.write_dynamic_frame.from_options(
        frame=dynamic_frame,
        connection_type="snowflake",
        connection_options={
            "connectionName": "snowflake-connection",
            "sfDatabase": "MIGRATION_DB",
            "sfSchema": "PUBLIC",
            "sfWarehouse": "ETL_WH",
            "sfRole": "GLUE_ETL_ROLE",
            "dbtable": "CUSTOMERS_CDC_STAGE"
        },
        transformation_ctx="snowflake_cdc_sink"
    )

    df.unpersist()
```

Each execution receives its own unique `BATCH_ID`.

This allows staging data from failed runs to remain isolated from subsequent attempts.

## 10. Step 8 — Transactional Snowflake MERGE

The most important reliability rule is:

**The target MERGE and the LSN checkpoint update must commit in the same Snowflake transaction.**

### Snowflake MERGE statement

```python
merge_sql = """
MERGE INTO CUSTOMERS AS T

USING (
    SELECT *
    FROM CUSTOMERS_CDC_STAGE
    WHERE BATCH_ID = %s
) AS S

ON T.CUSTOMERID = S.CUSTOMERID

WHEN MATCHED
    AND S.CDC_OPERATION = 1
THEN DELETE

WHEN MATCHED
    AND S.CDC_OPERATION = 5
THEN UPDATE SET
    T.CUSTOMERNAME = S.CUSTOMERNAME,
    T.EMAIL = S.EMAIL,
    T.COUNTRY = S.COUNTRY,
    T.BALANCE = S.BALANCE,
    T.MODIFIEDDATE = S.MODIFIEDDATE

WHEN NOT MATCHED
    AND S.CDC_OPERATION = 5
THEN INSERT (
    CUSTOMERID,
    CUSTOMERNAME,
    EMAIL,
    COUNTRY,
    BALANCE,
    MODIFIEDDATE
)
VALUES (
    S.CUSTOMERID,
    S.CUSTOMERNAME,
    S.EMAIL,
    S.COUNTRY,
    S.BALANCE,
    S.MODIFIEDDATE
)
"""
```

### Validate staging and commit

```python
try:

    if has_window:

        cursor.execute("""
            SELECT
                COUNT(*),
                COUNT(DISTINCT CUSTOMERID)
            FROM CUSTOMERS_CDC_STAGE
            WHERE BATCH_ID = %s
        """, (batch_id,))

        staged_count, distinct_count = cursor.fetchone()

        if staged_count != row_count:
            raise RuntimeError("Staging row count mismatch")

        if staged_count != distinct_count:
            raise RuntimeError("Duplicate or NULL customer keys")

        cursor.execute("BEGIN")

        if row_count > 0:
            cursor.execute(
                merge_sql,
                (batch_id,)
            )

        cursor.execute("""
            UPDATE CDC_CONTROL
            SET
                LAST_LSN = %s,
                LAST_BATCH_ID = %s,
                LAST_SUCCESS_TIME = CURRENT_TIMESTAMP(),
                STATUS = 'SUCCESS'
            WHERE SOURCE_TABLE = %s
              AND LAST_LSN = %s
        """, (
            max_lsn,
            batch_id,
            source_table,
            last_lsn
        ))

        if cursor.rowcount != 1:
            raise RuntimeError(
                "Checkpoint changed during execution"
            )

        cursor.execute("COMMIT")

        print("CDC batch committed:", batch_id)

    else:

        print("No new CDC interval available")

except Exception:

    cursor.execute("ROLLBACK")
    raise

finally:

    cursor.close()
    sf_conn.close()

job.commit()
```

Even when an interval contains zero changes for this particular table, advance its checkpoint after successful extraction and validation.

The Snowflake control connection must use the same database and schema as the staging and target tables.

[Snowflake transaction documentation](https://docs.snowflake.com/en/sql-reference/transactions)

## 11. Complete CDC execution example

### Initial Snowflake data

| CustomerID | Name | Balance |
|---:|---|---:|
| 101 | John | 1000 |
| 102 | Mike | 2000 |
| 103 | Anna | 3000 |

### Changes in SQL Server

```sql
UPDATE dbo.Customers
SET Balance = 1500
WHERE CustomerID = 101;
```

```sql
DELETE FROM dbo.Customers
WHERE CustomerID = 102;
```

```sql
INSERT INTO dbo.Customers
VALUES (
    104,
    'David',
    'david@gmail.com',
    'USA',
    4000,
    SYSDATETIME()
);
```

### Glue extracts net CDC changes

| CDC_OPERATION | CustomerID | Name | Balance |
|---:|---:|---|---:|
| 5 | 101 | John | 1500 |
| 1 | 102 | Mike | 2000 |
| 5 | 104 | David | 4000 |

### Snowflake after MERGE

| CustomerID | Name | Balance |
|---:|---|---:|
| 101 | John | 1500 |
| 103 | Anna | 3000 |
| 104 | David | 4000 |

The Snowflake table now reflects the source changes.

## 12. Failure recovery and idempotency

Consider the following scenario:

```text
Previous checkpoint = LSN 100

Extract changes 101–200       SUCCESS
Write Snowflake staging       SUCCESS
Execute MERGE                 SUCCESS
Update checkpoint             FAILURE
```

Because the MERGE and checkpoint update are in the same transaction:

```text
ROLLBACK
    │
    ├── Target changes rolled back
    └── Checkpoint remains at 100
```

The next Glue execution can safely extract the outstanding changes again.

| Failure scenario | Recovery |
|---|---|
| JDBC extraction failure | Retry from previous checkpoint |
| Glue job failure | Retry from previous checkpoint |
| Partial staging load | Ignore failed batch ID |
| MERGE failure | Roll back transaction |
| Checkpoint update failure | Roll back transaction |
| Failure after successful commit | Resume from committed checkpoint |
| CDC retention expired | Stop and reinitialize |
| Duplicate execution | Prevent concurrent runs and validate checkpoint |

This provides replay-safe, effectively-once application of current-state changes when the checkpointing, staging and concurrency assumptions hold.

## 13. CDC retention management

This is one of the most important operational considerations.

SQL Server periodically deletes old CDC records.

Inspect the CDC jobs:

```sql
EXEC sys.sp_cdc_help_jobs;
```

For example, configure a seven-day cleanup retention period:

```sql
EXEC sys.sp_cdc_change_job
    @job_type = N'cleanup',
    @retention = 10080;
```

`10080` minutes equals seven days.

Select a retention period based on the longest expected outage, initial load duration, recovery time and available SQL Server storage.

### Retention gap example

```text
Available SQL Server CDC records:

LSN 500 ───────────────────── LSN 900
   ▲
   │
Minimum available LSN

Snowflake checkpoint = LSN 300
```

Changes between the checkpoint and the retained history have been lost from the CDC source.

**Do not silently reset the checkpoint to LSN 500.** That would introduce missing records into Snowflake.

Stop the pipeline, alert the operator and perform a controlled resynchronization.

## 14. Optional architecture with S3 staging

For enterprise implementations, I generally prefer retaining extracted CDC batches in S3.

```text
           SQL Server CDC
                  │
                JDBC
                  │
                  ▼
           AWS Glue Job 1
             Extraction
                  │
                  ▼
              Amazon S3
             CDC Parquet
                  │
                  ▼
           AWS Glue Job 2
           Transformation
                  │
                  ▼
         Snowflake Staging
                  │
                MERGE
                  │
                  ▼
         Snowflake Target
```

Example S3 directory structure:

```text
s3://company-cdc/
    sqlserver/
        SalesDB/
            Customers/
                year=2026/
                    month=01/
                        day=15/
                            batch_id=abc123/
                                part-0000.parquet
                                part-0001.parquet
```

Glue code:

```python
s3_path = (
    "s3://company-cdc/sqlserver/"
    f"SalesDB/Customers/batch_id={batch_id}/"
)

df.write \
    .mode("errorifexists") \
    .option("compression", "snappy") \
    .parquet(s3_path)
```

Maintain a manifest containing the LSN range, batch ID, row count and extraction status.

With separate extraction and loading jobs, maintain **two checkpoints**.

| Checkpoint | Meaning |
|---|---|
| `LAST_EXTRACTED_LSN` | Successfully persisted to S3 |
| `LAST_APPLIED_LSN` | Successfully merged into Snowflake |

This allows extraction to continue even during a Snowflake outage.

However, storing net changes preserves only the final state per key per batch. Use all-changes extraction if you need complete historical event retention.

## 15. Scaling to hundreds of SQL Server tables

Use a metadata-driven Glue framework.

### Configuration table

| Source | Capture instance | Target | Primary key | Strategy |
|---|---|---|---|---|
| dbo.Customers | dbo_Customers | CUSTOMERS | CustomerID | NET |
| dbo.Orders | dbo_Orders | ORDERS | OrderID | NET |
| dbo.Products | dbo_Products | PRODUCTS | ProductID | NET |
| dbo.Payments | dbo_Payments | PAYMENTS | PaymentID | ALL |
| dbo.Inventory | dbo_Inventory | INVENTORY | ProductID, LocationID | NET |

### Parameterized Glue job

```python
args = getResolvedOptions(
    sys.argv,
    [
        "JOB_NAME",
        "SOURCE_TABLE",
        "CAPTURE_INSTANCE",
        "TARGET_TABLE",
        "PRIMARY_KEYS",
        "CDC_MODE"
    ]
)
```

Validate metadata-driven SQL identifiers against an allowlist before constructing extraction queries.

### Orchestration

```text
             EventBridge Scheduler
                      │
                      ▼
              AWS Step Functions
                      │
              Read CDC metadata
                      │
                 Map State
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
    Glue Job       Glue Job       Glue Job
    Customers      Orders         Products
       │              │              │
       └──────────────┼──────────────┘
                      ▼
                 Validation
                      │
                 Audit Logging
                      │
                 Notifications
```

For related tables requiring transaction-level consistency, capture a common upper LSN for the source database and apply related batches in one coordinated Snowflake transaction. Independent table jobs otherwise provide eventual consistency across tables.

## 16. Performance considerations

The example uses Glue's JDBC `sampleQuery`, which normally executes using a single executor.

For high-volume CDC:

- Extract smaller, bounded LSN intervals.
- Avoid splitting changes belonging to the same commit LSN.
- Evaluate SQL Server CPU and transaction log pressure.
- Consider partitioned JDBC extraction for large batches.
- Avoid repeated full scans of CDC records.
- Monitor CDC capture latency.
- Monitor the age of the oldest unprocessed checkpoint.
- Retain failed batches for troubleshooting.
- Periodically clean up successfully applied staging batches.
- Monitor schema changes and CDC capture instance replacements.

For SQL Server `DATETIME2(7)`, also account for potential precision loss when passing through Spark timestamps.

## 17. AWS Glue CDC vs. AWS DMS CDC

| Feature | AWS Glue + Native SQL CDC | AWS DMS |
|---|---|---|
| Requires AWS DMS | No | Yes |
| Extraction model | Scheduled micro-batches | Continuous replication |
| Checkpoint management | Custom implementation | Managed |
| Transformation flexibility | High, using PySpark | More limited |
| Delete handling | Custom MERGE | Replication configuration |
| Initial load | Custom implementation | Built-in workflows |
| Failure recovery | Custom implementation | Managed replication checkpoints |
| Typical latency | Minutes | Seconds to minutes |
| Operational complexity | Higher custom development | Lower custom CDC development |
| Data quality rules | Highly customizable | Often requires downstream processing |

## 18. Recommended production architecture

For your requirement of **AWS Glue without AWS DMS**, I recommend:

| Component | Technology |
|---|---|
| Change capture | SQL Server native CDC |
| Incremental watermark | SQL Server LSN |
| Extraction | AWS Glue PySpark JDBC |
| Historical landing | Amazon S3 Parquet |
| Transformation | AWS Glue PySpark |
| Loading | Glue Snowflake connector or `COPY INTO` |
| Upsert and delete | Snowflake MERGE |
| Checkpoint management | Snowflake control table |
| Scheduling | Amazon EventBridge |
| Orchestration | AWS Step Functions |
| Monitoring | CloudWatch and Snowflake audit tables |
| Credentials | AWS Secrets Manager |
| Schema deployment | Snowflake DCM |

The code above is an implementation template. It has not been tested against your actual SQL Server and Snowflake environments. Production deployment also requires implementing the audit writes, scheduling, monitoring, bootstrap snapshot and schema-change handling described above.

**The three most important implementation decisions are:**

1. Use native SQL Server CDC with LSN-based extraction instead of timestamp-based incremental loading.
2. Use `fn_cdc_get_net_changes` with `'all with merge'` for current-state replication.
3. Commit the Snowflake MERGE and CDC checkpoint update in a single transaction to prevent data loss during recovery.


# SQL Server Change Data Capture (CDC)

**Change Data Capture (CDC)** is a built-in SQL Server feature that automatically captures changes made to selected database tables by reading the transaction log.

It captures three types of operations:

- **INSERT** — new records.
- **UPDATE** — previous and new values.
- **DELETE** — deleted records.

CDC is commonly used for incremental ETL, data replication, data warehouse synchronization and change history.

## 1. How SQL Server CDC works

```text
              Application
                   │
          INSERT / UPDATE / DELETE
                   │
                   ▼
          ┌─────────────────┐
          │ dbo.Customers   │
          └────────┬────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ Transaction Log │
          │    (.ldf)       │
          └────────┬────────┘
                   │
             CDC Capture Job
                   │
                   ▼
          ┌─────────────────────┐
          │ cdc.dbo_Customers_CT│
          │   Change Table      │
          └────────┬────────────┘
                   │
             AWS Glue / ETL
                   │
                   ▼
               Snowflake
```

CDC works asynchronously. The capture process reads committed changes from the transaction log and writes them into dedicated change tables.

It does not require application modifications, triggers or a `ModifiedDate` column.

[Microsoft SQL Server CDC documentation](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server?view=sql-server-ver17)

## 2. Practical example

Suppose we have a SQL Server table:

```sql
CREATE TABLE dbo.Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(100),
    Balance DECIMAL(10,2)
);
```

After enabling CDC, execute three transactions.

### INSERT

```sql
INSERT INTO dbo.Customers
VALUES (101, 'John', 1000);
```

### UPDATE

```sql
UPDATE dbo.Customers
SET Balance = 1500
WHERE CustomerID = 101;
```

### DELETE

```sql
DELETE FROM dbo.Customers
WHERE CustomerID = 101;
```

The original table is now empty, but the CDC change table contains the history of these operations while they remain within retention.

### CDC change table

| LSN | Operation | CustomerID | Name | Balance |
|---|---:|---:|---|---:|
| 100 | 2 | 101 | John | 1000 |
| 101 | 3 | 101 | John | 1000 |
| 101 | 4 | 101 | John | 1500 |
| 102 | 1 | 101 | John | 1500 |

LSN values are simplified for illustration.

### CDC operation codes

| Code | Meaning |
|---:|---|
| 1 | DELETE |
| 2 | INSERT |
| 3 | UPDATE — before image |
| 4 | UPDATE — after image |

Notice that an UPDATE produces **two records**, allowing you to see both the old and new values.

## 3. How to enable CDC

CDC must be enabled at two levels.

### Step 1. Database level

```sql
USE SalesDB;
GO

EXEC sys.sp_cdc_enable_db;
GO
```

Verify:

```sql
SELECT name, is_cdc_enabled
FROM sys.databases
WHERE name = 'SalesDB';
```

### Step 2. Table level

```sql
EXEC sys.sp_cdc_enable_table
    @source_schema = N'dbo',
    @source_name = N'Customers',
    @role_name = N'cdc_reader',
    @supports_net_changes = 1;
GO
```

Verify:

```sql
SELECT name, is_tracked_by_cdc
FROM sys.tables
WHERE name = 'Customers';
```

For conventional SQL Server installations, ensure SQL Server Agent is running.

## 4. What objects does CDC create?

SQL Server automatically creates several database objects.

| Object | Purpose |
|---|---|
| `cdc` | Dedicated database schema |
| `cdc.dbo_Customers_CT` | Change table |
| `cdc.change_tables` | CDC-enabled table metadata |
| `cdc.captured_columns` | Captured column metadata |
| `cdc.lsn_time_mapping` | Mapping between LSN and transaction time |
| `cdc.fn_cdc_get_all_changes_dbo_Customers` | Retrieve individual changes |
| `cdc.fn_cdc_get_net_changes_dbo_Customers` | Retrieve consolidated changes |

## 5. What is LSN?

**LSN stands for Log Sequence Number.**

It identifies a position in the SQL Server transaction log.

Example:

```text
0x00000027000000AB0003
```

LSNs allow ETL applications to remember which changes they have already processed.

```text
Transaction Log
──────────────────────────────────────────►

 LSN100      LSN200      LSN300      LSN400
    │           │           │           │
    └───────────┘           │           │
       ETL Run 1            │           │
                └───────────┘           │
                   ETL Run 2            │
                            └───────────┘
                               ETL Run 3
```

### Useful CDC functions

```sql
-- Earliest available CDC LSN for this table
SELECT sys.fn_cdc_get_min_lsn('dbo_Customers');
```

```sql
-- Latest LSN processed by CDC
SELECT sys.fn_cdc_get_max_lsn();
```

```sql
-- Convert LSN to transaction commit time
SELECT sys.fn_cdc_map_lsn_to_time(
    sys.fn_cdc_get_max_lsn()
);
```

## 6. How to read CDC changes

### Get all changes

```sql
DECLARE @from_lsn BINARY(10);
DECLARE @to_lsn BINARY(10);

SET @from_lsn =
    sys.fn_cdc_get_min_lsn('dbo_Customers');

SET @to_lsn =
    sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_all_changes_dbo_Customers(
    @from_lsn,
    @to_lsn,
    'all update old'
);
```

### Get net changes

```sql
DECLARE @from_lsn BINARY(10);
DECLARE @to_lsn BINARY(10);

SET @from_lsn =
    sys.fn_cdc_get_min_lsn('dbo_Customers');

SET @to_lsn =
    sys.fn_cdc_get_max_lsn();

SELECT *
FROM cdc.fn_cdc_get_net_changes_dbo_Customers(
    @from_lsn,
    @to_lsn,
    'all with merge'
);
```

### All changes vs. net changes

Suppose a customer's balance changes four times.

| Transaction | Balance |
|---|---:|
| INSERT | 100 |
| UPDATE | 200 |
| UPDATE | 300 |
| UPDATE | 400 |

| Feature | All changes | Net changes |
|---|---|---|
| Intermediate changes | Preserved | Consolidated |
| Final balance | Available | 400 |
| Data volume | Higher | Lower |
| Audit history | Suitable | Unsuitable |
| SCD Type 2 | Suitable | Generally unsuitable |
| Current-state replication | Supported | Recommended |

With `'all with merge'`, net changes return two operation codes:

- `1` — DELETE.
- `5` — INSERT or UPDATE.

This is particularly convenient for Snowflake `MERGE`.

## 7. CDC background jobs

SQL Server normally creates two SQL Server Agent jobs for CDC.

| Job | Responsibility |
|---|---|
| Capture job | Reads transaction log and populates change tables |
| Cleanup job | Removes expired change records |

Inspect them using:

```sql
EXEC sys.sp_cdc_help_jobs;
```

### CDC retention period

The default retention period is **3 days (4,320 minutes)**.

To configure seven days:

```sql
EXEC sys.sp_cdc_change_job
    @job_type = N'cleanup',
    @retention = 10080;
```

Retention is important because if your ETL pipeline stops longer than the available CDC history, you may need to reload the source data.

## 8. CDC vs. Change Tracking vs. Triggers

SQL Server provides several mechanisms for identifying data changes.

| Feature | CDC | Change Tracking | Triggers | ModifiedDate |
|---|---|---|---|---|
| Captures INSERT | Yes | Yes | Yes | Yes |
| Captures UPDATE | Yes | Yes | Yes | Yes |
| Captures DELETE | Yes | Yes | Yes | No |
| Previous values | Yes | No | Yes, if implemented | No |
| New values stored separately | Yes | No | If implemented | No |
| Complete intermediate history | Yes, within retention | No | If implemented | No |
| Transaction log reader | Yes | No | No | No |
| Asynchronous capture | Yes | No | No | No |
| Requires custom logic | Minimal | Minimal | Yes | Usually |
| Application changes | No | No | No | Possibly |

## 9. Using CDC with AWS Glue and Snowflake

For your migration project, the architecture would be:

```text
SQL Server CDC
      │
      │ JDBC
      ▼
 AWS Glue PySpark
      │
      ├── Read saved LSN from Snowflake
      ├── Get maximum CDC LSN
      ├── Extract net changes
      ├── Transform data
      └── Write staging table
               │
               ▼
        Snowflake MERGE
               │
         Save new LSN
```

The most important rule is to save the new LSN only when the target changes have been successfully applied, ideally in the same transaction.

This allows you to implement incremental replication **without AWS DMS, Kafka or Debezium**.

## 10. SQL Server CDC vs. Snowflake Streams

Since we have also discussed Snowflake Streams, there is a useful conceptual similarity.

| Feature | SQL Server CDC | Snowflake Streams |
|---|---|---|
| Purpose | Capture data changes | Track data changes |
| Underlying mechanism | Transaction log | Table version metadata and offsets |
| Change storage | Dedicated CDC tables | Underlying table version history |
| Checkpoint | LSN | Stream offset |
| INSERT detection | Yes | Yes |
| UPDATE detection | Yes | Yes |
| DELETE detection | Yes | Yes, standard streams |
| Intermediate event history | Available via all changes | Generally net changes between offsets |
| Checkpoint management | Consumer-managed | Snowflake-managed on committed consumption |
| Typical consumer | Glue, SSIS, ETL | Snowflake Tasks and MERGE |

 

**SQL Server CDC is a transaction-log-based, asynchronous mechanism that captures committed INSERT, UPDATE and DELETE operations from selected source tables and stores them in dedicated change tables. It uses Log Sequence Numbers (LSNs) to support incremental data extraction, replication and data warehouse synchronization without requiring application changes or triggers.**


There are several APIs at different points in this workflow. **Snowpipe can use a REST API, but in the most common setup (auto-ingest from S3) you don't call it yourself.**

This is from my training knowledge. Check the Snowpipe and SQL API pages at [docs.snowflake.com](https://docs.snowflake.com) for exact endpoints and authentication options.

## Where APIs appear in the workflow
```
                  AWS APIs (StartJobRun)
Step Functions / EventBridge ─────────► Glue job
                                          │ JDBC (not REST) to SQL Server
                                          ▼
                                    S3 (Parquet)  ◄── S3 REST API (Glue writes files)
                                          │
              ┌───────────────────────────┼───────────────────────────┐
     Option 1: Auto-ingest       Option 2: Snowpipe REST API    Option 3: Snowflake SQL API
  S3 event → SQS (Snowflake's)   POST .../insertFiles           POST /api/v2/statements
              │                           │                     ("COPY INTO ...", "MERGE ...")
              ▼                           ▼                           ▼
                                   Snowflake tables
```

| Step | Communication |
|---|---|
| Glue ↔ SQL Server | **JDBC**, not REST |
| Glue → S3 | AWS S3 API (handled for you by Spark) |
| Starting Glue jobs | **AWS Glue API** (`StartJobRun`), called by Step Functions, EventBridge, Lambda or Airflow |
| S3 → Snowflake (Snowpipe) | **SQS notifications** (auto-ingest) **or** the **Snowpipe REST API** |
| Running `COPY INTO` / `MERGE` from AWS | **Snowflake SQL API** (REST), or a driver (Python connector, JDBC) |
| Snowflake reading S3 | Snowflake calls AWS APIs internally through the **storage integration** |

## Snowpipe: two ways to trigger it

### Option 1: Auto-ingest (most common, no REST calls by you)
S3 sends an **event notification** to an **SQS queue owned by Snowflake** whenever a new file arrives. Snowpipe then loads it automatically.
```sql
CREATE PIPE RAW.ORDERS_PIPE
  AUTO_INGEST = TRUE
AS
COPY INTO RAW.ORDERS
FROM @RAW.SQLSERVER_STAGE/orders/
FILE_FORMAT = (TYPE = PARQUET)
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;

SHOW PIPES;   -- copy the "notification_channel" (an SQS ARN)
```
Then in AWS: **S3 bucket → Event notifications → "All object create events" → destination SQS → paste that ARN.**

✅ Simplest, fully automatic, nothing to code.

### Option 2: Snowpipe REST API (you tell Snowpipe which files to load)
You call a REST endpoint with a list of files. This is useful when **Glue finishes a job** and you want to load **exactly those files**, or when S3 event notifications aren't possible (e.g. policies on a shared bucket).

```sql
CREATE PIPE RAW.ORDERS_PIPE_API      -- AUTO_INGEST = FALSE (the default)
AS
COPY INTO RAW.ORDERS
FROM @RAW.SQLSERVER_STAGE/orders/
FILE_FORMAT = (TYPE = PARQUET)
MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE;
```

**REST call** (e.g. from a Lambda that runs after the Glue job):
```http
POST https://<account_identifier>.snowflakecomputing.com/v1/data/pipes/ANALYTICS.RAW.ORDERS_PIPE_API/insertFiles?requestId=<uuid>
Authorization: Bearer <JWT signed with your private key>
X-Snowflake-Authorization-Token-Type: KEYPAIR_JWT
Content-Type: application/json

{
  "files": [
    {"path": "orders/part-00000.parquet"},
    {"path": "orders/part-00001.parquet"}
  ]
}
```
Related endpoints:
- **`insertReport`**: which files were loaded recently, and any errors
- **`loadHistoryScan`**: load history for a time range

Authentication is **key-pair JWT**. The **`snowflake-ingest` SDK** (Python or Java) creates the JWT and makes these calls for you:
```python
from snowflake.ingest import SimpleIngestManager, StagedFile

mgr = SimpleIngestManager(account="<account>", host="<account_identifier>.snowflakecomputing.com",
                          user="LOADER_USER", pipe="ANALYTICS.RAW.ORDERS_PIPE_API",
                          private_key=private_key_pem)
resp = mgr.ingest_files([StagedFile("orders/part-00000.parquet", None)])
print(resp["responseCode"])   # "SUCCESS" means the request was accepted, not that loading finished
```
A successful response only means the files were **queued**. Use `insertReport` or `COPY_HISTORY` to check that they actually loaded.

## Option 3: Snowflake SQL API (REST for any SQL)
Snowflake's **SQL API** runs any SQL statement over HTTPS without a driver. It's useful from **Lambda or Step Functions** to run a **batch `COPY INTO` followed by `MERGE`** after Glue finishes:
```http
POST https://<account_identifier>.snowflakecomputing.com/api/v2/statements
Authorization: Bearer <OAuth token, key-pair JWT, or programmatic access token>
Content-Type: application/json

{
  "statement": "COPY INTO RAW.ORDERS_STG FROM @RAW.SQLSERVER_STAGE/orders_incr/ MATCH_BY_COLUMN_NAME = CASE_INSENSITIVE",
  "warehouse": "LOAD_WH",
  "database": "ANALYTICS",
  "schema": "RAW",
  "timeout": 600
}
```
Long-running statements return a **handle** that you check later with `GET /api/v2/statements/<handle>`.

## Snowpipe Streaming (no files at all)
A different feature: **Snowpipe Streaming** writes **rows directly into tables** through an SDK (and, in the newer high-performance version, a REST API), with **no files in S3**. It fits Kafka and real-time apps, not the Glue → S3 batch design discussed here.

## Which to use

| Situation | Recommendation |
|---|---|
| Files land in S3 and should load automatically | **Snowpipe auto-ingest** (no REST) |
| Load exactly the files a Glue job produced, or no S3 events available | **Snowpipe REST API** (`insertFiles`) |
| Batch load plus `MERGE`, controlled by Step Functions or Airflow | **Snowflake SQL API**, or the Python connector in Lambda or Glue |
| Real-time rows, no files | **Snowpipe Streaming** |

**For your migration:**
- **Bulk historical load:** Glue → S3 → **`COPY INTO`**, run through the **SQL API** or a connector, because it's simple to control and retry.
- **Ongoing changes until cutover:** Glue or DMS → S3 → **Snowpipe auto-ingest** into staging tables → scheduled **`MERGE`**, using a Snowflake task.
