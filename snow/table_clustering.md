# Snowflake Table Clustering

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
