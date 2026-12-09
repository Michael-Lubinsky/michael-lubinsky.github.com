## AWS’s AI stack has three core services  

- **Amazon Bedrock** for using foundation models, 
- **Amazon Bedrock AgentCore** for running AI agents, 
- **Amazon SageMaker AI** for training and deploying models.

 They sit between AWS’s data and compute infrastructure and its ready-made AI applications.
- [AWS generative AI decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html)

| Layer | AWS services | What you use them for |
|---|---|---|
| **AI applications** | **AWS Quick**, **Kiro** | Quick helps business users find answers, analyze data, and act across work tools. Kiro is a coding agent. [AWS AI services](https://aws.amazon.com/ai/services/) |
| **Agent development and operations** | **Amazon Bedrock AgentCore** | Run agents built with frameworks such as LangGraph or Strands. Add memory, connect tools through MCP, control permitted actions, and monitor and evaluate runs. Agents can use models hosted inside or outside Bedrock. [AgentCore docs](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/) |
| **Foundation models and generative AI** | **Amazon Bedrock**, **Amazon Nova** | Bedrock is the managed service for calling models from Amazon and other providers. Nova is Amazon’s own model family. Bedrock also provides **Knowledge Bases** for retrieving relevant data and **Guardrails** for applying content controls. [Bedrock FAQ](https://aws.amazon.com/bedrock/faqs/) |
| **Custom ML and model hosting** | **Amazon SageMaker AI**, **SageMaker HyperPod** | Train, fine-tune, and deploy your own models. Use SageMaker AI for workloads such as churn prediction or custom model endpoints, and HyperPod for large distributed training workloads. [Bedrock vs. SageMaker AI](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/bedrock-or-sagemaker.html) |
| **Data and compute** | **S3**, **Redshift**, **EC2 GPUs**, **AWS Trainium** and **Inferentia** | Store documents in S3, query warehouse data in Redshift, and run training or inference on accelerated compute when you need infrastructure control. [AWS generative AI decision guide](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html) |


## The AWS AI stack

AWS groups its AI offerings into three layers 
- infrastructure, 
- models and tools
- applications and agents 

plus the data services that support them.

## 1. Infrastructure (bottom layer)
- **GPU instances**: EC2 P5/P5e/P6 with NVIDIA H100, H200, B200 and GB200
- **Custom AWS chips**: **Trainium** (Trn2, Trn3) for training and **Inferentia2** for cheaper inference, programmed through the **Neuron SDK**
- **SageMaker HyperPod**: managed, resilient clusters for large-scale training and fine-tuning
- **EC2 UltraClusters** and **EFA** networking for multi-node training

## 2. Models and building blocks (middle layer)

### Amazon Bedrock: managed access to foundation models
- **Models**: Anthropic Claude, Meta Llama, Mistral, Cohere, AI21, Stability AI, DeepSeek, Qwen, OpenAI's open-weight models, and Amazon's own **Nova** family (text, image with Canvas, video with Reel, speech-to-speech with Sonic)
- **Knowledge Bases**: managed RAG, including structured data (text-to-SQL) and graph RAG
- **Guardrails**: content filters, PII redaction, and grounding and hallucination checks
- **Customization**: fine-tuning, model distillation, and importing your own model weights
- **Operations**: prompt caching, intelligent prompt routing, batch inference, model evaluation and prompt management
- **Bedrock Data Automation**: extracts content from documents, images, audio and video

### Amazon SageMaker AI: classic machine learning
- Studio, notebooks, training jobs, **JumpStart** (a model hub), Pipelines (MLOps), Model Registry, Feature Store, **Clarify** (bias and explainability), Model Monitor, inference endpoints, and **Canvas** (no-code)
- **SageMaker Unified Studio**: the newer combined environment for data, analytics and AI on a lakehouse

## 3. Agentic features
- **Amazon Bedrock AgentCore**: infrastructure for running agents built with any framework or model. Its parts are Runtime, Memory, Gateway (turns APIs into MCP tools), Identity, Observability, a Code Interpreter, a Browser, and policy and evaluation features.
- **Bedrock Agents**: a simpler, fully managed agent builder
- **Strands Agents**: AWS's open-source Python SDK for agents
- **Nova Act**: agents that act in a web browser
- **AWS MCP servers**: official MCP servers for AWS services and documentation
- **AWS Marketplace**: includes a section for buying third-party agents and tools

## 4. Applications (top layer)
- **Kiro**: an agentic IDE with spec-driven development
- **Amazon Q Developer**: a coding assistant for the IDE, CLI and console
- **Amazon Quick Suite** (formerly Q Business and QuickSight): an AI assistant for employees, plus BI, research and automation agents
- **AWS Transform**: agents that migrate and modernize code (mainframe, .NET, VMware)
- **"Frontier agents"** announced at re:Invent 2025: longer-running autonomous agents for coding, security and DevOps
- **Amazon Connect**: AI features for contact centers

## 5. Ready-made AI services (older, single-purpose)
- **Rekognition** (images and video),
- **Textract** (documents), 
- **Comprehend** (NLP), 
- **Transcribe** (speech to text), 
- **Polly** (text to speech), 
- **Translate**, 
- **Lex** (chatbots), 
- **Personalize** (recommendations), 
- **HealthScribe** (clinical notes). 

Some older services, such as Forecast and Fraud Detector, no longer accept new customers.

## 6. Data for AI
- **Vector storage**: **S3 Vectors** (cheap, built into S3), OpenSearch, Aurora and RDS (with pgvector), MemoryDB and Neptune Analytics
- **Search**: Kendra (enterprise search)
- **Data pipelines and governance**: Glue, Redshift, Lake Formation and DataZone

## Compared with Snowflake
- **Snowflake** brings AI to data you already keep in Snowflake, mostly through SQL, with little infrastructure to manage.
- **AWS** gives you every layer, from chips to finished apps. That's much more flexible, but you have to put the pieces together yourself, usually Bedrock plus AgentCore plus your own data services.

Many companies use both.   
For example, Snowflake can serve as the data platform   
while Bedrock or SageMaker powers custom AI apps. 
Snowflake runs on AWS, and Claude is available on both platforms.


In **Snowflake terms**, 
- Bedrock model APIs cover many of the same tasks as **Cortex AI Functions**, 
- Bedrock Knowledge Bases cover the document-retrieval role of **Cortex Search**, 
- SageMaker AI covers much of the model lifecycle handled by **Snowflake ML**. 

For an agent like the returns investigator , **AgentCore** can run the agent, 
- **Bedrock** can supply its model, 
- **Knowledge Bases** can retrieve support-ticket evidence, 
- a configured **Redshift query tool** can provide the returns data. That SQL tool is a separate integration, which is where the analogy to Snowflake’s built-in **Cortex Analyst** matters. [AgentCore FAQ](https://aws.amazon.com/bedrock/agentcore/faqs/) · [Snowflake Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)
