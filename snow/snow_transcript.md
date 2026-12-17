## Snowflake — text from images 2–38
https://michael-lubinsky.github.io/snow/snow.html

OCR transcript in page order, numbered by position on the source page. 
Obvious recognition errors were corrected where readable. Bracketed notes mark text cut off in the source.
Some wording or SQL punctuation may still contain OCR errors.

## Image 02
https://github.com/user-attachments/assets/f2efdd37-5cbd-46f2-9a58-bd9938fe16d6

### Question 6: Dynamic Tables vs Streams and Tasks

You are designing an enterprise data pipeline with the following layers:

Raw customer data.
Cleaned customer data.

Customer dimension.

Customer analytics table.

The current architecture uses multiple Streams, Tasks, and stored
procedures.

The maintenance overhead is increasing.

The architecture team wants to simplify the pipeline using Dynamic
Tables.

What are Dynamic Tables? How are they different from Streams and Tasks?

## Image 03
https://github.com/user-attachments/assets/1a08141b-f225-4ee7-b7d2-693eb22015e0

Dynamic Tables allow developers to define the desired output using SQL.
Snowflake manages the refresh process based on the target lag and

supported query patterns.

Step 1: Create a source table
```
CREATE TABLE RAW_CUSTOMER (
CUSTOMER_ID NUMBER,
CUSTOMER_NAME VARCHAR,
CITY VARCHAR,
UPDATED_AT TIMESTAMP
);
```
Step 2: Create a Dynamic Table
```
CREATE DYNAMIC TABLE DT_CUSTOMER
TARGET_LAG = '10 MINUTES'
WAREHOUSE = COMPUTE_WH
AS
SELECT
CUSTOMER_ID,

UPPER(CUSTOMER_NAME) AS CUSTOMER_NAME,
CITY,

UPDATED_AT
FROM RAW_CUSTOMER
WHERE CUSTOMER_ID IS NOT NULL;
```

## Image 04
https://github.com/user-attachments/assets/a6a56821-3b5f-41a2-a423-c4b98739f738

Step 3: Create a downstream Dynamic Table
```sql
CREATE DYNAMIC TABLE DT_CUSTOMER_SUMMARY
TARGET_LAG = '20 MINUTES'
WAREHOUSE = COMPUTE_WH
AS
SELECT
CITY,

COUNT(*) AS CUSTOMER_COUNT
FROM DT_CUSTOMER
GROUP BY CITY;
```
### When should we use Dynamic Tables?

I would use Dynamic Tables when:

Transformations are primarily SQL-based.
Declarative pipelines are preferred.

Automatic refresh management is useful.

The required transformation is supported by Dynamic Tables.

## Image 05
https://github.com/user-attachments/assets/a0c47a15-7fdf-48dc-8ffd-b45cfed9a1ea

### When should we use Streams and Tasks?

I would use Streams and Tasks when:

We need explicit CDC processing.

We need procedural business logic.

We need conditional execution.

We need stored procedure execution.

We need external integrations or complex orchestration.

## Image 06
https://github.com/user-attachments/assets/829863c1-fba7-4f9d-9fee-00fb9879842e

### Q1. What is the difference between VARIANT, OBJECT, and ARRAY?
Answer:

VARIANT can store semi-structured values of different types.

OBJECT represents key-value structures.
ARRAY represents ordered collections of values.

### Q2. What happens when a JSON attribute is missing?
Answer:
Path extraction typically returns SQL NULL when the path is absent. 
Iwould distinguish missing attributes from explicit JSON nulls when
business rules require it.

Image 07
https://github.com/user-attachments/assets/6dea2f71-1142-49df-b320-3ff445b1326c

The business expects all valid records to b

e loaded without duplication.

How would you implement a robust COPY INTO strategy to handle duplicate
files, malformed records, and failed file reprocessing?

Our objective is:
1. Load all valid customer transaction records.
2. Prevent duplicate file ingestion.
3. Isolate malformed records without losing valid records.
4. Identify files that failed because of schema changes.
5    5. Reprocess failed files after correcting the issue.

6. Ensure that reprocessing never creates duplicate business records.

The key architectural principle is:

Exactly-once business data processing must be designed at the file and
record levels. Do not rely exclusively on COPY INTO's file-level load
history.

