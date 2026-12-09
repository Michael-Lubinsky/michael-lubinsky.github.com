## Snowflake offers three main ways to use AI and ML: 
 - call AI models from SQL, 
- build assistants that query your data, 
-  train and deploy your own predictive models.

| If you want to… | Use | What it does |
|---|---|---|
| Summarize support tickets, classify feedback, or extract fields from invoices | **Cortex AI Functions** | Call hosted models from SQL. Functions include `AI_COMPLETE`, `AI_CLASSIFY`, `AI_EXTRACT`, `AI_PARSE_DOCUMENT`, `AI_TRANSCRIBE`, and `AI_EMBED`. [AI Functions docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql) |
| Ask “What were sales by region last quarter?” | **Cortex Analyst** | Turns a plain-English question into SQL using a semantic view that defines your business metrics and relationships. [Cortex tools docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) |
| Build a chatbot that answers questions from internal documents | **Cortex Search and Cortex Agents** | Search retrieves relevant passages. An agent can use those passages alongside SQL results from Cortex Analyst to answer a question. [Cortex Agents docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) |
| Forecast sales or detect unusual spikes | **Built-in ML Functions** | Run common predictive tasks, such as forecasting and anomaly detection, from SQL. [Snowflake AI and ML overview](https://docs.snowflake.com/en/guides-overview-ai-features) |
| Train a custom churn, fraud, or demand model | **Snowflake ML** | Build features with Feature Store, train Python models on CPU or GPU, track experiments, deploy models through Model Registry, and monitor performance and drift. You can also register models trained elsewhere. [Snowflake ML docs](https://docs.snowflake.com/en/developer-guide/snowflake-ml/overview) |

For a concrete SQL example, this classifies each support ticket using labels you supply:

```sql
SELECT ticket_id,
       AI_CLASSIFY(ticket_text, ['Billing', 'Technical', 'Other']) AS category
FROM support_tickets;
```

That’s a simple place to start if you already work in Snowflake SQL. The function uses a hosted model, so you can try it on a small set of rows without training one. Model availability varies by region. [Cortex AI Functions docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql)
