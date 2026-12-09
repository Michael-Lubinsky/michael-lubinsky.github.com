## LLM 

<https://habr.com/ru/articles/1116592/>

<https://habr.com/ru/articles/1117688/>

<https://habr.com/ru/articles/1098612/>

<https://emil14.github.io/llms-for-the-rest-of-us/>

<https://sebastianraschka.com/llm-architecture-gallery/>

<https://habr.com/ru/articles/1111136/> LLM quality metrics

<https://marigostra.ru/materials/nlp.html>

<https://www.youtube.com/watch?v=CBgB_VJcutw> LLM Internals

LoRa
<https://medium.com/data-and-beyond/lora-from-scratch-two-small-matrices-instead-of-a-million-weights-ab5b32bc3124>

<https://github.com/Shubhamsaboo/awesome-llm-apps>

<https://leanpub.com/transformers-large-language-models/> E-Book

<https://www.amazon.com/dp/B0DC4NYLTN> Paper Book

How LLM  serving works: <https://www.youtube.com/watch?v=vM3kzJIPvvw>  vLLM and SGLang

<https://www.youtube.com/watch?v=I2QhfZ0aVmk>  LLM Inference Engines 

<https://huggingface.co/spaces/nanotron/ultrascale-playbook>

<https://thinkingmachines.ai/news/inkling-2-mini/>


<https://github.com/kvfrans/lmpo> Language Model Policy Optimization

### Pydantic AI 
Описываете pydantic-модель, передаёте в конструктор — и дальше агент обязан вернуть данные по конкретной схеме. Невалидный ответ не пройдёт валидацию и уйдёт модели на переделку, кривой JSON больше не доедет до бизнес-логики, а result.output в вашем коде окажется уже готовым типизированным объектом 

<https://habr.com/ru/companies/bothub/articles/1099642/>

### Instructor
Built on top of Pydantic, Instructor provides type-safe data extraction with automatic validation, retries, and streaming support.
```
Key Features for LLM Data Extraction¶
Structured Outputs: Define Pydantic models to specify exactly what data you want from your LLM

Automatic Retries: Built-in retry logic when validation fails - no more manual error handling

Data Validation: Leverage Pydantic's powerful validation to ensure response quality

Streaming Support: Real-time processing of partial responses and lists

Multi-Provider: Works with OpenAI, Anthropic, Google, Mistral, Cohere, Ollama, DeepSeek, and 15+ LLM providers

Type Safety: Full IDE support with proper type inference and autocompletion

Open Source Support: Run any open source model locally with Ollama, llama-cpp-python, or vLLM
```
<https://python.useinstructor.com/>



### Langfuse
An open-source, self-hostable observability platform that tracks every step of an LLM application as a nested execution trace. It records raw inputs, context chunks, templated prompts, tool calls, latencies, and token costs per step. Beyond debugging, it offers prompt version management, user/feature cost attribution, and dataset tracking. Self-hosting ensures full control over user prompts and retrieved documents without sending sensitive data to external vendors.

### Ragas
An open-source evaluation framework that uses specialized metrics (faithfulness, answer relevancy, context precision, context recall) to pinpoint failures in RAG systems. It cleanly separates retrieval errors (missing facts in context) from generation errors (LLM ignoring retrieved facts). Because evaluations are driven by an LLM-as-a-judge, it provides a quantitative scoreboard to track relative performance across iterations without requiring manual human annotations.

### DeepEval
An open-source LLM testing framework that integrates evaluation directly into standard developer workflows via Pytest. Instead of manual checks or notebook-bound evaluations, it lets you express behavioral requirements as unit tests, asserting quality thresholds across metrics like hallucination, answer relevancy, or custom G-Eval criteria written in plain English. Running this suite inside CI/CD pipelines turns prompt changes from risky acts of faith into verifiable pull requests, catching silent edge-case regressions before code reaches production.


<https://www.reddit.com/r/LLMDevs/>

<img width="800" height="895" alt="image" src="https://github.com/user-attachments/assets/8a387c1a-bb05-4cd3-a796-187a25c11955" />

<img width="1080" height="1412" alt="image" src="https://github.com/user-attachments/assets/43f571d9-0a4c-4284-b43d-66e7878db587" />

<https://habr.com/ru/articles/1068944/> Топ вопросов с NLP собеседований

How to study any subject with LLM using Socratic method
<https://news.ycombinator.com/item?id=49092499>

<https://www.youtube.com/watch?v=HNVaYYxmwLU> Open Models Coding Essentials – Running LLMs Locally and in the Cloud Course

<https://www.youtube.com/watch?v=BFH9D05UFvM> Unsloth Studio 

