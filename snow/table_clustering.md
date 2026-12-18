# Snowflake Tables

Here are `CREATE TABLE` examples for each main Snowflake table type, with a comparison table at the end. The syntax is from my training knowledge, so check [docs.snowflake.com](https://docs.snowflake.com) for every option.

## 1. Permanent table (the default)
Full Time Travel (up to 90 days on Enterprise Edition) plus Fail-safe (7 days).
```sql
CREATE TABLE sales (
  sale_id      NUMBER AUTOINCREMENT START 1 INCREMENT 1,
  customer_id  NUMBER NOT NULL,
  sale_date    DATE,
  amount       NUMBER(12,2) DEFAULT 0,
  email        VARCHAR WITH MASKING POLICY mask_email,   -- Horizon masking
  payload      VARIANT,                                  -- semi-structured JSON
  CONSTRAINT pk_sales PRIMARY KEY (sale_id)              -- informational only, not enforced
)
CLUSTER BY (sale_date)
DATA_RETENTION_TIME_IN_DAYS = 30
CHANGE_TRACKING = TRUE
WITH TAG (governance.tags.sensitivity = 'confidential')
COMMENT = 'Fact table of sales';
```

## 2. Transient table
No Fail-safe and at most 1 day of Time Travel. Cheaper storage, good for staging or easily rebuilt data.
```sql
CREATE TRANSIENT TABLE stg_sales (
  sale_id NUMBER,
  raw     VARIANT
)
DATA_RETENTION_TIME_IN_DAYS = 0;
```

## 3. Temporary table
Visible only in the current session and dropped automatically when the session ends.
```sql
CREATE TEMPORARY TABLE tmp_top_customers AS
SELECT customer_id, SUM(amount) AS total
FROM sales
GROUP BY customer_id
ORDER BY total DESC
LIMIT 100;
```

## 4. Hybrid table (transactional / Unistore)
Requires a primary key. Keys are enforced, and it supports indexes and row-level locking.
```sql
CREATE HYBRID TABLE orders (
  order_id     NUMBER PRIMARY KEY,
  customer_id  NUMBER NOT NULL,
  status       VARCHAR(20),
  updated_at   TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  INDEX idx_customer (customer_id)
);
```

## 5. Dynamic table (declarative pipeline)
Snowflake refreshes it automatically from the query to stay within `TARGET_LAG`.
```sql
CREATE DYNAMIC TABLE daily_revenue
  TARGET_LAG = '15 minutes'
  WAREHOUSE  = transform_wh
  REFRESH_MODE = AUTO          -- INCREMENTAL / FULL / AUTO
AS
SELECT sale_date, SUM(amount) AS revenue
FROM sales
GROUP BY sale_date;
```

## 6. External table
Read-only and queried in place, with files staying in S3, GCS or Azure.
```sql
CREATE EXTERNAL TABLE ext_events (
  event_date DATE    AS (VALUE:"event_date"::DATE),
  user_id    NUMBER  AS (VALUE:"user_id"::NUMBER),
  event_type VARCHAR AS (VALUE:"event_type"::VARCHAR)
)
PARTITION BY (event_date)
LOCATION = @my_s3_stage/events/
FILE_FORMAT = (TYPE = PARQUET)
AUTO_REFRESH = TRUE;
```

## 7. Iceberg tables (open table format)

**Snowflake-managed.** Snowflake is the catalog, and data is stored as Iceberg/Parquet in your own cloud storage.
```sql
CREATE ICEBERG TABLE iceberg_sales (
  sale_id   NUMBER,
  sale_date DATE,
  amount    NUMBER(12,2)
)
CATALOG         = 'SNOWFLAKE'
EXTERNAL_VOLUME = 'my_s3_volume'
BASE_LOCATION   = 'iceberg/sales/';
```

**External catalog** (e.g. AWS Glue or Open Catalog). Read-only in Snowflake.
```sql
CREATE ICEBERG TABLE glue_orders
  EXTERNAL_VOLUME    = 'my_s3_volume'
  CATALOG            = 'glue_catalog_integration'
  CATALOG_TABLE_NAME = 'orders';
```

## 8. Event table (logs and traces)
Stores logs, metrics and traces from UDFs, procedures and Native Apps.
```sql
CREATE EVENT TABLE observability.telemetry.app_events;

ALTER ACCOUNT SET EVENT_TABLE = observability.telemetry.app_events;
```

## 9. Ways to create a table from something else

**CTAS (Create Table As Select):** copies structure and data.
```sql
CREATE TABLE sales_2025 AS
SELECT * FROM sales WHERE YEAR(sale_date) = 2025;
```

**LIKE:** copies the structure only, with no data.
```sql
CREATE TABLE sales_empty LIKE sales;
```

**CLONE (zero-copy):** instant and uses no extra storage until the data changes. It can also clone a past point in time.
```sql
CREATE TABLE sales_dev CLONE sales;
CREATE TABLE sales_before_fix CLONE sales AT (OFFSET => -3600);   -- 1 hour ago
```

**Schema inferred from files (`INFER_SCHEMA`):**
```sql
CREATE TABLE raw_customers
USING TEMPLATE (
  SELECT ARRAY_AGG(OBJECT_CONSTRUCT(*))
  FROM TABLE(INFER_SCHEMA(
    LOCATION    => '@my_s3_stage/customers/',
    FILE_FORMAT => 'my_parquet_format'))
);
```

**CREATE OR REPLACE / IF NOT EXISTS:**
```sql
CREATE OR REPLACE TABLE t (id INT);     -- drops and recreates
CREATE TABLE IF NOT EXISTS t (id INT);  -- no-op if it already exists
```

## Quick comparison
| Type | Data stored in | Time Travel | Fail-safe | Main use |
|---|---|---|---|---|
| **Permanent** | Snowflake | 0–90 days | 7 days | Production data |
| **Transient** | Snowflake | 0–1 day | ❌ | Staging, rebuildable data |
| **Temporary** | Snowflake (session) | 0–1 day | ❌ | Scratch work in one session |
| **Hybrid** | Snowflake row store | Limited | Limited | Transactional, low-latency apps |
| **Dynamic** | Snowflake | ✅ | ✅ | Auto-refreshing pipelines |
| **External** | Your cloud storage | ❌ | ❌ | Query files in place (read-only) |
| **Iceberg** | Your cloud storage (open format) | ✅ (managed) | ❌ | Interoperability with Spark, Trino and others |
| **Event** | Snowflake | — | — | Logs, traces, telemetry |

## Tables Clustering

**Clustering in Snowflake is a technique for physically organizing table data so that rows with similar column values are stored in the same or nearby micro-partitions.**

Its primary purpose is to improve query performance by reducing the amount of data Snowflake needs to scan.

## 1. Understanding micro-partitions

Unlike traditional databases, Snowflake automatically divides table data into small storage units called **micro-partitions**.

Each micro-partition:

- Contains approximately 50–500 MB of uncompressed data.
- Stores data in compressed columnar format.
- Is immutable.
- Maintains metadata for each column, including minimum and maximum values and the number of distinct values.

Suppose we have a table:

```sql
CREATE TABLE orders (
    order_id     NUMBER,
    customer_id  NUMBER,
    order_date   DATE,
    country      VARCHAR,
    amount       NUMBER(12,2)
);
```

Snowflake automatically stores it as follows:

```text
                    ORDERS
                       │
       ┌───────┬───────┼───────┬───────┐
       ▼       ▼       ▼       ▼       ▼
     MP-1    MP-2    MP-3    MP-4    MP-5

           Each MP is a micro-partition
```

You do not manually create these partitions.

[Snowflake Micro-partitions documentation](https://docs.snowflake.com/en/user-guide/tables-clustering-micropartitions)

## 2. Without clustering

Suppose orders arrive in random date order.

| Micro-partition | Minimum order_date | Maximum order_date |
|---|---|---|
| MP-1 | Jan 01 | Dec 31 |
| MP-2 | Jan 03 | Dec 28 |
| MP-3 | Feb 01 | Nov 30 |
| MP-4 | Jan 15 | Dec 15 |
| MP-5 | Mar 01 | Dec 31 |

Now execute:

```sql
SELECT SUM(amount)
FROM orders
WHERE order_date = '2025-06-15';
```

June 15 falls within the minimum and maximum date ranges of every micro-partition.

```text
             Query: June 15

MP-1  [Jan ───────────────── Dec]  SCAN
MP-2  [Jan ───────────────── Dec]  SCAN
MP-3  [Feb ─────────────── Nov  ]  SCAN
MP-4  [Jan ───────────────── Dec]  SCAN
MP-5  [Mar ───────────────── Dec]  SCAN
```

Snowflake cannot eliminate any micro-partitions using those date ranges.

**Five out of five micro-partitions scanned.**

## 3. With clustering

Now define a clustering key:

```sql
ALTER TABLE orders
CLUSTER BY (order_date);
```

After Snowflake reclusters the data, the micro-partitions might look like this:

| Micro-partition | Minimum order_date | Maximum order_date |
|---|---|---|
| MP-1 | Jan 01 | Feb 28 |
| MP-2 | Mar 01 | Apr 30 |
| MP-3 | May 01 | Jun 30 |
| MP-4 | Jul 01 | Sep 30 |
| MP-5 | Oct 01 | Dec 31 |

Execute the same query:

```sql
SELECT SUM(amount)
FROM orders
WHERE order_date = '2025-06-15';
```

```text
             Query: June 15

MP-1  [Jan ── Feb]                 SKIP
MP-2       [Mar ── Apr]            SKIP
MP-3            [May ── Jun]       SCAN
MP-4                 [Jul ── Sep]  SKIP
MP-5                       [Oct ─ Dec] SKIP
```

**Only one out of five micro-partitions needs to be scanned.**

This process is called **micro-partition pruning**.

### Performance comparison

| Metric | Without clustering | With clustering |
|---|---:|---:|
| Total micro-partitions | 5 | 5 |
| Partitions scanned | 5 | 1 |
| Partitions pruned | 0 | 4 |
| Percentage scanned | 100% | 20% |
| Scan reduction | — | 80% |

This is an illustrative example. Actual query execution time depends on additional factors.

## 4. How to create a clustering key

### During table creation

```sql
CREATE TABLE orders (
    order_id     NUMBER,
    customer_id  NUMBER,
    order_date   DATE,
    country      VARCHAR,
    amount       NUMBER(12,2)
)
CLUSTER BY (order_date);
```

### On an existing table

```sql
ALTER TABLE orders
CLUSTER BY (order_date);
```

### Multiple columns

```sql
ALTER TABLE orders
CLUSTER BY (country, order_date);
```

### Using an expression

```sql
ALTER TABLE events
CLUSTER BY (TO_DATE(event_timestamp));
```

### Remove clustering key

```sql
ALTER TABLE orders
DROP CLUSTERING KEY;
```

Removing the clustering key stops future automatic clustering maintenance. It does not immediately reorganize existing data.

## 5. Natural clustering vs. explicit clustering

Snowflake tables can already be well clustered without defining a clustering key.

Suppose you load data every day:

```text
Monday      → January 01 data
Tuesday     → January 02 data
Wednesday   → January 03 data
Thursday    → January 04 data
Friday      → January 05 data
```

The table will naturally tend to be organized by date because of the insertion order.

This is called **natural clustering**.

| Feature | Natural clustering | Explicit clustering |
|---|---|---|
| Based on | Data loading order | Defined clustering key |
| Requires `CLUSTER BY` | No | Yes |
| Automatic reclustering | No | Yes, when enabled |
| Additional clustering credits | No | Yes, when maintenance runs |
| Maintained after random inserts | Not guaranteed | Automatically managed |

If your data is already well organized by date, adding a date clustering key may provide little benefit.

## 6. How to choose a good clustering key

This is the most important design decision.

Consider columns frequently used in:

- `WHERE` conditions.
- Range filters.
- Selective `JOIN` conditions.
- Other operations that benefit from data locality.

### Cardinality matters

Cardinality means the number of distinct values in a column.

Suppose your table has 10 billion rows.

| Column | Distinct values | Clustering candidate |
|---|---:|---|
| `is_active` | 2 | Usually poor |
| `country` | 200 | Potentially good |
| `order_date` | 3,650 | Good |
| `product_id` | 100,000 | Depends on workload |
| `customer_id` | 50 million | Potentially expensive |
| `order_id` | 10 billion | Usually poor |
| `event_timestamp` | 9 billion | Usually too granular |

Very low cardinality limits pruning opportunities. Extremely high cardinality can make clustering expensive to maintain.

### Timestamp example

Instead of clustering by a high-precision timestamp:

```sql
CLUSTER BY (event_timestamp)
```

Consider reducing its cardinality:

```sql
CLUSTER BY (TO_DATE(event_timestamp))
```

Or:

```sql
CLUSTER BY (DATE_TRUNC('HOUR', event_timestamp))
```

Choose the granularity according to your query patterns.

### Multiple clustering columns

Snowflake generally recommends ordering clustering columns from lower cardinality to higher cardinality.

```sql
CLUSTER BY (country, order_date)
```

Snowflake also generally recommends limiting clustering keys to three or four columns or expressions.

[Snowflake clustering key recommendations](https://docs.snowflake.com/en/user-guide/tables-clustering-keys)

## 7. What is clustering depth?

**Clustering depth measures how many micro-partitions have overlapping value ranges for a clustering key, on average.**

Lower depth generally indicates better clustering.

### Poor clustering

```text
MP-1   [-----------------------]
MP-2      [-----------------------]
MP-3   [-------------------------]
MP-4       [--------------------]
MP-5     [-----------------------]
```

High overlap means high clustering depth.

### Good clustering

```text
MP-1   [-----]
MP-2         [-----]
MP-3               [-----]
MP-4                     [-----]
MP-5                           [-----]
```

Low overlap means low clustering depth.

### Check clustering depth

```sql
SELECT SYSTEM$CLUSTERING_DEPTH(
    'ORDERS',
    '(ORDER_DATE)'
);
```

### Get detailed clustering information

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION(
    'ORDERS',
    '(ORDER_DATE)'
);
```

Example output:

```json
{
  "cluster_by_keys": "LINEAR(ORDER_DATE)",
  "total_partition_count": 10000,
  "total_constant_partition_count": 8500,
  "average_overlaps": 2.45,
  "average_depth": 3.12,
  "partition_depth_histogram": {
    "00000": 0,
    "00001": 8500,
    "00002": 500,
    "00003": 300
  }
}
```

Illustrative, abbreviated output.

| Metric | Meaning |
|---|---|
| `total_partition_count` | Total micro-partitions |
| `total_constant_partition_count` | Partitions unlikely to benefit from further reclustering |
| `average_overlaps` | Average number of overlapping partitions |
| `average_depth` | Average clustering depth |
| `partition_depth_histogram` | Distribution of partition depths |

**You can evaluate candidate clustering columns even before defining a clustering key.**

```sql
SELECT
    SYSTEM$CLUSTERING_DEPTH(
        'ORDERS', '(ORDER_DATE)'
    ) AS date_depth,

    SYSTEM$CLUSTERING_DEPTH(
        'ORDERS', '(CUSTOMER_ID)'
    ) AS customer_depth,

    SYSTEM$CLUSTERING_DEPTH(
        'ORDERS', '(COUNTRY, ORDER_DATE)'
    ) AS country_date_depth;
```

There is no universal threshold for good clustering depth. Query performance and pruning effectiveness are more important.

## 8. Automatic clustering

Snowflake provides a serverless service called **Automatic Clustering**.

When new data arrives, existing clustering quality may deteriorate.

```text
        INSERT / UPDATE / MERGE
                   │
                   ▼
          New micro-partitions
                   │
                   ▼
           Increased overlap
                   │
                   ▼
          Automatic Clustering
                   │
                   ▼
        Rewrite micro-partitions
                   │
                   ▼
           Improved pruning
```

Snowflake determines when reclustering is beneficial and performs it in the background.

It consumes Snowflake credits independently of your virtual warehouse.

### Suspend automatic clustering

```sql
ALTER TABLE orders
SUSPEND RECLUSTER;
```

### Resume automatic clustering

```sql
ALTER TABLE orders
RESUME RECLUSTER;
```

### Monitor clustering costs

```sql
SELECT
    table_name,
    SUM(credits_used) AS total_credits,
    SUM(num_bytes_reclustered)
        / POWER(1024, 3) AS gb_reclustered,
    SUM(num_rows_reclustered) AS rows_reclustered
FROM snowflake.account_usage.automatic_clustering_history
WHERE start_time >= DATEADD(day, -30, CURRENT_TIMESTAMP())
GROUP BY table_name
ORDER BY total_credits DESC;
```

Reclustering can also increase storage costs temporarily because old micro-partitions may be retained for Time Travel and Fail-safe.

[Automatic Clustering documentation](https://docs.snowflake.com/en/user-guide/tables-auto-reclustering)

## 9. How to verify clustering effectiveness

Use Snowflake Query Profile or query history.

```sql
SELECT
    query_id,
    query_text,
    partitions_scanned,
    partitions_total,
    ROUND(
        100 * partitions_scanned /
        NULLIF(partitions_total, 0),
        2
    ) AS pct_scanned,
    bytes_scanned,
    total_elapsed_time / 1000 AS elapsed_seconds
FROM snowflake.account_usage.query_history
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
  AND query_type = 'SELECT'
  AND query_text ILIKE '%ORDERS%'
ORDER BY bytes_scanned DESC
LIMIT 20;
```

Example results:

| Metric | Before clustering | After clustering |
|---|---:|---:|
| Total partitions | 100,000 | 100,000 |
| Partitions scanned | 95,000 | 500 |
| Percentage scanned | 95% | 0.5% |
| Data scanned | 4.75 TB | 25 GB |
| Execution time | 120 sec | 4 sec |

These numbers are hypothetical. For queries joining multiple tables, inspect individual table scan operators in Query Profile.

## 10. Clustering vs. traditional database indexes

| Feature | Traditional B-tree index | Snowflake clustering |
|---|---|---|
| Separate lookup structure | Yes | No |
| Organizes underlying table data | Usually no | Yes |
| Point lookup | Excellent | Depends on pruning |
| Range queries | Excellent | Excellent when well clustered |
| Maintenance | Index updates | Micro-partition rewriting |
| Multiple independent indexes | Yes | One clustering key per table |
| Composite columns | Yes | Yes |
| Enforces uniqueness | Can | No |

Clustering is conceptually closer to physical data ordering, such as PostgreSQL `CLUSTER` or Amazon Redshift sort keys.

## 11. Clustering vs. Search Optimization vs. Materialized Views

Snowflake offers several ways to improve query performance.

| Feature | Clustering | Search Optimization | Materialized View |
|---|---|---|---|
| Main technique | Data organization | Search access paths | Precomputed results |
| Range queries | Excellent | Workload-dependent | Depends on definition |
| Point lookups | Moderate | Excellent | Depends on definition |
| High-cardinality equality filters | Often expensive | Good | Depends |
| Repeated aggregations | Indirect benefit | Limited benefit | Excellent |
| Additional maintenance cost | Yes | Yes | Yes |

### Example A. Clustering

```sql
SELECT SUM(amount)
FROM orders
WHERE order_date BETWEEN '2025-01-01'
                     AND '2025-01-31';
```

### Example B. Search Optimization

```sql
SELECT *
FROM orders
WHERE order_id = 987654321;
```

### Example C. Materialized View

```sql
SELECT
    country,
    SUM(amount)
FROM orders
GROUP BY country;
```

Each example represents a workload that may benefit from the corresponding optimization.

## 12. When should you use clustering?

| Situation | Recommendation |
|---|---|
| 100 MB table | Usually unnecessary |
| 10 GB table | Usually unnecessary |
| 100 GB table | Evaluate workload |
| 1 TB table | Consider evaluating |
| 10 TB table with frequent selective filters | Strong candidate |
| 100 TB historical fact table | Strong candidate |
| Naturally date-ordered data | Check existing pruning first |
| Frequent random updates | Evaluate maintenance cost carefully |
| Queries always scan entire table | Little benefit |
| Unique ID lookups | Consider Search Optimization |

These are practical guidelines, not Snowflake size requirements.

## 13. Clustering key vs. primary key

Since we previously discussed Snowflake constraints, this distinction is important.

```sql
CREATE TABLE orders (
    order_id NUMBER PRIMARY KEY,
    customer_id NUMBER NOT NULL,
    order_date DATE NOT NULL,
    amount NUMBER(12,2)
)
CLUSTER BY (order_date);
```

| Property | Primary key | Clustering key |
|---|---|---|
| Identifies rows logically | Yes | No |
| Organizes data physically | No, on standard tables | Yes |
| Enforces uniqueness on standard tables | No | No |
| Improves micro-partition pruning directly | No | Yes |
| Allows duplicate values on standard tables | Yes | Yes |
| Main purpose | Data modeling | Query performance |

## Summary

The three most important Snowflake concepts to remember are:

- **Micro-partitioning** — Snowflake automatically divides data into storage units.
- **Clustering** — Organizes data to minimize overlapping value ranges between micro-partitions.
- **Pruning** — Eliminates unnecessary micro-partitions during query execution.

The relationship is straightforward:

```text
Better clustering
        ↓
Less partition overlap
        ↓
More effective pruning
        ↓
Fewer bytes scanned
        ↓
Potentially faster and cheaper queries
```

**My recommendation:** Always examine actual query history, partition pruning and clustering depth before adding a clustering key. The performance savings should justify the automatic reclustering and storage costs.


# Hybrid Tables in Snowflake

Hybrid Tables are still evolving (regions, limits, supported features), so check [docs.snowflake.com](https://docs.snowflake.com) before designing around them.

**Hybrid Tables** are a Snowflake table type built for **transactional (OLTP) workloads**: fast single-row reads and writes, many small concurrent updates, and enforced keys. Normal Snowflake tables are built for **analytics (OLAP)**. Hybrid Tables are part of what Snowflake calls **Unistore**: transactions and analytics in one platform.

## How they differ from standard tables
| | Standard table | Hybrid table |
|---|---|---|
| Storage | Columnar micro-partitions | **Row store** as primary, plus a columnar copy for analytics |
| Best for | Large scans and aggregations | **Point lookups and single-row inserts/updates** |
| Latency | Seconds | **About 10 ms** for key lookups |
| Primary key | Not enforced | **Required and enforced** |
| Unique and foreign keys | Not enforced | **Enforced** |
| Indexes | None (micro-partition pruning) | **Secondary indexes** supported |
| Locking | Table/partition-level for DML | **Row-level locking**, so many concurrent writers |

## Example
```sql
CREATE HYBRID TABLE orders (
  order_id     INT PRIMARY KEY,
  customer_id  INT NOT NULL,
  status       VARCHAR(20),
  amount       NUMBER(10,2),
  created_at   TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  INDEX idx_customer (customer_id),
  CONSTRAINT fk_cust FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Fast point read via primary key
SELECT * FROM orders WHERE order_id = 1001;

-- Fast single-row update with row-level locking
UPDATE orders SET status = 'SHIPPED' WHERE order_id = 1001;

-- Joins with normal analytic tables work as usual
SELECT c.region, SUM(o.amount)
FROM orders o JOIN customers_analytics c USING (customer_id)
GROUP BY c.region;
```

## Good use cases
- **Application state**: user sessions, shopping carts, workflow and job status
- **Serving data to apps**: fast lookups of features, profiles or recommendations computed in Snowflake
- **Metadata and control tables** for pipelines (watermarks, run logs) that need many small updates
- **Lightweight apps** (e.g. Streamlit or Native Apps) that read and write data without a separate database
- **Enforced integrity**: when duplicate keys aren't acceptable

## Limitations to know
- **Not a full replacement for an OLTP database.** Throughput and storage have quotas per account or database (historically a few TB of hybrid data per database and thousands of operations per second). High-volume production OLTP still belongs in Postgres, MySQL and similar systems.
- **Some Snowflake features aren't supported or are limited**, such as clustering keys, some cloning and replication scenarios, some streams and Time Travel behavior, and Snowpipe. The list changes, so check it.
- **Availability depends on cloud and region.** They started on AWS and were not available in trial accounts at first.
- **Large analytic scans** on hybrid tables are slower than on standard tables. Keep big analytical data in standard tables.
- **Cost model:** hybrid storage costs more per TB than standard storage, plus warehouse compute and a charge for hybrid table requests.

## Compared with Snowflake Postgres
In 2025 Snowflake also announced **Snowflake Postgres**, a fully managed PostgreSQL inside Snowflake, built on its acquisition of Crunchy Data. Roughly:
- **Hybrid Tables:** you want transactions *inside* Snowflake SQL, joined directly with analytic data and covered by the same governance.
- **Snowflake Postgres:** you need a real Postgres-compatible database for an application, with its ecosystem, extensions and higher OLTP scale.

**In short:** Hybrid Tables let you do fast, small, transactional reads and writes in Snowflake, next to your analytics, without moving data to a separate database. They work best for moderate-scale app and operational workloads, not as a replacement for a large OLTP database.
# Search Optimization Service (SOS) in Snowflake

This is from my training knowledge. Check [docs.snowflake.com](https://docs.snowflake.com) for current details and supported predicates.

**Search Optimization Service** is a table-level feature that speeds up **"needle-in-a-haystack" queries**: queries on large tables that return only a few rows, such as looking up one customer, ID, email or error message among billions of rows.

It needs **Enterprise Edition or higher**.

## How it works
- Snowflake stores tables in **micro-partitions** and normally skips partitions using min/max statistics. That works for ranges and sorted data, but not for finding a random value like `email = 'x@y.com'`.
- SOS builds and maintains an extra **search access path**, a persistent index-like structure that records which micro-partitions *might* contain each value.
- At query time, Snowflake uses it to **skip almost all partitions** and scan only the few that may match.
- Snowflake **builds and keeps it up to date automatically** in the background, using serverless compute.

## Which queries it speeds up
| Query type | Example |
|---|---|
| **Equality and IN** | `WHERE user_id = 12345`, `WHERE id IN (...)` |
| **Substring and regex** | `WHERE msg LIKE '%timeout%'`, `ILIKE`, `RLIKE` |
| **Semi-structured fields (VARIANT, OBJECT, ARRAY)** | `WHERE payload:device.id = 'abc'`, `ARRAY_CONTAINS(...)` |
| **Geospatial** | `ST_INTERSECTS`, `ST_CONTAINS` on GEOGRAPHY columns |
| **Full-text search** | the `SEARCH()` function on text and log data |
| **Some joins** | a large table joined on a selective key from a small table |

## How to turn it on
```sql
-- For the whole table (all supported columns)
ALTER TABLE events ADD SEARCH OPTIMIZATION;

-- Better: only specific columns and methods (cheaper)
ALTER TABLE events ADD SEARCH OPTIMIZATION
  ON EQUALITY(user_id, email),
     SUBSTRING(error_message),
     EQUALITY(payload:device.id);

-- Estimate the cost before enabling
SELECT SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS('events');

-- Check status and build progress
DESCRIBE SEARCH OPTIMIZATION ON events;
SHOW TABLES LIKE 'events';   -- search_optimization_progress column

-- Remove it
ALTER TABLE events DROP SEARCH OPTIMIZATION;
```

## Costs
- **Storage** for the search access path. It can be noticeable, sometimes a sizable fraction of the table's size.
- **Serverless compute** for the first build and for maintenance after every insert, update or delete. Tables that change often cost more.
- Enabling it only on specific columns (`ON EQUALITY(col)`) keeps both costs down.

## Compared with clustering
| | Clustering key | Search Optimization |
|---|---|---|
| Best for | **Range** filters (dates, ranges) on 1–3 columns | **Point lookups** on many high-cardinality columns |
| Typical query | `WHERE event_date BETWEEN ...` | `WHERE session_id = '...'` |
| Data order | Physically re-sorts the data | Leaves data alone and adds an index-like structure |

The two can be **used together**, for example clustering by date plus SOS on `user_id`.

## When to use it
✅ **Good fit:**
- Large tables (hundreds of GB or more)
- Selective queries that return few rows
- Queries that run often and need to be fast, such as dashboards, APIs, log search and customer lookups

❌ **Poor fit:**
- Small tables
- Queries that return a large share of the table
- Tables that change constantly where lookups are rare (maintenance costs more than it saves)

**Rule of thumb:** If a query on a huge table takes seconds or minutes but returns only a handful of rows, and its query profile shows it scanning most partitions, Search Optimization is likely to help.

# Snowflake Search Optimization Service (SOS)

**Search Optimization Service (SOS)** is a Snowflake feature that improves query performance for highly selective queries that retrieve a small number of rows from large tables.

It creates and maintains a persistent data structure called a **Search Access Path**, which helps Snowflake identify which micro-partitions might contain the requested values.

It is conceptually similar to a secondary index in a traditional relational database.

**Requires Snowflake Enterprise Edition or higher.**

[Official Snowflake Search Optimization documentation](https://docs.snowflake.com/en/user-guide/search-optimization-service)

## 1. What problem does it solve?

Suppose you have an `ORDERS` table containing 10 billion rows.

```sql
CREATE TABLE orders (
    order_id     NUMBER,
    customer_id  NUMBER,
    order_date   DATE,
    country      VARCHAR,
    email        VARCHAR,
    amount       NUMBER(12,2)
)
CLUSTER BY (order_date);
```

The table is well clustered by `order_date`.

This query will benefit from clustering:

```sql
SELECT *
FROM orders
WHERE order_date = '2025-06-15';
```

However, what happens when you execute:

```sql
SELECT *
FROM orders
WHERE order_id = 987654321;
```

If order IDs are randomly distributed across micro-partitions, Snowflake might need to scan almost the entire table to retrieve a single row.

This is where Search Optimization becomes useful.

## 2. How Search Optimization works

### Without Search Optimization

Suppose the table has five micro-partitions containing randomly distributed order IDs.

```text
Query: WHERE order_id = 555

MP-1   [101, 789, 345, 901]    SCAN
MP-2   [222, 888, 456, 999]    SCAN
MP-3   [111, 555, 777, 333]    SCAN  ← Found
MP-4   [123, 888, 234, 678]    SCAN
MP-5   [100, 900, 444, 666]    SCAN
```

The minimum and maximum values of every micro-partition include 555 within their ranges.

Snowflake cannot eliminate any of them using min/max metadata.

### With Search Optimization

Enable Search Optimization:

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION ON EQUALITY(order_id);
```

Snowflake builds a Search Access Path.

Conceptually, it works like this:

```text
         Search Access Path
        ┌──────────┬───────────┐
        │ Order ID │ Partition │
        ├──────────┼───────────┤
        │ 101      │ MP-1      │
        │ 222      │ MP-2      │
        │ 555      │ MP-3      │
        │ 678      │ MP-4      │
        │ 900      │ MP-5      │
        └──────────┴───────────┘
```

This is a simplified conceptual representation of the internal structure.

```text
Query: WHERE order_id = 555
                │
                ▼
        Search Access Path
                │
                ▼
MP-1   [101, 789, 345, 901]    SKIP
MP-2   [222, 888, 456, 999]    SKIP
MP-3   [111, 555, 777, 333]    SCAN
MP-4   [123, 888, 234, 678]    SKIP
MP-5   [100, 900, 444, 666]    SKIP
```

Snowflake can now skip unnecessary micro-partitions.

The access path identifies candidate micro-partitions rather than exact physical row addresses.

## 3. Performance example

Suppose a table contains 10 TB of data.

| Metric | Without SOS | With SOS |
|---|---:|---:|
| Total micro-partitions | 100,000 | 100,000 |
| Partitions scanned | 95,000 | 10 |
| Partitions pruned | 5,000 | 99,990 |
| Rows returned | 1 | 1 |
| Execution time | 90 seconds | 0.8 seconds |

These are hypothetical numbers illustrating potential benefits.

## 4. How to enable Search Optimization

### Enable for the entire table

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION;
```

This enables equality search optimization on supported columns.

### Enable for a specific column

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON EQUALITY(order_id);
```

### Enable for multiple columns

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON EQUALITY(order_id, customer_id, email);
```

### Enable substring search

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON SUBSTRING(email);
```

### Combine different search methods

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON EQUALITY(order_id, customer_id),
   SUBSTRING(email);
```

### Remove Search Optimization

```sql
ALTER TABLE orders
DROP SEARCH OPTIMIZATION;
```

I recommend enabling it selectively on columns that benefit from it to minimize maintenance costs.

## 5. What types of queries benefit?

### A. Equality searches

```sql
SELECT *
FROM orders
WHERE order_id = 123456789;
```

```sql
SELECT *
FROM customers
WHERE email = 'john@gmail.com';
```

Configuration:

```sql
ALTER TABLE customers
ADD SEARCH OPTIMIZATION
ON EQUALITY(email);
```

### B. IN conditions

```sql
SELECT *
FROM orders
WHERE order_id IN (
    123456,
    789012,
    345678
);
```

Especially useful when the list of values is relatively small.

### C. Substring searches

Traditional B-tree indexes generally struggle with leading wildcards.

Snowflake Search Optimization can accelerate supported substring searches.

```sql
SELECT *
FROM customers
WHERE email ILIKE '%gmail.com%';
```

```sql
SELECT *
FROM application_logs
WHERE message LIKE '%connection timeout%';
```

Configuration:

```sql
ALTER TABLE application_logs
ADD SEARCH OPTIMIZATION
ON SUBSTRING(message);
```

Substring search generally requires a searchable literal substring of at least five characters.

### D. Regular expressions

```sql
SELECT *
FROM application_logs
WHERE REGEXP_LIKE(
    message,
    '.*ERROR[0-9]+.*'
);
```

Supported regular expressions can benefit when Snowflake can extract a sufficiently long required literal substring.

### E. JSON and semi-structured data

Suppose you have a `VARIANT` column:

```sql
CREATE TABLE events (
    event_time TIMESTAMP,
    payload VARIANT
);
```

Example JSON:

```json
{
    "user_id": 123456,
    "country": "USA",
    "device": "iPhone"
}
```

Enable Search Optimization:

```sql
ALTER TABLE events
ADD SEARCH OPTIMIZATION
ON EQUALITY(payload:user_id);
```

Query:

```sql
SELECT *
FROM events
WHERE payload:user_id::NUMBER = 123456;
```

### F. Join optimization

Search Optimization can also accelerate certain equality joins.

```sql
SELECT o.*
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
WHERE c.email = 'john@gmail.com';
```

Suppose:

- `orders` contains 10 billion rows.
- `customers` contains 100 million rows.
- The email filter returns one customer.

Enable Search Optimization on the large table's join column:

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON EQUALITY(customer_id);
```

Snowflake can use the small set of customer IDs produced by the filtered side of the join to locate matching micro-partitions in the large table.

## 6. Search Optimization vs. Clustering

This is the most important comparison.

| Feature | Clustering | Search Optimization |
|---|---|---|
| Physical data reorganization | Yes | No |
| Additional search structure | No | Yes |
| Micro-partition pruning | Yes | Yes |
| Equality searches | Good when clustered appropriately | Excellent for selective lookups |
| Range searches | Excellent | Generally less suitable |
| High-cardinality columns | Potentially expensive | Good candidates |
| Low-cardinality columns | Sometimes useful | Usually limited benefit |
| Substring searches | Limited | Supported |
| Regular expressions | Limited | Supported patterns |
| Selective joins | Can help | Can help |
| Additional storage | Rewritten data retention | Search access paths |
| Maintenance credits | Yes | Yes |
| Automatic maintenance | Yes | Yes |

### When to use clustering

```sql
SELECT SUM(amount)
FROM orders
WHERE order_date BETWEEN '2025-01-01'
                     AND '2025-01-31';
```

```sql
CLUSTER BY (order_date)
```

### When to use Search Optimization

```sql
SELECT *
FROM orders
WHERE order_id = 987654321;
```

```sql
ADD SEARCH OPTIMIZATION ON EQUALITY(order_id);
```

## 7. Can you use both together?

**Yes. This is particularly useful for large fact tables with different query patterns.**

```sql
CREATE TABLE orders (
    order_id     NUMBER,
    customer_id  NUMBER,
    order_date   DATE,
    country      VARCHAR,
    email        VARCHAR,
    amount       NUMBER(12,2)
)
CLUSTER BY (order_date);
```

```sql
ALTER TABLE orders
ADD SEARCH OPTIMIZATION
ON EQUALITY(order_id, customer_id),
   SUBSTRING(email);
```

Now you have three different optimization strategies:

```text
                  ORDERS TABLE
                       │
       ┌───────────────┼─────────────────┐
       ▼               ▼                 ▼
   Clustering      Search Path       Search Path
   order_date      order_id          email
                   customer_id
       │               │                 │
       ▼               ▼                 ▼
   Date ranges     Point lookups     Substrings
```

| Query | Potential optimization |
|---|---|
| `WHERE order_date BETWEEN ...` | Clustering |
| `WHERE order_id = 123` | SOS |
| `WHERE customer_id = 456` | SOS |
| `WHERE email LIKE '%gmail.com%'` | SOS |
| `WHERE order_date = ... AND customer_id = ...` | Both |

The Snowflake optimizer automatically decides whether to use the available access paths.

## 8. Search Optimization vs. traditional indexes

| Feature | PostgreSQL B-tree Index | Snowflake SOS |
|---|---|---|
| Separate data structure | Yes | Yes |
| Identifies individual rows | Yes, via tuple references | Identifies candidate micro-partitions |
| Equality lookup | Yes | Yes |
| Range lookup | Yes | Limited suitability |
| Leading wildcard search | Generally no | Yes, with substring optimization |
| Enforces uniqueness | Can | No |
| Maintenance | During database modifications | Asynchronous background service |
| Manual rebuilding | Sometimes needed | Automatically managed |
| Optimizer selects usage | Yes | Yes |

## 9. How to estimate Search Optimization cost

Before enabling it, use:

```sql
SELECT SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS(
    'ORDERS'
);
```

For specific columns:

```sql
SELECT SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS(
    'ORDERS',
    'ON EQUALITY(ORDER_ID, CUSTOMER_ID)'
);
```

Search Optimization has three main cost components:

- Initial creation of search access paths.
- Background maintenance when data changes.
- Additional storage for search access paths.

## 10. How to monitor Search Optimization

### Check configuration

```sql
SHOW TABLES LIKE 'ORDERS';
```

Look for these columns:

| Column | Description |
|---|---|
| `search_optimization` | Whether SOS is enabled |
| `search_optimization_progress` | Percentage of initialization completed |
| `search_optimization_bytes` | Storage used by SOS |

### Check optimized columns

```sql
DESCRIBE SEARCH OPTIMIZATION ON orders;
```

### Monitor credit consumption

```sql
SELECT
    table_name,
    SUM(credits_used) AS total_credits
FROM snowflake.account_usage.search_optimization_history
WHERE start_time >= DATEADD(
    day, -30, CURRENT_TIMESTAMP()
)
GROUP BY table_name
ORDER BY total_credits DESC;
```

### Verify query performance

For controlled testing, disable persisted query result reuse:

```sql
ALTER SESSION SET USE_CACHED_RESULT = FALSE;
```

Execute your test query before and after enabling SOS, allowing initialization to finish.

Compare:

- Partitions scanned.
- Bytes scanned.
- Execution time.
- Search Optimization access in Query Profile.

Warehouse caching can still affect benchmark results.

## 11. When should you use Search Optimization?

| Scenario | Recommendation |
|---|---|
| Find one transaction among billions | ✅ Excellent |
| Search by UUID | ✅ Excellent |
| Search by email | ✅ Excellent |
| Search by order ID | ✅ Excellent |
| Search application logs by substring | ✅ Good |
| Search JSON attributes | ✅ Good |
| Selective fact-to-dimension join | ✅ Good |
| Search by Boolean flag | ❌ Usually poor |
| Full table aggregation | ❌ No benefit |
| Retrieve 50% of a table | ❌ Usually poor |
| Small tables | ❌ Usually unnecessary |
| Date range reporting | Prefer clustering |
| Heavy continuous updates | Evaluate maintenance costs |

## 12. Snowflake performance optimization cheat sheet

| Performance problem | Consider |
|---|---|
| Slow date-range queries | Clustering |
| Slow point lookups | Search Optimization |
| Slow substring searches | Search Optimization |
| Repeated expensive aggregations | Materialized Views |
| Repeated identical queries | Result Cache |
| Insufficient memory and disk spilling | Larger warehouse |
| High query concurrency | Multi-cluster warehouse |
| Large eligible scans and aggregations | Query Acceleration Service |
| Low-latency transactional lookups | Hybrid Tables |

## Interview question

**Does Snowflake support indexes?**

A good answer is:

> Standard Snowflake tables do not support traditional user-defined B-tree indexes. Snowflake uses micro-partition metadata, automatic pruning, clustering keys and Search Optimization Service to accelerate queries. Search Optimization maintains additional access paths for selective searches. Snowflake Hybrid Tables also support traditional secondary indexes.

### Official documentation

- [Search Optimization Service](https://docs.snowflake.com/en/user-guide/search-optimization-service)
- [Search Optimization for joins](https://docs.snowflake.com/en/user-guide/search-optimization/join-queries)
- [Search Optimization cost estimation](https://docs.snowflake.com/en/user-guide/search-optimization/cost-estimation)
- [Clustering keys](https://docs.snowflake.com/en/user-guide/tables-clustering-keys)
