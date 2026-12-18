## Snowflake Integration with external datasources

<https://b-art-b.github.io/snowflake-ecosystem-2026/topics/snowflake-topic-2026-data-engineering.html#decide>

<https://medium.com/towards-data-engineering/snowflake-connections-killed-our-ingestion-pipeline-heres-the-architecture-that-replaced-it-b642589d4d1f>

<https://medium.com/codetodeploy/snowflake-s3-tables-iceberg-rest-catalog-2862e1f5629a>

<https://www.ukfirmiq.com/blog/reading-append-only-aws-data-in-snowflake-with-iceberg>

## Snowpipe


Snowpipe as a wrapper around the COPY command which can be called based on an event.

<https://www.snowflake.com/en/developers/guides/getting-started-with-snowpipe/>
<https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro>

When to choose snowpipe

When you need Near Real-time Data
When you need internal tables/views
How it works

1. Create storage integration
```sql
create storage integration s3_int
type = external_stage storage_provider = s3
storage_aws_role_arn = 'arn:aws:iam::001234567890:role/myrole'
enabled = true
storage_allowed_locations = ('*')
storage_blocked_locations = ('s3://mybucket3/path3/', 's3://mybucket4/path4/');
```
2. Create stages

Can create internal or external stages. Here is an example of external stages
```
create stage my_ext_stage
url='s3://load/files/' storage_integration = myint;
```
3. Create File Format
```
CREATE FILE FORMAT if not exists file_format_csv
TYPE = 'CSV'
COMPRESSION = 'AUTO'
FIELD_DELIMITER = ','
RECORD_DELIMITER = '\n'
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = '"'
TRIM_SPACE = FALSE
ERROR_ON_COLUMN_COUNT_MISMATCH = TRUE
ESCAPE = 'NONE'
ESCAPE_UNENCLOSED_FIELD = '\134'
DATE_FORMAT = 'AUTO'
TIMESTAMP_FORMAT = 'AUTO'
NULL_IF = ('\\N');
```
4. Create a target table structure

Define your target table structure. We can create a sample table
```sql
CREATE TABLE Sample_Load IF NOT EXISTS
( column1 varchar, column2 varchar);
```
5. Create snow pipes
```
COPY INTO ${databaseName}.${validationSchema}.${tableName}
FROM (@${databaseName}.${schemaName}.${stageName}
(FILE_FORMAT => ${databaseName}.${schemaName}.${fileFormatName} ,
PATTERN => '[^/]+/${filepatternName}' )) T )
ON_ERROR = 'CONTINUE';
```
Create event notifications on the storage bucket (Considered S3 as the source here)
```
Configure event notifications for your S3 bucket to notify Snowpipe when new data is available to load. 
The auto-ingest feature relies on SQS queues to deliver event notifications from S3 to Snowpipe. 
For ease of use, Snowpipe SQS queues are created and managed by Snowflake. 
The SHOW PIPES command output displays the Amazon Resource Name (ARN) of your SQS queue in notification_channel columns.
```
Log in to the Amazon S3 console.
```
Configure an event notification for your S3 bucket with the ARN you got from Snowpipe
Note: We can create event notifications on an S3 bucket(Not a folder), 
so all the snowpipe referring to the same S3 bucket will have the same ARN
```
Snowpipe metadata

To validate snowpipe, we can query stage with these two inbuilt fields.
```
METADATA$FILENAME, METADATA$FILE_ROW_NUMBER,
```
Snowpipe validation Vs implementation
```
We can run a copy command to validate our load but we can’t create a snowpipe in validation mode.
Though we can write a custom procedure to check the quality of source data.
Check these functions for writing custom solutions.
```

```
function getPipeValidateQuery(tableName, stageName, fileFormatName) {
  return
   `COPY INTO ${databaseName}.${validationSchema}.${tableName}
    FROM @${databaseName}.${schemaName}.${stageName}
    FILE_FORMAT = ${databaseName}.${schemaName}.${fileFormatName}
    VALIDATION_MODE = RETURN_ALL_ERRORS ON_ERROR = SKIP_FILE_100000;`
}
```