<https://github.com/bevibing/socrates-skill>

<https://habr.com/ru/articles/1082936/>
- RLHF - общий подход к обучению модели с использованием обратной связи.
- PPO - более ранний и ресурсоёмкий вариант, обычно использующий отдельную value model.
- GRPO - подход без отдельного critic, где baseline вычисляется по группе ответов.
- DPO - метод, который обучается непосредственно на парах предпочтительных и не-предпочтительных ответов.

<https://en.wikipedia.org/wiki/List_of_large_language_models>

<https://en.wikipedia.org/wiki/Lists_of_open-source_artificial_intelligence_software>

<https://habr.com/ru/companies/bothub/articles/1064512/> Reasoning Model 

<https://habr.com/ru/articles/1061750/>

<https://habr.com/ru/articles/1044418/> Топ вопросов по LLM: стратегии генерации текста и метрики оценки LLM

<https://habr.com/ru/companies/netologyru/articles/1052454/> Context engineering

<https://habr.com/ru/companies/bothub/articles/1052350/> LLM benchmarking

<https://www.freecodecamp.org/news/build-a-semantic-book-recommender-using-an-llm-and-python>

<https://habr.com/ru/companies/cloud_ru/articles/1058608/>

World models
<https://arstechnica.com/ai/2026/07/simulating-everything-sort-of-the-promise-and-limits-of-world-models/>

<img width="1080" height="1412" alt="image" src="https://github.com/user-attachments/assets/adc9480b-07cc-4103-a029-d159e22495b7" />


<https://habr.com/ru/companies/gpugo/articles/1056192/> local LLMs

<https://habr.com/ru/articles/1069422/> local LLMs

<https://habr.com/ru/articles/1055054/>

<https://www.0xkato.xyz/how-llms-actually-work/>

<https://web.stanford.edu/~jurafsky/slp3/>

### Inference

<https://habr.com/ru/companies/cloud_ru/articles/1050512/>

<https://pawankjha.substack.com/p/architecting-llm-inference-part-1> Inference Part 1

<https://pawankjha.substack.com/p/architecting-llm-inference-part-6> Inference Part 6

<https://medium.com/@the_turingetic_guy/large-scale-distributed-llm-inference-part-1-54343375c2c4>

<https://github.com/analyticalrohit/llms-from-scratch>

<https://github.com/FareedKhan-dev/train-llm-from-scratch>

<https://shbhmrzd.github.io/ai/ml-foundations/llm-training/2026/05/27/how-llms-process-text.html>

<https://shbhmrzd.github.io/ai/ml-foundations/llm-training/2026/05/29/how-llms-learn.html>

<https://awesomeneuron.substack.com/p/a-visual-guide-to-llms-part-1>

<https://awesomeneuron.substack.com/p/a-visual-guide-to-llms-part-2>

<https://arxiv.org/abs/2605.25998> Causal methods for LLM development and evaluation



<https://medium.com/@rtxtdfs/large-scale-distributed-llm-inference-part-2-modern-attention-mechanisms-that-make-large-scale-09ba8d6581e1>

<https://habr.com/ru/articles/1049872/>

<https://www.youtube.com/playlist?list=PLcsjsqLLSfNAz_J4tGrLSI--CzdYyhnj3>

Умножаем матрицы в библиотеке для LLM-расчётов • C • Live coding
<https://www.youtube.com/watch?v=gvFgDEq0cok>
Olga Pavlova

<https://github.com/jmaczan/tiny-vllm> C++ implementation on CUDA  
<https://www.deep-ml.com/projects> implementation from scratch

<https://simonwillison.net/2026/May/19/5-minute-llms/>

<https://news.ycombinator.com/item?id=48188183>

<https://www.llm-visualized.com/>

<https://www.youtube.com/@jbhuang0604>

<https://www.youtube.com/@underthehood444>

<https://github.com/HandsOnLLM/Hands-On-Large-Language-Models>

<https://arxiv.org/abs/2501.09223>

<https://www.youtube.com/watch?v=T3dCGPaCu5w> 
Теоретический туториал: Как учить большие языковые модели

<https://www.intoai.pub/p/build-and-train-an-llm-from-scratch>

Building AI Agents with Local Small Language Models
<https://machinelearningmastery.com/building-ai-agents-with-local-small-language-models/>

<https://sebastianraschka.com/llm-architecture-gallery/>
<https://habr.com/ru/articles/1011784/>  LLM architecture gallery

<https://github.com/springer-llms-deep-dive/llms-deep-dive-tutorials>

LLM Fine Tuning
<https://www.linkedin.com/posts/analyticalrohit_llms-fine-tuning-guide-ugcPost-7444367096463151104-TSda>