Image 08
https://github.com/user-attachments/assets/cb0f045b-2b24-4f67-891a-075336774e35

Step 1 - Configure the S3 external stage

CREATE OR REPLACE STAGE CUSTOMER_TXN_STAGE
URL = 's3://company-data/landing/customer_txn/'
STORAGE_INTEGRATION = S3_INTEGRATION
FILE_FORMAT = (

TYPE = CSV
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = '"'
ERROR_ON_COLUMN_COUNT_MISMATCH = FALSE
EMPTY_FIELD_AS_NULL = TRUE
);

Image 09
https://github.com/user-attachments/assets/66b20812-5dc7-4695-b355-06a31a5c467b

Step 2 - Handle duplicate files

How does Snowflake prevent duplicate file loading?
Snowflake maintains file-level load metadata for each target table.

It tracks information such as:
- File name.
- File size.
- ETag.
- Number of rows parsed.
- Number of rows loaded.
- Load timestamp.
- Error information.
When we execute COPY INTO, Snowflake checks its load metadata.
If a file has already been successfully loaded into the same target

table and its load status is known, Snowflake skips that file by
default.

Image 10
https://github.com/user-attachments/assets/66b22116-0e4b-4943-9b8f-7f89e4813a82

Scenario A: Same file name and same content

If the source system uploads these files again without changing their
contents, Snowflake's load metadata generally prevents them from being
loaded again.

Scenario B: Same content but different file names
Snowflake may consider these separate files because file-level load

history is not a business-level duplicate detection mechanism.

Both files could be loaded, even if their contents are identical.

I would implement two levels of duplicate protection:
1. File-level deduplication using Snowflake load metadata.
2. Record-level deduplication using business keys.

Image 11
https://github.com/user-attachments/assets/781ea4b1-e8b4-4783-a1ac-2a385e58dd57

CREATE TABLE CUSTOMER_TRANSACTIONS (
TRANSACTION_ID VARCHAR,
CUSTOMER_ID VARCHAR,
TRANSACTION_AMOUNT NUMBER(18,2),
TRANSACTION_DATE TIMESTAMP,
SOURCE_FILE VARCHAR,
LOAD_TIMESTAMP TIMESTAMP
);

SELECT *
FROM (

SELECT *,
ROW_NUMBER() OVER (
PARTITION BY TRANSACTION_ID
ORDER BY LOAD_TIMESTAMP DESC
) AS RN
FROM CUSTOMER_TRANSACTIONS
)

WHERE RN = 1;

Image 12
https://github.com/user-attachments/assets/5ff53e5a-ae2c-4c09-bafa-c1a5b49abb87

COPY INTO protects against reloading previously loaded files, but it
does not guarantee business-key uniqueness across different files.

Step 3 - Handle malformed records

TRANSACTION_ID,CUSTOMER_ID,AMOUNT,TRANSACTION_DATE
T001,C101,500,2026-11-13
T002,C102,ABC,2026-11-13
T003,C103,700,2026-11-13

T004,C104,INVALID_DATE,2026-11-13

We have three important ON_ERROR options.

Option                   Behaviour                                      Use case
ABORT_STATEMENT        Stops the load when an error is encountered        Strict data quality
CONTINUE               Loads valid records and skips erroneous records        Partial ingestion

SKIP_FILE        Skips the entire file if errors are encountered        File-level atomicity

Image 13
https://github.com/user-attachments/assets/dd6aa276-b2f8-44fd-a80d-21bb83b56108

For our scenario, I would consider CONTINUE when the business wants
valid records from a partially corrupted file.

COPY INTO CUSTOMER_TXN_RAW
FROM @CUSTOMER_TXN_STAGE
FILE_FORMAT = (FORMAT_NAME = 'CUSTOMER_CSV_FORMAT')
ON_ERROR = 'CONTINUE';

One important distinction: CONTINUE skips rows that Snowflake identifies
as load errors. It does not automatically create a quarantine table
containing all rejected source records.

explicit error-management process.

How do we identify malformed records?

Image 14
https://github.com/user-attachments/assets/0f62f96e-f301-40b8-b016-1412377598b1

VALIDATION_MODE               VALIDATE table function

VALIDATION_MODE

We can validate files without actually loading the data.

