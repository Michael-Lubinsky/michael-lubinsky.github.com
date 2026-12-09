## Snowflake offers three main ways to use AI and ML: 
 - call AI models from SQL, 
 - build assistants that query your data, 
 - train and deploy your own predictive models.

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

That’s a simple place to start if you already work in Snowflake SQL. 
The function uses a hosted model, so you can try it on a small set of rows without training one. Model availability varies by region. [Cortex AI Functions docs](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql)


**Cortex Agents is Snowflake’s managed platform for building AI agents.** An agent can take a request, choose which tools to call, use the results to decide what to do next, and combine the findings into an answer.   
You can configure its instructions and tools, then call it from your own application through a REST API.
[Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) · [REST API](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-rest-api)

| Capability | What an agent can do |
|---|---|
| **Query structured data** | Use **Cortex Analyst** to turn questions into SQL using a semantic view that defines business metrics and relationships. |
| **Search documents** | Use **Cortex Search** to retrieve relevant passages from indexed documents and combine them with SQL results. |
| **Calculate and visualize** | Run Python in an isolated environment for calculations and generate charts from results. |
| **Take actions** | Call configured stored procedures, user-defined functions, or external tools through **Model Context Protocol (MCP)** connectors. |
| **Reuse workflows** | Use packaged **agent skills** for repeatable tasks or access tools from other agents through **agent toolsets**. |

[Snowflake’s agent tool reference](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)

For example, ask **“Why did returns increase last month?”**
A Cortex Agent could query returns by product and region, search support tickets for recurring complaints, and chart where the increase was concentrated.  
If you also configure a ticket-creation tool and grant the required permissions, the agent could create a follow-up issue. 
Data access and actions depend on the caller’s Snowflake privileges and each tool’s execution context. [Access control and authentication](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-setup)

Snowflake also offers **CoWork** for business users to interact with agents and run multi-step research, 
and **Cortex Code** for developers and data teams to work on SQL, data pipelines, 
and ML workflows. 
For agents you build, Snowflake provides **evaluations and monitoring** so you can test responses and inspect tool calls, latency, and usage. [CoWork](https://docs.snowflake.com/en/user-guide/snowflake-cortex/snowflake-cowork) · [AI and ML overview](https://docs.snowflake.com/en/guides-overview-ai-features) · [Agent evaluations](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-evaluations) · [Monitoring](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-monitor)

## Snowflake's AI, agentic and ML capabilities

This is from my training knowledge (up to about mid-2026).
Snowflake renames and releases AI features often, so check [docs.snowflake.com](https://docs.snowflake.com) before relying on exact names or GA status.

Most of the AI features sit under the **Snowflake Cortex AI** brand. 
The ML features fall under **Snowflake ML**.

## 1. LLM functions in SQL (Cortex AISQL)
These let you call LLMs from SQL over tables, text, documents, images and audio:
- **`AI_COMPLETE`**: general prompting. It can use hosted models from Anthropic (Claude), OpenAI, Meta (Llama), Mistral, DeepSeek and Snowflake's own Arctic.
- **Task-specific functions**: `AI_CLASSIFY`, `AI_FILTER` (an LLM-based WHERE clause), `AI_AGG` / `AI_SUMMARIZE_AGG` (aggregate across rows), `AI_EXTRACT`, `AI_SENTIMENT`, `AI_TRANSLATE`, `AI_REDACT`
- **Unstructured data**: `AI_PARSE_DOCUMENT` (OCR and layout for PDFs), `AI_TRANSCRIBE` (audio), and image input for multimodal models
- **Embeddings and vectors**: `AI_EMBED`, `AI_SIMILARITY`, a native `VECTOR` data type, and vector similarity functions
- **Cortex Fine-tuning**: fine-tune some open models on your own data
- **Cortex Guard**: filters unsafe LLM output

## 2. Retrieval and text-to-SQL
- **Cortex Search**: managed hybrid search (vector plus keyword, with reranking) over your text. It's the main building block for RAG.
- **Cortex Analyst**: natural language to SQL over structured data. You describe the business meaning of your tables in **semantic views** or semantic model YAML files.
- **Cortex Knowledge Extensions**: third-party content (for example, news publishers) shared through the Marketplace and searchable by your agents

## 3. Agentic features
- **Cortex Agents**: managed agents that plan, choose tools (Cortex Analyst, Cortex Search, custom tools and stored procedures), run them and answer. You can use them through an API or build them in Snowsight.
- **Snowflake Intelligence**: a chat interface for business users, built on Cortex Agents, where they can ask questions across structured and unstructured data
- **Snowflake-managed MCP server**: exposes Cortex Search, Cortex Analyst and agents to external MCP clients (Claude, Cursor and others)
- **Cortex Code / Snowflake Copilot**: AI assistants for writing SQL and Python and for data engineering inside Snowflake
- **Data Science Agent**: generates ML pipelines in Notebooks
- **AI Observability**: evaluation and tracing for LLM and agent apps, based on TruLens

## 4. Machine learning (Snowflake ML)
- **Snowflake Notebooks** on the Container Runtime, with CPUs/GPUs and preinstalled PyTorch, XGBoost and other libraries
- **Snowpark ML**: preprocessing and training APIs that run where the data is, plus distributed training and HPO
- **ML Jobs**: run training code from an external IDE on Snowflake compute
- **Feature Store**: managed features with automatic refresh
- **Model Registry**: versioning and governance for models, including ones trained outside Snowflake (sklearn, PyTorch, Hugging Face and others)
- **Model Serving**: inference in warehouses, or on GPUs through **Snowpark Container Services**
- **ML Observability and lineage**: drift and performance monitoring, and tracking from data to features to model
- **Experiment tracking**

## 5. No-code ML functions
- `FORECAST` (time series), `ANOMALY_DETECTION`, `CLASSIFICATION` and `TOP_INSIGHTS`, all usable from SQL without ML expertise

## 6. Supporting infrastructure
- **Snowpark Container Services**: run any container, including open-source LLMs, on GPUs inside Snowflake
- **Streamlit in Snowflake**: build chat and AI apps
- **Openflow**: ingestion, including unstructured sources (SharePoint, Slack and others) for RAG
- **Horizon**: governance, so access control and masking also apply to AI features

**The main selling point:** your data stays inside Snowflake's security and governance boundary, and the LLMs run there too. Most features are billed per token or credit through your Snowflake account.
