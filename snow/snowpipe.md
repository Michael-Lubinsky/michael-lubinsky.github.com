## Snowflake Integration with external datasources

<https://b-art-b.github.io/snowflake-ecosystem-2026/topics/snowflake-topic-2026-data-engineering.html#decide>

<https://www.ukfirmiq.com/blog/reading-append-only-aws-data-in-snowflake-with-iceberg>

## Snowpipe

<https://www.snowflake.com/en/developers/guides/getting-started-with-snowpipe/>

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