COPY INTO CUSTOMER_TXN_RAW
FROM @CUSTOMER_TXN_STAGE
FILE_FORMAT = (FORMAT_NAME = 'CUSTOMER_CSV_FORMAT')
VALIDATION_MODE = 'RETURN_ALL_ERRORS';

This helps identify:
- Invalid numeric conversions.
- Invalid date formats.

- Parsing errors.

Image 15
https://github.com/user-attachments/assets/16987500-a427-49e1-ad62-12d8ca0581e8

- Column conversion errors.

- Other file-level parsing issues.
Note that RETURN_ALL_ERRORS is particularly useful for files that were

previously partially loaded.

VALIDATE table function

If we have already executed COPY INTO and some records failed, we can
inspect the errors:

SELECT *

FROM TABLE(
VALIDATE(
CUSTOMER_TXN_RAW,
JOB_ID => '<COPY_QUERY_ID>'
[SQL cut off at the bottom of the image.]

This helps troubleshoot the original load.

Image 16
https://github.com/user-attachments/assets/ad4e8435-8c47-4048-8673-33699f707b42

Important interview distinction
VALIDATION_MODE validates but does not load data.

VALIDATE() examines errors from a previous COPY operation.

ON_ERROR = CONTINUE allows valid records to load while skipping records
with detected errors.

These three mechanisms serve different purposes.

Snowflake Documentation+1

Image 17
https://github.com/user-attachments/assets/9c8dfbf5-91cd-4ea5-a255-7cf388889936

Step 4 - Handle schema inconsistency failures

Suppose our original file contains:
TRANSACTION_ID,CUSTOMER_ID, AMOUNT, TRANSACTION_DATE

But the source system changes its structure:

TRANSACTION_ID,CUSTOMER_ID, AMOUNT , TRANSACTION_DATE, CURRENCY

AMOUNT = 500.20               AMOUNT = FIVE HUNDRED

These are two different problems.
- Structural schema drift: columns added, removed, renamed, or
reordered.

- Data type drift: an existing field contains values incompatible with
the expected type.

Image 18
https://github.com/user-attachments/assets/53699cbd-3671-472a-9cef-a7baaa7a3b04

I would introduce a schema validation layer before loading data into the
final bronze table.

For CSV, schema validation can be implemented by comparing the header
against an expected schema maintained in a metadata table.

For Parquet, we can inspect the file schema using Snowflake's
INFER_SCHEMA() function.

What should happen to the failed files?

1. Mark both files as SCHEMA_FAILED.
2. Capture the expected schema and actual schema.
3. Store the error details in an ingestion control table.
4. Notify the source-system team.
5. Correct the file or update the approved schema mapping.
6. Revalidate the corrected file.
7. Reprocess it through the ingestion pipeline.

Image 19
https://github.com/user-attachments/assets/f53be911-a31f-444c-902c-241a722b90c4

Schema drift should be treated as a controlled data contract change, not
simply as a COPY INTO error.

Step 5 - Maintain an ingestion control table

This is one of the most important parts of a production-grade
implementation.

I would not depend entirely on Snowflake's internal load history.

I would create a custom ingestion control table to maintain the
lifecycle of every file.

CREATE TABLE INGESTION_CONTROL (
FILE_NAME VARCHAR,
FILE_CONTENT_KEY VARCHAR,
FILE_SIZE NUMBER,
BATCH_ID VARCHAR,
TARGET_TABLE VARCHAR,

Image 20
https://github.com/user-attachments/assets/da09800d-5be1-499a-950d-97db99adbfb3

CREATE TABLE INGESTION_CONTROL (
FILE_NAME VARCHAR,
FILE_CONTENT_KEY VARCHAR,
FILE_SIZE NUMBER,
BATCH_ID VARCHAR,
TARGET_TABLE VARCHAR,
STATUS VARCHAR,
ROWS_PARSED NUMBER,
ROWS_LOADED NUMBER,
ERROR_COUNT NUMBER,
ERROR_MESSAGE VARCHAR,
FIRST_LOAD_TIME TIMESTAMP,
LAST_REPROCESS_TIME TIMESTAMP,
RETRY_COUNT NUMBER

);

Image 21
https://github.com/user-attachments/assets/048fd9d1-8e15-4436-9a91-447a548d42d7

Recommended file statuses

Status       Meaning
DISCOVERED       File detected in S3

VALIDATING       Schema and format validation running

LOADED       All eligible records loaded
PARTIAL_SUCCESS       Some records loaded, some rejected

SCHEMA_FAILED       Schema validation failed

LOAD_FAILED       COPY operation failed

REPROCESS_PENDING       Waiting for correction or retry

REPROCESSED              Reprocessing completed

Image 22
https://github.com/user-attachments/assets/83d8c5a6-580d-4170-a2c9-7378e799d0ae

Step 6 - Implement safe failed-file reprocessing

Suppose txn_004.csv failed because the source system supplied an invalid
amount field.

The source team corrects the file and uploads it again.

How do we reload it?

Approach 1: Reprocess using FORCE = TRUE

COPY INTO CUSTOMER_TXN_RAW
FROM @CUSTOMER_TXN_STAGE
FILES = ('txn_004.csv')
FILE_FORMAT = (FORMAT_NAME = 'CUSTOMER_CSV_FORMAT')
ON_ERROR = 'CONTINUE'
FORCE = TRUE;

It instructs Snowflake to reload files even if its load metadata
indicates they were already loaded.

Image 23
https://github.com/user-attachments/assets/b862fda9-59ef-43d3-8dc4-fbfc3d8bc811

Important warning
Using FORCE = TRUE can introduce duplicate records.

Consider this example:

Initial ingestion:

Transaction        Result
T001        Loaded
T002        Loaded
T003        Malformed

After correcting the file, we reprocess it using FORCE = TRUE.

Transaction        Result

T001        Loaded again

T002        Loaded again
T003        Loaded

Now T001 and T002 are duplicated.

Therefore, I would never use FORCE = TRUE as the only reprocessing

Image 24
https://github.com/user-attachments/assets/fae7c826-b539-412d-9248-b98fdfbd802c

Therefore, I would never use FORCE = TRUE as the only reprocessing
strategy.
Approach 2: Reprocess through a staging table and MERGE
This is my preferred production approach.

The process is:
1. Identify the failed file.
2. Reprocess it into a temporary or dedicated staging table.
3. Validate the records.
4. Deduplicate based on business keys.
5. Use MERGE to insert new transactions or update existing ones.
6. Mark the file as successfully reprocessed.

Image 25
https://github.com/user-attachments/assets/9fb0c96a-6c39-44c1-8ec0-0b5a0ed77715

perform a business-key deduplication and merge.

One additional production consideration: Snowflake standard tables do
not enforce primary-key uniqueness. We must ensure that the source of a
MERGE has one row per key and that concurrent ingestion processes cannot
race to insert the same business key.

Can we use VALIDATION_MODE and ON_ERROR together?

No. VALIDATION_MODE is a validation-only operation. It does not perform
the actual load. ON_ERROR controls error handling during loading.

What happens if we upload the same file after 64 days?
Snowflake's table load metadata expires after 64 days. Under certain

conditions, it cannot determine whether an older file was loaded
previously. By default, files with uncertain load status are skipped.
LOAD_UNCERTAIN_FILES = TRUE can be used to attempt loading them, but
this requires additional duplicate protection.

Image 26
https://github.com/user-attachments/assets/fd0b790d-31dd-4238-b4a6-7a9b7ca1eec9

Snowpipe supports continuous, event-driven file ingestion.

Snowpipe Architecture — Automated Data Ingestion to Snowflake

Source Systems: Insurance Applications / External Systems
AWS S3 Landing Bucket: Amazon S3 (Landing Bucket); CSV / JSON / Parquet Files
S3 Event Notification: Amazon SQS (Notification Queue)
Snowpipe: Snowpipe (Automatic File Ingestion)
Snowflake: RAW / BRONZE Table (Staged Data)

How it Works
1. Source systems export data files to AWS S3 (Landing).
2. S3 triggers an event notification to Amazon SQS.
3. SQS notifies Snowpipe.
4. Snowpipe automatically ingests the files into Snowflake RAW / BRONZE tables.

Create a Snowpipe:

CREATE PIPE CLAIMS_PIPE
    AUTO_INGEST = TRUE
AS
COPY INTO RAW_CLAIMS
FROM @CLAIMS_STAGE
[SQL continues in image 27.]

Image 27
https://github.com/user-attachments/assets/5cae6c27-b125-4bd8-9411-1794d4259cfe

Feature

Processing

Trigger
Compute

Latency
Cost model

Best use case

CREATE PIPE CLAIMS_PIPE
AUTO_INGEST = TRUE
AS
COPY INTO RAW_CLAIMS
FROM @CLAIMS_STAGE
FILE_FORMAT = (
TYPE = CSV
SKIP_HEADER = 1
)

ON_ERROR = 'CONTINUE';

COPY INTO

Batch

Manual or scheduled
User-managed virtual warehouse

Depends on schedule
Warehouse credits

Bulk ingestion

Snowpipe

Continuous/event-driven

File notifications
Snowflake-managed serverless

Near real-time
Snowpipe serverless credits

Continuous file ingestion

Image 28
https://github.com/user-attachments/assets/aa1a89bf-f236-481e-be6a-b7add211d481

Can Snowpipe process files from AWS S3 automatically?

Answer: Yes. Configure an external stage, storage integration, S3 event
notifications, and a Snowpipe with AUTO_INGEST enabled

What happens if the same file notification is received twice?

Answer: Snowpipe maintains file-loading metadata to prevent repeated
loading of previously processed files within its metadata retention
behavior. However, this is not a guarantee of business-record
uniqueness. I would implement downstream deduplication and
reconciliation.

Can Snowpipe load historical files?

Answer: Yes. Historical files can be loaded using COPY INTO or
Snowpipe's REST API-based file notification mechanism, depending on the

[Text cut off at the bottom of the image.]

Image 29
https://github.com/user-attachments/assets/3008f291-086a-4bf9-8fc9-6e5d263a65fb

Question 3: Implementing Incremental Data Loading Using Streams and
Tasks

The source system sends approximately 10 million records daily.

The requirement is:

Detect new records.    Detect updated records.     Detect deleted records.

Process only changed records.     Avoid reprocessing the entire source table.

Maintain a target table in Snowflake.

The business wants data availability within 15 minutes.

How would you implement an incremental CDC pipeline using Snowflake
Streams and Tasks?

use a combination of Streams, Tasks, and MERGE.

Image 30
https://github.com/user-attachments/assets/39283d1c-bfb9-4144-ab6f-963bba18a274

Step 1: Create the source table

CREATE TABLE CUSTOMER_SOURCE (
    CUSTOMER_ID NUMBER,
    CUSTOMER_NAME VARCHAR,
    EMAIL VARCHAR,
    CUSTOMER_STATUS VARCHAR,
    UPDATED_AT TIMESTAMP
);

Step 2: Create a standard stream

CREATE STREAM CUSTOMER_STREAM
    ON TABLE CUSTOMER_SOURCE;

A standard stream captures inserts, updates, and deletes as change data.

For updates, Snowflake exposes the before and after records through
change metadata.

Step 3: Create the target table

CREATE TABLE CUSTOMER_TARGET (

Step 4: Process changes using MERGE

MERGE INTO CUSTOMER_TARGET T
USING (

[The two SQL examples are cut off here and continue in image 31.]

Image 31
https://github.com/user-attachments/assets/ea9f521d-7938-4281-a1e5-6ffcf99155f7

Step 3: Create the target table

CREATE TABLE CUSTOMER_TARGET (
CUSTOMER_ID NUMBER,
CUSTOMER_NAME VARCHAR,
EMAIL VARCHAR,
CUSTOMER_STATUS VARCHAR,
UPDATED_AT TIMESTAMP
);

MERGE INTO CUSTOMER_TARGET T
USING (
SELECT *
FROM CUSTOMER_STREAM
QUALIFY ROW_NUMBER() OVER (
PARTITION BY CUSTOMER_ID
ORDER BY UPDATED_AT DESC
) = 1
) S
ON T.CUSTOMER_ID = S.CUSTOMER_ID

WHEN MATCHED
AND METADATA$ACTION = 'DELETE'
THEN DELETE

Image 32
https://github.com/user-attachments/assets/59dc6ff9-85e0-47d4-93fe-cf69984bcb3c

Step 5: Automate using a Task

CREATE TASK CUSTOMER_CDC_TASK
WAREHOUSE = COMPUTE_WH
SCHEDULE = '15 MINUTE'
WHEN SYSTEM$STREAM_HAS_DATA('CUSTOMER_STREAM')
AS
CALL PROCESS_CUSTOMER_CDC();

Here, PROCESS_CUSTOMER_CDC() represents a stored procedure containing
the production CDC logic.

Image 33
https://github.com/user-attachments/assets/71a0431e-b3f9-46c5-b435-9245fcfb4798

Step 6: Enable the task

ALTER TASK CUSTOMER_CDC_TASK RESUME;

What is the difference between a standard stream and an append-only
stream?

Standard stream captures inserts, updates, and deletes.
Append-only stream captures inserts only.
If the source is purely append-based, append-only streams can be more
efficient.

Does querying a stream consume its records?

Image 34
https://github.com/user-attachments/assets/e98efbae-3b1e-4559-98aa-847fc7227304

Does querying a stream consume its records?

Simply selecting from a stream does not advance its offset. The offset
advances when the stream is consumed in a committed DML transaction.

What happens if a stream becomes stale?

The stream can no longer access the required historical change data. It
needs to be recreated, and the pipeline may require a controlled
reinitialization or reconciliation.

How would you avoid duplicate processing?

Business-key-based MERGE.
Deterministic event ordering.
Batch identifiers.
Transactional processing.
Idempotent retry logic.
Source-to-target reconciliation.

Can multiple consumers use the same stream?

A stream has a single offset. If independent consumers need in[cut off]
change consumption, I would generally create separate streams [cut off]
same source object.

Image 35
https://github.com/user-attachments/assets/30902f98-5f43-4361-bd2c-4c715a7d7341

Question 4: Handling Semi-Structured Data Using VARIANT

How would you design the ingestion and transformation process for
inconsistent JSON data?

Snowflake supports semi-structured data using the VARIANT data type.

Step 1: Create a raw table

CREATE TABLE RAW_POLICY (
POLICY_DATA VARIANT,
INGESTION_TIME TIMESTAMP
);

Step 2: Extract customer details

SELECT
POLICY_DATA:policy_id::NUMBER AS POLICY_ID,
POLICY_DATA:customer.name::STRING AS CUSTOMER_NAME,
POLICY_DATA:customer.city::STRING AS CITY
FROM RAW_POLICY;

Step 3: Flatten the coverage array

Image 36
https://github.com/user-attachments/assets/266b6afe-1551-4f72-b8b3-25db4afcb582

Step 3: Flatten the coverage array

SELECT
    R.POLICY_DATA:policy_id::NUMBER AS POLICY_ID,
    F.VALUE:type::STRING AS COVERAGE_TYPE,
    F.VALUE:amount::NUMBER AS COVERAGE_AMOUNT
FROM RAW_POLICY R,
LATERAL FLATTEN(
    INPUT => R.POLICY_DATA:coverage
) F;

Raw layer: Store original JSON.
Bronze layer: Preserve source structure and ingestion metadata
Silver layer: Flatten and standardize attributes.
Gold layer: Build business-ready policy and coverage models.

Image 37
https://github.com/user-attachments/assets/c24223a4-0282-472d-9b79-f37ce966d6af

Constraint                    Enforced?             Purpose

NOT NULL Yes                           Rejects NULL inserts

UNIQUE                                 No                           Documentation + optimizer hint only
PRIMARY KEY                      No                              Documentation + optimizer hint only
FOREIGN KEY                   No                         Documentation + optimizer hint only

CHECK constraints are not supported at all in Snowflake — there's no way to define, e.g.,
CHECK (amount > 0).

Image 38
https://github.com/user-attachments/assets/8261f0c5-4521-4b64-8a8e-34b0201ada25
```sql
CREATE OR REPLACE SEMANTIC VIEW my_semantic_view_range_join
TABLES (
my_events PRIMARY KEY (event_id),
my_time_periods UNIQUE (start_time, end_time)
CONSTRAINT my_time_period_range DISTINCT RANGE BETWEEN start_time AND end_time EXCLUSIVE
)

RELATIONSHIPS (
my_time_periods_for_events AS
my_events(event_timestamp) REFERENCES
my_time_periods(BETWEEN start_time AND end_time EXCLUSIVE)

DIMENSIONS (...)

METRICS(...)
)
```
