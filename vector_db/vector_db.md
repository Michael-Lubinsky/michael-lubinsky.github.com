## Embedding and vector databases

<https://vickiboykis.com/what_are_embeddings/>

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/bf95e9be-4515-445b-a8f0-457060acbd48" />


<img width="1080" height="1350" alt="image" src="https://github.com/user-attachments/assets/377ffd63-81fa-4d26-8c9f-b2f8162f0f25" />

 <https://medium.com/data-and-beyond/your-vector-database-is-losing-to-an-algorithm-from-1994-e8fe79868c45>
 
<https://habr.com/ru/companies/selectel/articles/1081146/>

<https://machinelearningmastery.com/build-and-understand-a-vector-database-from-scratch-in-10-easy-steps/>

<https://habr.com/ru/companies/bothub/articles/1048210/>

<https://habr.com/ru/companies/selectel/articles/1044854/>

<https://habr.com/ru/articles/1046654/> Алгоритмы векторного поиска: IVF и HNSW

<https://habr.com/ru/articles/1057136/>

<https://habr.com/ru/companies/garage8/articles/1057100/>

<https://habr.com/ru/companies/cloud_ru/articles/1086530/> pgvector, Qdrant или Milvus: как выбрать базу для RAG

<https://www.youtube.com/watch?v=jxbr6GV9h4o> Word embedding ru

<https://www.youtube.com/watch?v=-KZ3vWy1g2s> Лекция №8. Курс: Методы машинного обучения. Лектор: Воронцов К.В. ВМК МГУ, 3 курс, 6 семестр.

<https://sgnt.ai/p/embeddings-explainer/>

<https://www.youtube.com/watch?v=Q6TBHDgWCDQ> Embedding

<https://www.youtube.com/watch?v=lR931Iz8Z6U> Vector Databases

<https://www.youtube.com/watch?v=EOgwODW67PE&list=PL0Ks75aof3ThuLLtLIVl_KPUDDQlTDyJI>

<https://habr.com/ru/companies/beeline_cloud/articles/1040100/>

<https://machinelearningmastery.com/vector-databases-explained-in-3-levels-of-difficulty/>

<https://habr.com/ru/companies/wunderfund/articles/1022820/>

## word2vec and others
<https://habr.com/ru/articles/778048/>

https://habr.com/ru/companies/ruvds/articles/920174/ поисковик основывается на векторных представлениях (эмбеддингах) слов: word2vec

<https://habr.com/ru/companies/wunderfund/articles/1031042/> Word2Vec

<https://huggingface.co/spaces/hesamation/primer-llm-embedding>


## Cosine Similarity: 
```
similarity = (a*b) / (|a| * |b|)

similarity =
        0 if vectors are perpendicular 
        1 if vectors are aligned
        -1 if vectors are in opposite direction
```
<https://p.migdal.pl/blog/2025/01/dont-use-cosine-similarity/>

### Problems with cosine similarity as a measure of similarity
```
Using cosine similarity as a training objective for machine learning models is perfectly valid and mathematically sound.
It’s a combination of two fundamental operations in deep learning: dot product and normalization.
 The trouble begins when we venture beyond its comfort zone, specifically when:

- The cost function used in model training isn’t cosine similarity (usually it is the case!).
- The training objective differs from what we actually care about.
```



<https://habr.com/ru/companies/beeline_cloud/articles/1033544/>

<https://habr.com/ru/companies/ruvds/articles/983958/> Embedding

<https://habr.com/ru/articles/992928/>

<https://habr.com/ru/articles/947216/>

<https://habr.com/ru/companies/tensor/articles/970480/>

https://machinelearningmastery.com/top-5-vector-databases-for-high-performance-llm-applications/

https://github.com/vectordbz/vectordbz


https://habr.com/ru/companies/tensor/articles/970480/ Векторный поиск: как выбрать систему и не пожалеть

https://www.vorillaz.com/netflix-but-better

https://habr.com/ru/articles/961088/ 

https://habr.com/ru/articles/947216/

https://news.ycombinator.com/item?id=45169624/ Will Amazon S3 Vectors kill vector databases or save them? (zilliz.com)

https://blog.det.life/vector-databases-2025-everything-you-really-need-to-know-9c2a68b367ec

https://arxiv.org/pdf/2401.09350.pdf

https://habr.com/ru/companies/ruvds/articles/863704/ О векторных базах данных простым языком

https://habr.com/ru/companies/amvera/articles/925206/ Всё про Qdrant. Обзор векторной базы данных

https://getdeploying.com/guides/vector-databases