<https://www.youtube.com/watch?v=c9pLgg0w488> Olga Pavlova


NVIDIA GenAI & LLMs: Learn and Pass NCA-GENL Certification
<https://www.udemy.com/course/nvidia-nca-genl/>

<https://media.licdn.com/dms/document/media/v2/D561FAQFHrt2lGAhBZw/feedshare-document-sanitized-pdf/B56Zzf9WfcIYBE-/0/1773283929644?e=1773928800&v=beta&t=HJOfVk9ItfIMBCiWOe-lhu8jt64RPtZm-3HlVdesdPk>

<https://www.kdnuggets.com/10-python-libraries-every-llm-engineer-should-know>

LLAMA   <https://www.youtube.com/watch?v=kt9M82teAUs> LLAMA, 100500 вариантов её файнтюнинга
Ollama
<https://www.youtube.com/watch?v=P9qWek5LDUw>
 <https://realpython.com/ollama-python/>


<https://habr.com/ru/articles/1021832/> KV cache optimization

There are following competitive inference engines on the market: 
- vLLM
- SGLang
- TensorRT-LLM
- Triton Inference Server <https://www.youtube.com/watch?v=wo1QS0e3uog>

<https://habr.com/ru/articles/1016062/>  vLLM

## Karpathy

<https://www.youtube.com/watch?v=Y1SygpzRlns> (part 1) ru 
<https://www.youtube.com/watch?v=L1eculdyjPE>  (part 2) ru

<https://www.youtube.com/watch?v=zA_zJdUE-m8> ru

1️⃣ 𝗜𝗻𝘁𝗿𝗼 𝘁𝗼 𝗟𝗟𝗠𝘀 - Karpathy Best 1-hour overview of LLMs that exists.
 <youtu.be/zjkBMFhNj_g>

2️⃣ 𝗟𝗟𝗠 𝗙𝘂𝗻𝗱𝗮𝗺𝗲𝗻𝘁𝗮𝗹𝘀 - Stanford CS25 Academic rigor. Transformers, attention, emergent behavior.
→ <youtu.be/9vM4p9NN0Ts>

𝗕𝘂𝗶𝗹𝗱 𝗙𝗿𝗼𝗺 𝗦𝗰𝗿𝗮𝘁𝗰𝗵
3️⃣ 𝗡𝗲𝘂𝗿𝗮𝗹 𝗡𝗲𝘁𝘄𝗼𝗿𝗸𝘀: 𝗭𝗲𝗿𝗼 𝘁𝗼 𝗛𝗲𝗿𝗼 - Karpathy Build a language model from scratch in code.
 <https://lnkd.in/dDjFcVjV>

4️⃣ 𝗕𝘂𝗶𝗹𝗱 𝗚𝗣𝗧-𝟮 - Karpathy
→ Not a tutorial. An engineering masterclass.
→ youtu.be/l8pRSuU81PU

𝗗𝗲𝗲𝗽 𝗗𝗶𝘃𝗲𝘀
5️⃣ 𝗗𝗲𝗲𝗽 𝗗𝗶𝘃𝗲 𝗶𝗻𝘁𝗼 𝗟𝗟𝗠𝘀 - Karpathy
→ What actually happens under the hood at inference.
→ youtu.be/7xTGNNLPyMI

6️⃣ 𝗛𝗼𝘄 𝘁𝗼 𝗨𝘀𝗲 𝗟𝗟𝗠𝘀 - Karpathy Bridges theory and real-world application.
 <youtu.be/EWvNQjAaOHw>
```
Modern LLMs are decoder-only, while encoder-only models are somewhat
rare today, with old-school text embedding models from the BERT family
as a prominent example.
Many models in other modalities use an encoder-decoder architecture.
Whisper, a popular open model for audio transcription, uses an encoder
to process audio input and a decoder to generate text tokens.
```
<https://huggingface.co/learn/llm-course/chapter1>

 <https://machinelearningmastery.com/kv-caching-in-llms-a-guide-for-developers/>

<https://www.gilesthomas.com/2025/10/llm-from-scratch-20-starting-training-cross-entropy-loss>

<https://github.com/mlabonne/llm-course>

<https://github.com/springer-llms-deep-dive>

<https://arxiv.org/pdf/2501.09223>  Foundation of LLMs

<https://github.com/HandsOnLLM/Hands-On-Large-Language-Models> 

<https://habr.com/ru/articles/984248/>

<https://habr.com/ru/articles/984248/> гайд по экосистеме языковых моделей

<https://simonwillison.net/2025/Dec/31/the-year-in-llms/>


<https://mltechniques.com/product/ebook-state-of-the-art-in-genai-llms-creative-projects-with-solutions/> BOOK!