```
function validate(tableName, stageName, fileFormatName) {
   let validationQuery =
     getPipeValidateQuery(tableName, stageName, fileFormatName)  executeSql(validationQuery);
   executeSql(
    `INSERT INTO ${databaseName}.${vallogSchema}.SNOWPIPE_VALIDATION_LOGS
    SELECT current_timestamp,last_query_id(),current_session(), '${schemaName}',
    ERROR,
    FILE,
    ROW_NUMBER,
    CATEGORY,
    COLUMN_NAME,
    REJECTED_RECORD from table(result_scan(last_query_id()));`) }
```
### Snowpipe notification in case of error

Snowflake has some metadata tables in `INFORMATION_SCHEMA.PIPE_USAGE_HISTORY` and. 
INFORMATION_SCHEMA.COPY_HISTORY has a copy history but it's available only for 14 days.

Adding metadata columns in your landing tables

We can create a sample table with metadata columns
```sql
CREATE TABLE SAMPLE_TABLE_WITH_METADATA_COLS IF NOT EXISTS
(FILE_NAME VARCHAR,
FILE_ROW_NUMBER BIGINT,
LOAD_TIME TIMESTAMP,
column1 varchar,
column2 varchar);
```
Create snowpipe
```
CREATE PIPE SAMPLE_SNOWPIPE_WITH_METADATA_COLS IF NOT EXISTS
  AUTO_INGEST = true AS COPY INTO SAMPLE_TABLE_WITH_METADATA_COLS (
   FILE_NAME,
   FILE_ROW_NUMBER,
   LOAD_TIME,
   COLUMN1 ,
   COLUMN2 )
FROM (
  SELECT METADATA$FILENAME, METADATA$FILE_ROW_NUMBER, CURRENT_TIMESTAMP, T.$1 , T.$2
  FROM (@${databaseName}.${schemaName}.${stageName}
(FILE_FORMAT => ${databaseName}.${schemaName}.${fileFormatName} ,
PATTERN => '[^/]+/${filepatternName}' )) T )
ON_ERROR = 'CONTINUE';
```
Note: Adding pattern if you have files with different structures and don’t have schema definition to proceed

### Choosing external Vs internal tables for snowpipe

#### Internal tables:
Most Snowflake customers load into snowflake internal (rather than external table)   
because the following features that can only be used in internal tables. 
(not available in the external tables):

- Encryption
- Anonymization
- Data masking
- Column/row-level security

Increased costs due to the duplication of the data have been considered but storage in Snowflake costs a fraction of compute and   
external tables, in fact, are 20–30% slower than an internal table and will end up costing much more if we optimize it with more compute.

External tables could still be used for ad-hoc queryings, like Athena.

### How Does snowpipe keep track of files it has processed?

Snowflake keeps track of which files have been loaded via Snowpipe with an internal metadata table.   
Once files have been processed, they are added to the metadata table.   
If a file that has already been processed is updated, it will not be reprocessed.   
By default, this metadata is stored for 14 days.   
If you need to reload modified data files, you will need to recreate the pipe objects.

### How to Optimize your snowpipe load

•File Size: 100–250MB compressed, however, if data is arriving continuously, then try to stage the data within one-minute intervals.

•Snowpipe Auto Ingest or REST API: Snowflake’s auto ingest feature uses an event notification as to the default option when files are arriving continuously.   
REST API can be an option when data arrives randomly and if there should be pre-processing to be done using some ETL or ELT tool

•Purging your S3 Files:

•Compare the stage reference in the pipe definition with existing pipes. Verify that the directory paths for the same S3 bucket do not overlap.

•Define the post-load validation process to ensure all files are successfully loaded into target tables.



Your application calls the **Snowpipe REST API** to tell Snowflake which files to load. 
For y  `@my_s3_stage` example, the flow is:

