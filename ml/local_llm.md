## Local LLMs

<https://news.ycombinator.com/item?id=50806994>

<https://habr.com/ru/companies/speshu_ai/articles/1116074/>

<https://habr.com/ru/articles/1119360/>

<https://habr.com/ru/articles/1126924/>

https://habr.com/ru/articles/1122968/ Video Cards comparison

<https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth>

<https://news.ycombinator.com/item?id=50603845>

<https://youtu.be/GKSQYbELDzw>

<https://habr.com/ru/articles/1114918/>

<https://anubhavgoyal10.substack.com/p/what-is-the-best-local-llm-for-mac>

<https://anubhavgoyal10.substack.com/p/10-silent-defaults-that-make-your>

<https://tinycoder.dev/>

### GGUF 
GGUF is the modern, self-contained file format standard for running quantized large language models, directly replacing its predecessor, GGML

GGUF (GPT-Generated Unified Format) — это формат файла, в котором лежат квантованные веса модели плюс метаданные: конфигурация, словарь токенизатора и всё остальное, что нужно для запуска.  
Раньше веса хранили в pytorch_model.bin или safetensors, но для локального инференса на CPU или слабой видеокарте нужен был формат, который умеет быстро читать сжатые тензоры.  
GGUF — это «single-file format», один файл, внутри которого и архитектура, и веса, и настройки. Его понимают llama.cpp, Ollama, LM Studio и ещё десяток обёрток.



<https://huggingface.co/docs/transformers/main/en/quantization/gguf>


<https://habr.com/ru/articles/1102764/>

<https://habr.com/ru/companies/bothub/articles/1101764/>

<https://www.manning.com/books/build-applications-with-local-ai-models-on-a-mac>

<https://habr.com/ru/articles/1100900/>
 
<https://www.youtube.com/watch?v=qJTVfcGEsW0>

<https://habr.com/ru/articles/1099472/>

<https://www.kdnuggets.com/which-local-lms-are-best-for-which-tasks>

<https://github.com/magnitudedev/magnitude> Open source inference engine for agents that optimizes itself for your exact hardware. Compiles and tunes its kernels on your device, so open models run up to 2x faster than llama.cpp. Works on Apple Silicon, NVIDIA, AMD, or just a CPU.

<https://lmstudio.ai/docs/bionic> Bionic is the AI agent for getting real work done with open models, including coding, research, and complex work with documents and files. You can use local models or switch to open-source models in the cloud for heavier tasks, all while staying in control of your privacy and AI spend

<https://artificialanalysis.ai/>

<https://bestmodelforyourbudget.terrydjony.com/>

<https://www.nobodywho.ai/#docs>

<https://github.com/lyogavin/airllm>

<https://news.ycombinator.com/item?id=49830866> Локальный агент для кода на Mac: MTPLX + pi + Qwen3.8–27B.

<https://habr.com/ru/articles/1099826/>

<https://habr.com/ru/articles/1093074/>

<https://www.llmfit.org/>

<https://medium.com/data-science-collective/your-mac-is-running-local-llms-on-the-wrong-engine-443b2539247a>

<https://www.youtube.com/watch?v=edIHPoWgIKU>

https://habr.com/ru/companies/selectel/articles/1005504/  Собственная облачная LLM на 16 ГБ VRAM — часть 1: базовая сборка, tools и MCP

<https://habr.com/ru/articles/1085928/>

<https://habr.com/ru/articles/1100230/>

<https://habr.com/ru/companies/bothub/news/1066710/> Liquid AI представила LFM2.5–2.6B 

### llama.cpp

<https://habr.com/ru/articles/1057528/>  llama.cpp

https://habr.com/ru/articles/1114766/

<https://habr.com/ru/articles/1119386/>

<https://habr.com/ru/companies/otus/articles/1108090/>

<https://habr.com/ru/articles/1108044/>

<https://habr.com/ru/articles/1094534/>

<https://www.opennet.ru/tips/3291_llama_build_ai.shtml>

<https://habr.com/ru/companies/selectel/articles/1088372/> llama vs Ollama

<https://habr.com/ru/articles/1081324/> развернуть LLM локально

<https://habr.com/ru/articles/1085032/> what to use instead of Ollama




<https://habr.com/ru/articles/1005054/> LM Studio


<https://habr.com/ru/articles/1024880/>   LLM on MacBook Pro 16" M2 Max, 64GB

<https://habr.com/ru/articles/945086/> Прагматичное руководство по запуску LLM на своем железе

<https://habr.com/ru/articles/1087416/> Ollama + Deepseek

### Small Language Models - SLM
<https://habr.com/ru/companies/vtb/articles/1086030/>

<https://github.com/incoai/splash> A local inference engine for Apple silicon, Apple M3 or newer