https://vanitaai.com/category/large-language-models/ LLM interview quetions

<https://github.com/Saivineeth147/awesome-llm-resources>

<https://growingswe.com/blog/microgpt>

<https://github.com/rasbt/LLMs-from-scratch>  Sebastian Rashka. Build LLM From Scratch

https://www.gilesthomas.com/2025/10/llm-from-scratch-20-starting-training-cross-entropy-loss

https://github.com/HandsOnLLM/Hands-On-Large-Language-Models

 Umar Jamil: builds ML + LLM techniques from scratch
[https://lnkd.in/gmbrMj7D](https://www.youtube.com/@umarjamilai)
 

От RLHF к DPO и дальше: как мы разучились бояться и полюбили выравнивание LLM
<https://habr.com/ru/articles/1002298/>

MIT Лекция 8 Большие языковые модели (LLM) от Liquid AI!
<https://www.youtube.com/watch?v=jU9RGIgJyqo>

<img width="1650" height="2048" alt="image" src="https://github.com/user-attachments/assets/aa06cd15-54f0-432b-82cc-4d8a52b35999" />


The High-Throughput and Memory-Efficient inference and serving engine for LLMs
<https://vllm.ai/>

10 GitHub Repositories you should definitely check as an AI Engineer!
1. Hands on AI Engineering
Curated repository of AI-powered applications and agentic systems showcasing practical use cases of LLMs
👉 Check this out: https://github.com/Sumanth077/Hands-On-AI-Engineering

3. Hands on Large Language Models
This repository contains the complete code examples from the book Hands-On Large Language Models.
It includes notebook examples that cover everything from the introduction to language models to fine-tuning them.
👉 Check this out: https://github.com/HandsOnLLM/Hands-On-Large-Language-Models

5. AI Agents for Begineers
Beginner friendly course on AI Agents
This Free 11-lesson course will teach you everything you need to get started with building AI agents.
👉 Check this out: https://github.com/microsoft/ai-agents-for-beginners

7. GenAI Agents
This repository provides tutorials and implementations for various Generative AI Agent techniques, from basic to advanced.
It serves as a comprehensive guide for building intelligent, interactive AI systems.
👉 Check this out: https://github.com/NirDiamant/GenAI_Agents

9. Made with ML
Learn how to design, develop, deploy and iterate on production-grade ML applications.
Check this out: https://github.com/GokuMohandas/Made-With-ML
10. Learn Harness Engineering
A project-based course on building the environment, state management, verification, and control mechanisms that make AI coding agents work reliably.
👉 Check this out: https://github.com/walkinglabs/learn-harness-engineering

12. AutoResearch by Andrej Karpathy
Learn how to build autonomous ML experiment loops where AI agents modify training code, run experiments, and iterate on their own.
This 630-line Python script shows you how to set up an agentic research workflow that runs ~100 experiments overnight on a single GPU. Practical implementation of autonomous research systems.
👉 Check this out: https://github.com/karpathy/autoresearch

14. Designing Machine Learning Systems
This repo contains the summaries and resources for Designing Machine Learning Systems book
👉 Check this out: https://github.com/chiphuyen/dmls-book

15. Awesome LLM Inference
Curated list of LLM/VLM inference papers with codes covering Flash-Attention, Paged-Attention, WINT8/4, Parallelism, and more.
Comprehensive resource for LLM inference optimization techniques including quantization, KV cache management, attention mechanisms, and deployment strategies.
👉 Check this out: https://github.com/xlite-dev/Awesome-LLM-Inference

16. LLM Course: The best hands-on course to learn Large Language Models with roadmaps and Colab notebooks!
👉 Check this out: https://github.com/mlabonne/llm-course



Filter by level (L1 Screen to L4 Staff) or by role: LLM Product, Agent Systems, Inference, Evaluation, AI Data and more.

📁 Interview Questions
1. Transformers: https://lnkd.in/d8UYS9SB
2. RAG: https://lnkd.in/dsQs23jq
3. Agents: https://lnkd.in/df9VPN5p
4. Inference and Serving: https://lnkd.in/dGfBZ4fF
5. MCP, A2A and Skills: https://lnkd.in/d_jqkjii
And 14 more topics...

 
1. System Design: https://lnkd.in/ddhGCkMN
2. Incidents and Scenarios (read the evidence, find the root cause): https://lnkd.in/d7bKDTHr
3. Coding: https://lnkd.in/dgi4P26w
4. Behavioral: https://lnkd.in/dTEXhvcp

Full bank: https://lnkd.in/dvczgP8g

  GitHub repo 
https://lnkd.in/dNg5VnEF