https://blog.shalvah.me/posts/an-exploration-of-vector-search

https://www.marqo.ai/courses/fine-tuning-embedding-models

https://twitter.com/daansan_ml/status/178053816461833458 

https://habr.com/ru/companies/beeline_cloud/articles/804105/

https://habr.com/ru/companies/beeline_cloud/articles/806815/

https://blog.meilisearch.com/what-are-vector-embeddings/

https://habr.com/ru/companies/beeline_cloud/articles/806815/

https://habr.com/ru/companies/mws/articles/826642/

What is a 𝗩𝗲𝗰𝘁𝗼𝗿 𝗗𝗮𝘁𝗮𝗯𝗮𝘀𝗲?

With the rise of Foundational Models, Vector Databases skyrocketed in popularity. The truth is that a Vector Database is also useful outside of a Large Language Model context.
When it comes to Machine Learning, we often deal with Vector Embeddings. Vector Databases were created to perform specifically well when working with them:
➡️ Storing.
➡️ Updating.
➡️ Retrieving.
When we talk about retrieval, we refer to retrieving set of vectors that are most similar to a query in a form of a vector that is embedded in the same Latent space. This retrieval procedure is called Approximate Nearest Neighbour (ANN) search.
A query here could be in a form of an object like an image for which we would like to find similar images. Or it could be a question for which we want to retrieve relevant context that could later be transformed into an answer via a LLM.
Let’s look into how one would interact with a Vector Database:
𝗪𝗿𝗶𝘁𝗶𝗻𝗴/𝗨𝗽𝗱𝗮𝘁𝗶𝗻𝗴 𝗗𝗮𝘁𝗮.
1. Choose a ML model to be used to generate Vector Embeddings.
2. Embed any type of information: text, images, audio, tabular. Choice of ML model used for embedding will depend on the type of data.
3. Get a Vector representation of your data by running it through the Embedding Model.
4. Store additional metadata together with the Vector Embedding. This data would later be used to pre-filter or post-filter ANN search results.
5. Vector DB indexes Vector Embedding and metadata separately. There are multiple methods that can be used for creating vector indexes, some of them: Random Projection, Product Quantization, Locality-sensitive Hashing.
6. Vector data is stored together with indexes for Vector Embeddings and metadata connected to the Embedded objects.
𝗥𝗲𝗮𝗱𝗶𝗻𝗴 𝗗𝗮𝘁𝗮.
7. A query to be executed against a Vector Database will usually consist of two parts:
➡️ Data that will be used for ANN search. e.g. an image for which you want to find similar ones.
➡️ Metadata query to exclude Vectors that hold specific qualities known beforehand. E.g. given that you are looking for similar images of apartments - exclude apartments in a specific location.
8. You execute Metadata Query against the metadata index. It could be done before or after the ANN search procedure.
9. You embed the data into the Latent space with the same model that was used for writing the data to the Vector DB.
10. ANN search procedure is applied and a set of Vector embeddings are retrieved. Popular similarity measures for ANN search include: Cosine Similarity, Euclidean Distance, Dot Product.
Some popular Vector Databases: Qdrant, Pinecone, Weviate, Milvus, Faiss, Vespa.

### Vector embedding and databases
Hierarchical Navigable Small World - HNSW

 <https://arxiv.org/abs/2401.09350> Foundations of Vector Retrieval

<https://arxiv.org/abs/1603.09320> Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs

https://news.ycombinator.com/item?id=47000535 

https://github.com/abdimoallim/vdb

https://www.forbes.com/sites/adrianbridgwater/2023/05/19/the-rise-of-vector-databases

https://thenewstack.io/how-nvidia-gpu-acceleration-supercharged-milvus-vector-database/

https://ig.ft.com/generative-ai/

https://www.facebook.com/groups/197964893963666/permalink/1793728821053924/?mibextid=uJjRxr

### PG_vector

<https://www.youtube.com/watch?v=cDawEAaAmew> PostgreSQL как векторная база данных:

<https://habr.com/ru/articles/1006364/>

<https://habr.com/ru/companies/selectel/articles/920824/>

<https://habr.com/ru/articles/1014516/>

<https://tembo.io/blog/pgvector-and-embedding-solutions-with-postgres>

https://news.ycombinator.com/item?id=38971221

https://habr.com/ru/companies/beeline_cloud/articles/804105/

https://vickiboykis.com/what_are_embeddings/

<https://arxiv.org/abs/2401.09350> Foundations of Vector Retrieval

Introduction to graph theory
https://arxiv.org/abs/2308.04512


https://www.facebook.com/groups/1608817366018582