1. Upload `orders/orders_001.csv` to the S3 location behind the stage.
2. Call the pipe’s `insertFiles` endpoint with the file path **relative to the stage**.
3. Snowpipe queues the file and runs the `COPY INTO` statement defined in the pipe.  

<https://docs.snowflake.com/en/user-guide/data-load-snowpipe-rest-overview>

Assuming `ORDERS_PIPE` already exists and `JWT` contains a valid Snowflake key-pair authentication token:

```bash
curl -X POST \
  "https://myorg-myaccount.snowflakecomputing.com/v1/data/pipes/MYDB.MYSCHEMA.ORDERS_PIPE/insertFiles?requestId=$(uuidgen)" \
  -H "Authorization: Bearer ${JWT}" \
  -H "Content-Type: application/json" \
  -d '{"files":[{"path":"orders/orders_001.csv"}]}'
```

The request sends **the file path**. Snowpipe reads the CSV directly from S3. An **HTTP 200** acknowledges the submission.  
Use `insertReport` or `COPY_HISTORY` to confirm the rows were loaded. 

<https://docs.snowflake.com/en/user-guide/data-load-snowpipe-rest-apis>

## COPY INTO

## Migration

<https://medium.com/every-day-about-data-engineering/blog-1-database-migration-to-snowflake-a-complete-roadmap-for-planning-and-execution-success-6c18f0ac8da2>

<https://www.snowflake.com/en/data-engineering/data-migration/>

<https://www.youtube.com/watch?v=NO-qxVVedMM>  Legacy To Snowflake

<https://www.diacto.com/feeds/blog/snowflake-migration-guide/>

<https://www.ness.com/blog/data-modernization-with-snowflake/>

<https://dataconsultingfirms.com/insights/snowflake-migration-guide>

## Migrating From SQL Server

<https://snowflakewiki.medium.com/migrating-from-sql-server-to-snowflake-handling-collation-and-constraints-b38f3390fa81>

<https://blog.devgenius.io/python-byte-loading-data-to-snowflake-from-sql-server-07a45986b21d>

<img width="1138" height="1550" alt="image" src="https://github.com/user-attachments/assets/fcbb445b-bc23-4ad2-a78c-cc38a8047c89" />


**Snowflake Openflow is a managed data integration platform based on Apache NiFi** that allows you to ingest, transform, route and deliver data from multiple sources into Snowflake and other destinations.

It supports both **batch and real-time streaming pipelines**, with a visual, low-code development interface.

It competes with tools such as Fivetran, Airbyte, AWS Glue and Informatica.

## 1. Openflow architecture

```text
        DATA SOURCES
   ┌──────────────────────┐
   │ PostgreSQL           │
   │ MySQL                │
   │ SQL Server           │
   │ Kafka                │
   │ REST APIs            │
   │ Google Drive         │
   │ Amazon S3            │
   │ SaaS applications    │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │  Snowflake Openflow  │
   │                      │
   │  Apache NiFi         │
   │  Connectors          │
   │  CDC                 │
   │  Filtering           │
   │  Transformation      │
   │  Routing             │
   │  Error handling      │
   │  Monitoring          │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ Snowflake Tables     │
   │ Iceberg Tables*      │
   │ Object Storage       │
   │ Other destinations   │
   └──────────────────────┘
```

*Destination support depends on the connector and flow configuration.

## 2. What is Apache NiFi?

Apache NiFi is an open-source data integration framework that allows developers to build data pipelines visually.

A pipeline consists of connected components called **processors**.

For example:

```text
GetFile
   │
   ▼
ConvertRecord
   │
   ▼
QueryRecord
   │
   ▼
UpdateAttribute
   │
   ▼
PutDatabaseRecord
```

Each processor performs a particular operation. Connections between processors act as queues.

NiFi provides:

- Visual drag-and-drop development
- Parallel processing
- Backpressure
- Data provenance and lineage
- Retry mechanisms
- Error handling
- Data routing
- Data transformation

