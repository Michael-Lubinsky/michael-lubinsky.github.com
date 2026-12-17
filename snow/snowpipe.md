Your application calls the **Snowpipe REST API** to tell Snowflake which files to load. 
For your `@my_s3_stage` example, the flow is:

1. Upload `orders/orders_001.csv` to the S3 location behind the stage.
2. Call the pipe’s `insertFiles` endpoint with the file path **relative to the stage**.
3. Snowpipe queues the file and runs the `COPY INTO` statement defined in the pipe. [Snowpipe REST loading guide](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-rest-overview)

Assuming `ORDERS_PIPE` already exists and `JWT` contains a valid Snowflake key-pair authentication token:

```bash
curl -X POST \
  "https://myorg-myaccount.snowflakecomputing.com/v1/data/pipes/MYDB.MYSCHEMA.ORDERS_PIPE/insertFiles?requestId=$(uuidgen)" \
  -H "Authorization: Bearer ${JWT}" \
  -H "Content-Type: application/json" \
  -d '{"files":[{"path":"orders/orders_001.csv"}]}'
```

The request sends **the file path**. Snowpipe reads the CSV directly from S3. An **HTTP 200** acknowledges the submission. Use `insertReport` or `COPY_HISTORY` to confirm the rows were loaded. [Snowpipe REST API reference](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-rest-apis)
