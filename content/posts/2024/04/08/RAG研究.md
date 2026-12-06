---
title: RAG研究
date: 2024-04-08T10:54:44+08:00
draft: true
---


```
wget https://raw.githubusercontent.com/milvus-io/milvus/master/scripts/standalone_embed.sh

bash standalone_embed.sh start
```


```
pymilvus==2.3.4
```

``` python
vector_db = Milvus.from_documents( docs, embeddings, connection_args={"host": "127.0.0.1", "port": "19530"},)
```



And here is how you retrieve that stored collection

```python
vector_db = Milvus(    embeddings,    connection_args={"host": "127.0.0.1", "port": "19530"},    collection_name="collection_1",)
```

### Per-User Retrieval[​](https://python.langchain.com/docs/integrations/vectorstores/milvus/#per-user-retrieval "Direct link to Per-User Retrieval")

When building a retrieval app, you often have to build it with multiple users in mind. This means that you may be storing data not just for one user, but for many different users, and they should not be able to see each other’s data.

Milvus recommends using [partition_key](https://milvus.io/docs/multi_tenancy.md#Partition-key-based-multi-tenancy) to implement multi-tenancy, here is an example.
Milvus推荐使用 [partition_key](https://milvus.io/docs/multi_tenancy.md#Partition-key-based-multi-tenancy) 来实现多租，根据[官方文档](https://milvus.io/docs/multi_tenancy.md#Partition-key-based-multi-tenancy)最多支持1千万租户。

```python
from langchain_core.documents import Documentdocs = [    Document(page_content="i worked at kensho", metadata={"namespace": "harrison"}),    Document(page_content="i worked at facebook", metadata={"namespace": "ankush"}),]vectorstore = Milvus.from_documents(    docs,    embeddings,    connection_args={"host": "127.0.0.1", "port": "19530"},    drop_old=True,    partition_key_field="namespace",  # Use the "namespace" field as the partition key)
```


```python
# This will only get documents for Ankush  
vectorstore.as_retriever(  
search_kwargs={"expr": 'namespace == "ankush"'}  
).get_relevant_documents("where did i work?")
```





## BCEmbedding

这里介绍了如何与LangChain整合。
https://github.com/netease-youdao/BCEmbedding?tab=readme-ov-file#1-used-in-langchain

报错了：
```
Make sure to have access to it at [https://huggingface.co/maidalun1020/bce-embedding-base_v1](https://huggingface.co/maidalun1020/bce-embedding-base_v1). 

401 Client Error. (Request ID: Root=1-6613e658-1f5ff4560d4de88518f5af38;4354a158-999d-4a04-bd8c-e75cd0fa3092)
```



```python
from langchain.embeddings import HuggingFaceHubEmbeddings
embeddings = HuggingFaceHubEmbeddings(repo_id='path/to/repo', 
                           huggingfacehub_api_token='API_TOKEN'
```


```
pip install --upgrade huggingface_hub
# 在安装完huggingface_hub后就有了huggingface-cli命令。
huggingface-cli login
```



TypeError: sentence_transformers.SentenceTransformer.SentenceTransformer.encode() got multiple values for keyword argument 'show_progress_bar'


```
# embedding_encode_kwargs = {'batch_size': 32, 'normalize_embeddings': True, 'show_progress_bar': False}

embedding_encode_kwargs = {'batch_size': 32, 'normalize_embeddings': True}
```



Token indices sequence length is longer than the specified maximum sequence length for this model (985 > 512). Running this sequence through the model will result in indexing errors
You're using a XLMRobertaTokenizerFast tokenizer. Please note that with a fast tokenizer, using the `__call__` method is faster than using a method to encode the text followed by a call to the `pad` method to get a padded encoding




# Nextjs Notes

- `"use client"` - This is a Client Component, which means you can use event listeners and hooks.

Next 的客户端路由缓存，把路由段保存在用户的浏览器里。配合prefetching技术，可以实现客户端的快速导航，可以减少发起服务器请求的次数。
Next.js has a [Client-side Router Cache](https://nextjs.org/docs/app/building-your-application/caching#router-cache) that stores the route segments in the user's browser for a time. Along with [prefetching](https://nextjs.org/docs/app/building-your-application/routing/linking-and-navigating#1-prefetching), this cache ensures that users can quickly navigate between routes while reducing the number of requests made to the server.

在某些情况下，需要清除某个路径的缓存，以便从服务端刷新最新的数据，可以调用 [`revalidatePath`](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)  来实现。
Since you're updating the data displayed in the invoices route, you want to clear this cache and trigger a new request to the server. You can do this with the [`revalidatePath`](https://nextjs.org/docs/app/api-reference/functions/revalidatePath) function from Next.js:

Promise也可以组合起来用，结果也可以按顺序收集到变量里
```typescript
const [invoice, customers] = await Promise.all([ fetchInvoiceById(id), fetchCustomers(), ]);
```


|command|npm|yarn|yarn (berry)|pnpm|bun|
|---|---|---|---|---|---|
|run package|{% raw %}`npx <package>`|`yarn dlx <package>`|`yarn dlx <package>`|`pnpm dlx <package>`|`bunx <package>`|