Snowflake Openflow brings these capabilities into a managed platform integrated with Snowflake.

[Snowflake Openflow documentation](https://docs.snowflake.com/en/user-guide/data-integration/openflow/about)

## 3. Example — PostgreSQL to Snowflake using CDC

Suppose you have a production PostgreSQL database and want to continuously replicate it into Snowflake for analytics.

```text
       PostgreSQL
            │
            │ WAL
            ▼
    Openflow PostgreSQL
         Connector
            │
            │ CDC events
            │ INSERT
            │ UPDATE
            │ DELETE
            ▼
        Snowflake
            │
            ▼
     Analytics / BI
```

The connector can perform an initial data load and subsequently capture incremental changes using **Change Data Capture (CDC)**.

You can avoid building and maintaining your own custom replication application.

## 4. Openflow vs. other technologies

| Technology | Primary purpose |
|---|---|
| **Snowflake Openflow** | Data ingestion, integration and routing |
| Apache NiFi | Open-source dataflow engine |
| Apache Airflow | Workflow orchestration |
| Apache Kafka | Distributed event streaming |
| Apache Spark | Distributed data processing |
| Debezium | Change Data Capture |
| Fivetran | Managed data replication |
| Airbyte | Connector-based data integration |
| AWS Glue | Serverless data integration and ETL |
| dbt | SQL-based data transformation |
| Snowpipe | Continuous file ingestion into Snowflake |
| Snowpipe Streaming | Low-latency ingestion into Snowflake |

## 5. Openflow vs. Snowpipe

This is an important distinction.

| Feature | Openflow | Snowpipe |
|---|---|---|
| Database CDC | Yes, via connectors | No native database CDC |
| REST API extraction | Yes | No |
| SaaS connectors | Yes | No |
| File ingestion | Yes | Yes |
| Complex data routing | Yes | No |
| Transformation | Flexible | Limited |
| Visual pipeline designer | Yes | No |
| Multiple destinations | Yes | Snowflake |
| Underlying technology | Apache NiFi | Snowflake ingestion service |

Openflow and Snowpipe Streaming can also work together.

## 6. Openflow vs. Airflow

Despite similar names, they serve different purposes.

**Apache Airflow** orchestrates tasks.

```text
Task 1: Extract data
       ↓
Task 2: Run Spark job
       ↓
Task 3: Execute dbt
       ↓
Task 4: Send notification
```

**Snowflake Openflow** processes and moves the actual data.

```text
Read records
       ↓
Filter records
       ↓
Transform records
       ↓
Route records
       ↓
Write records
```

You can use both in the same architecture.

## 7. Deployment options

Snowflake provides two deployment models.

| Feature | Snowflake-hosted | BYOC |
|---|---|---|
| Full name | Openflow – Snowflake | Bring Your Own Cloud |
| Runtime location | Snowflake infrastructure | Customer cloud environment |
| Compute | Snowflake compute pools | Customer cloud resources |
| Infrastructure management | Primarily Snowflake | Shared responsibility |
| Network control | Snowflake environment | Greater customer control |

[Official Openflow architecture and deployment documentation](https://docs.snowflake.com/en/user-guide/data-integration/openflow/about#architecture)

## 8. How does it relate to AWS S3 Tables?

Since you previously asked about S3 Tables, these technologies occupy different layers of a modern data architecture.

| Layer | Technologies |
|---|---|
| Data sources | PostgreSQL, Kafka, APIs |
| **Data ingestion** | **Openflow**, Fivetran, Airbyte |
| Storage | S3, **S3 Tables**, Snowflake |
| Table format | Apache Iceberg |
| Query engine | Snowflake, Athena, Trino |
| Transformation | dbt, Spark, Snowflake SQL |
| Orchestration | Airflow, Dagster |
| Visualization | Tableau, Power BI |

## 9. When would I use Openflow?

- Replicating operational databases into Snowflake.
- Ingesting data from multiple REST APIs.
- Building near-real-time CDC pipelines.
- Processing structured and unstructured data.
- Replacing custom Python ingestion scripts.
- Building pipelines that require conditional routing and error handling.

## Bottom line

For someone familiar with open-source data engineering tools, the simplest mental model is:

**Snowflake Openflow ≈ Managed Apache NiFi + prebuilt connectors + CDC + Snowflake integration.**

Its biggest advantage is the combination of prebuilt connectors and the flexibility to develop custom data pipelines using the underlying NiFi framework.

## DCM

<https://medium.com/towards-data-engineering/snowflake-dcm-projects-a-production-ready-infrastructure-as-code-pattern-without-terraform-91e16b985c87>

**DCM stands for Database Change Management.** Snowflake DCM Projects is a native Snowflake framework for managing database objects as code using a declarative approach.

Think of it as **Terraform for Snowflake database objects**, using SQL instead of HCL.

It provides functionality similar to Flyway, Liquibase, schemachange and Terraform.

[Official Snowflake DCM documentation](https://docs.snowflake.com/en/user-guide/dcm-projects/dcm-projects-overview)

## 1. What problem does DCM solve?

Suppose you have three Snowflake environments:

- DEV
- QA
- PROD

You want to ensure that database schemas, tables, views and other objects are consistent across environments.

Traditionally, developers maintain migration scripts:

```text
V001__create_database.sql
V002__create_schema.sql
V003__create_customers.sql
V004__add_email_column.sql
V005__create_orders.sql
V006__modify_customer_view.sql
```

With DCM, you maintain the **desired final state** of your database objects, and Snowflake calculates the changes required to reach that state.

## 2. Imperative vs. declarative approach

### Traditional approach (imperative)

First deployment:

```sql
CREATE TABLE customers (
    id NUMBER,
    name VARCHAR
);
```

Second deployment:

```sql
ALTER TABLE customers
ADD COLUMN email VARCHAR;
```

Third deployment:

```sql
ALTER TABLE customers
ADD COLUMN created_at TIMESTAMP;
```

### DCM approach (declarative)

You maintain a single definition:

```sql
DEFINE TABLE MY_DB.PUBLIC.CUSTOMERS (
    ID NUMBER,
    NAME VARCHAR,
    EMAIL VARCHAR,
    CREATED_AT TIMESTAMP
);
```

Snowflake compares this definition with the existing table and determines which changes are necessary.

Notice the new **`DEFINE`** keyword.

## 3. How DCM works

```text
       Git Repository
              │
              ▼
       DCM Project
       SQL definitions
              │
              ▼
           PLAN
              │
       Compare desired
       and actual state
              │
              ▼
       Review changes
              │
              ▼
           DEPLOY
              │
              ▼
      Snowflake Database
```

There are two principal operations.

| Operation | Purpose | Terraform equivalent |
|---|---|---|
| `PLAN` | Preview required changes | `terraform plan` |
| `DEPLOY` | Apply required changes | `terraform apply` |

For example, a plan might identify the following changes (illustrative output):

```diff
+ CREATE TABLE ORDERS
+ ADD COLUMN CUSTOMERS.EMAIL
~ MODIFY VIEW CUSTOMER_SUMMARY
- DROP TABLE OLD_TRANSACTIONS
```

You can review potentially destructive changes before deployment.

## 4. DCM project structure

A typical project might look like this:

```text
my_snowflake_project/
│
├── manifest.yml
│
└── definitions/
    ├── databases.sql
    ├── schemas.sql
    ├── tables/
    │   ├── customers.sql
    │   └── orders.sql
    ├── views/
    │   └── customer_summary.sql
    └── tasks/
        └── daily_processing.sql
```

You can store these files in Git and integrate deployment into a CI/CD pipeline.

## 5. DCM vs. Flyway vs. Terraform vs. dbt

| Feature | Snowflake DCM | Flyway | Terraform | dbt |
|---|---|---|---|---|
| Approach | Declarative | Migration-based | Declarative | Declarative models |
| Language | SQL | SQL/Java | HCL | SQL/Jinja |
| Native Snowflake feature | Yes | No | No | No |
| Schema management | Yes | Yes | Yes | Partial |
| Data transformation | Limited focus | Via scripts | No | Primary purpose |
| Drift detection | Yes | Depends on edition/tooling | Yes | Limited |
| Requires migration scripts | No | Yes | No | No |
| External state file | No | No | Yes | No |
| Git integration | Yes | Yes | Yes | Yes |
| CI/CD integration | Yes | Yes | Yes | Yes |

## 6. What is schema drift?

Suppose your Git repository contains:

```sql
DEFINE TABLE MY_DB.PUBLIC.CUSTOMERS (
    ID NUMBER,
    NAME VARCHAR
);
```

Someone manually executes in production:

```sql
ALTER TABLE MY_DB.PUBLIC.CUSTOMERS
ADD COLUMN PHONE VARCHAR;
```

Now production differs from the definition stored in Git.

This is called **schema drift**.

DCM can detect this discrepancy during the next `PLAN` operation.

## 7. Can DCM replace dbt?

They have different primary responsibilities.

| Responsibility | Recommended tool |
|---|---|
| Database creation | DCM |
| Schema creation | DCM |
| Base table definitions | DCM |
| Database schema evolution | DCM |
| Analytical SQL transformations | dbt |
| Data quality tests | dbt |
| Analytical model documentation | dbt |
| External cloud infrastructure | Terraform |
| Data ingestion | Openflow |

DCM and dbt can coexist. You should avoid having both tools independently manage the same database objects.

## 8. Limitations

DCM currently has limitations on certain operations, including:

- Reordering table columns.
- Changing columns to incompatible data types.
- Managing certain search optimization settings.
- Managing certain tags and policies on tables and columns.

Review deployment plans carefully, particularly for changes that could result in data loss.

[Supported DCM entities and limitations](https://docs.snowflake.com/en/user-guide/dcm-projects/dcm-projects-supported-entities)

## 9. Modern Snowflake architecture

Combining the technologies we have discussed:

```text
PostgreSQL / MySQL / Kafka / APIs
                 │
                 ▼
        Snowflake Openflow
          Data ingestion
                 │
                 ▼
          Snowflake RAW
                 │
                 ▼
                dbt
         Transformations
                 │
                 ▼
        Analytical Tables
                 │
                 ▼
          Tableau / Power BI


       Management and DevOps
    ┌──────────────────────────┐
    │ Git       Version control│
    │ DCM       Database objects│
    │ Terraform Infrastructure │
    │ CI/CD     Deployment     │
    └──────────────────────────┘
```

## Bottom line

If you are familiar with **schemachange or Flyway**, the biggest difference is that DCM eliminates the need to manually maintain a sequence of migration scripts for supported declarative changes.

You describe **what the database should look like**, and Snowflake determines how to get there.

### Official resources

- [DCM Projects overview](https://docs.snowflake.com/en/user-guide/dcm-projects/dcm-projects-overview)
- [Create and deploy DCM Projects](https://docs.snowflake.com/en/user-guide/dcm-projects/dcm-projects-use)
- [Supported objects and limitations](https://docs.snowflake.com/en/user-guide/dcm-projects/dcm-projects-supported-entities)

  A **Snowflake Task Graph** is a collection of interconnected Snowflake tasks that execute according to defined dependencies.

It is Snowflake's native implementation of a **DAG (Directed Acyclic Graph)** for workflow orchestration, conceptually similar to an Apache Airflow DAG.

It allows you to build ETL/ELT pipelines entirely inside Snowflake using SQL.

## 1. Example of a Task Graph

Suppose you have an ETL pipeline that processes customer and order data.

```text
                 LOAD_RAW_DATA
                  (Root Task)
                       │
           ┌───────────┴───────────┐
           ▼                       ▼
    CLEAN_CUSTOMERS           CLEAN_ORDERS
           │                       │
           ▼                       ▼
   TRANSFORM_CUSTOMERS     TRANSFORM_ORDERS
           │                       │
           └───────────┬───────────┘
                       ▼
              BUILD_SALES_REPORT
                       │
                       ▼
                FINALIZER_TASK
             (Cleanup / Notify)
```

The two branches can execute in parallel.

`BUILD_SALES_REPORT` waits for both transformations to complete successfully.

The finalizer can execute even if a task fails.

## 2. Main components

| Component | Description |
|---|---|
| Root task | Starts the workflow |
| Child task | Executes after its predecessors |
| Predecessor | An upstream task dependency |
| Parallel tasks | Independent tasks that can execute concurrently |
| Finalizer task | Performs cleanup, logging or notifications |
| Schedule | Determines when the root task executes |
| WHEN | Defines a conditional execution rule |
| AFTER | Defines dependencies between tasks |

## 3. Complete SQL example

Assume the stored procedures and warehouse already exist.

### Step 1. Create the root task

```sql
CREATE OR REPLACE TASK load_raw_data
    WAREHOUSE = ETL_WH
    SCHEDULE = '60 MINUTE'
AS
    CALL load_raw_data_sp();
```

This task runs every hour once enabled.

### Step 2. Create two parallel tasks

```sql
CREATE OR REPLACE TASK clean_customers
    WAREHOUSE = ETL_WH
    AFTER load_raw_data
AS
    CALL clean_customers_sp();
```

```sql
CREATE OR REPLACE TASK clean_orders
    WAREHOUSE = ETL_WH
    AFTER load_raw_data
AS
    CALL clean_orders_sp();
```

Both tasks depend on `load_raw_data`.

### Step 3. Create a task with multiple dependencies

```sql
CREATE OR REPLACE TASK build_sales_report
    WAREHOUSE = ETL_WH
    AFTER clean_customers, clean_orders
AS
    CALL build_sales_report_sp();
```

This task waits for both predecessor tasks.

### Step 4. Create a finalizer

```sql
CREATE OR REPLACE TASK cleanup_task
    WAREHOUSE = ETL_WH
    FINALIZE = load_raw_data
AS
    CALL cleanup_sp();
```

### Step 5. Enable the entire task graph

Snowflake creates tasks in a suspended state by default.

```sql
SELECT SYSTEM$TASK_DEPENDENTS_ENABLE(
    'LOAD_RAW_DATA'
);
```

### Step 6. Execute manually

```sql
EXECUTE TASK load_raw_data;
```

This triggers the graph without waiting for the next scheduled execution.

[Snowflake Task Graph documentation](https://docs.snowflake.com/en/user-guide/tasks-graphs)

## 4. Conditional execution using Streams

A particularly useful combination is **Snowflake Streams + Tasks**.

```sql
CREATE OR REPLACE TASK process_orders
    WAREHOUSE = ETL_WH
    SCHEDULE = '5 MINUTE'
    WHEN SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM')
AS
    CALL process_orders_sp();
```

Snowflake checks every five minutes whether the stream potentially contains changes.

You can also create a triggered task by omitting the schedule.

```sql
CREATE OR REPLACE TASK process_orders
    WAREHOUSE = ETL_WH
    WHEN SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM')
AS
    CALL process_orders_sp();
```

This enables event-driven processing.

```text
       Source Table
            │
       INSERT/UPDATE
            │
            ▼
       Snowflake Stream
            │
            ▼
       Triggered Task
            │
       ┌────┴────┐
       ▼         ▼
     Task A    Task B
       │         │
       └────┬────┘
            ▼
          Task C
```

[Snowflake triggered tasks](https://docs.snowflake.com/en/user-guide/tasks-triggered)

## 5. What happens if a task fails?

Consider this graph:

```text
              A ✓
             /   \
           B ✓   C ✗
            │     │
           D ✓   E skipped
             \   /
            F skipped
                │
           Finalizer ✓
```

- Task C fails.
- Task E cannot execute because its predecessor failed.
- The independent B-D branch can continue.
- Task F cannot execute because its dependencies were not satisfied.
- The finalizer can still execute.

### Retry a failed graph

```sql
EXECUTE TASK load_raw_data
    RETRY LAST;
```

Snowflake can restart execution from failed tasks without rerunning previously successful tasks.

### Configure automatic retries

Set the following parameter on the root task:

```sql
ALTER TASK load_raw_data
SET TASK_AUTO_RETRY_ATTEMPTS = 3;
```

[Snowflake EXECUTE TASK reference](https://docs.snowflake.com/en/sql-reference/sql/execute-task)

## 6. Monitoring Task Graphs

### List tasks

```sql
SHOW TASKS;
```

### View execution history

```sql
SELECT
    name,
    state,
    scheduled_time,
    completed_time,
    error_message
FROM TABLE(
    INFORMATION_SCHEMA.TASK_HISTORY()
)
ORDER BY scheduled_time DESC;
```

### View dependencies

```sql
SELECT *
FROM TABLE(
    INFORMATION_SCHEMA.TASK_DEPENDENTS(
        TASK_NAME => 'LOAD_RAW_DATA',
        RECURSIVE => TRUE
    )
);
```

You can also visualize task graphs and execution history in Snowsight.

## 7. Snowflake Task Graph vs. Apache Airflow

| Feature | Snowflake Task Graph | Apache Airflow |
|---|---|---|
| Workflow definition | SQL | Python |
| DAG dependencies | Yes | Yes |
| Parallel execution | Yes | Yes |
| Automatic retries | Yes | Yes |
| Conditional execution | Yes | Yes |
| Event-driven execution | Yes | Yes |
| Visual monitoring | Yes | Yes |
| External system orchestration | More limited | Extensive |
| Dynamic task generation | Limited | Extensive |
| Infrastructure management | Snowflake-managed | Self-hosted or managed |
| Native Snowflake integration | Excellent | Via providers |
| Best use case | Snowflake-centric pipelines | Cross-platform pipelines |

## 8. Task Graph vs. Dynamic Tables

This is another important Snowflake distinction.

| Feature | Task Graph | Dynamic Tables |
|---|---|---|
| Approach | Procedural | Declarative |
| Execution | Explicit tasks | Automated refresh |
| Dependencies | Explicit `AFTER` | Inferred from queries |
| Scheduling | Schedule or trigger | Target lag and refresh policy |
| Stored procedures | Yes | No direct `CALL` |
| Custom error handling | Flexible | More limited |
| Incremental processing | Developer-defined | Managed when supported |
| Best for | Complex workflows | SQL transformation pipelines |

## 9. How it relates to Openflow and DCM

Combining the Snowflake technologies we discussed:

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
                   ▼
                STREAMS
            Change tracking
                   │
                   ▼
              TASK GRAPH
             Orchestration
                   │
           ┌───────┴───────┐
           ▼               ▼
       Customers         Orders
           │               │
           └───────┬───────┘
                   ▼
           Analytical Tables
                   │
                   ▼
              Tableau / BI

    DCM manages database object definitions
    Git manages source code versions
```

| Snowflake technology | Responsibility |
|---|---|
| **Openflow** | Data ingestion and integration |
| **Streams** | Change tracking |
| **Tasks** | Execution of SQL or procedures |
| **Task Graphs** | Workflow orchestration |
| **Dynamic Tables** | Declarative data transformations |
| **DCM** | Database object deployment and change management |

**My recommendation:** If your entire ETL pipeline runs inside Snowflake, consider Task Graphs before introducing Airflow. If your workflow coordinates AWS Glue, Spark, REST APIs, Kubernetes, Snowflake and other external systems, Airflow is generally a better fit.
