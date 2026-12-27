# Awesome Embedding Infrastructure

A curated list of open source tools for producing, serving, caching, chunking, storing and evaluating text embeddings, the vectors behind semantic search and retrieval-augmented generation (RAG).

An embedding model turns a piece of text into a list of numbers (a vector) so that texts with similar meanings end up close together. Search engines, RAG pipelines, recommendation systems and agent memory all depend on this, and the work around the model is often harder than choosing the model itself: long documents have to be split into chunks, the chunks have to be embedded quickly and cheaply, the same text should not be embedded twice, and the resulting vectors have to be stored and searched. This list collects the open projects for each of those jobs, from inference servers and local embedding libraries to caches, chunkers, vector indexes and benchmarks. It covers the pipeline around the vectors; for vector databases in depth and for embedding models themselves, see the [related lists](#related-lists).

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are related to the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Inference servers](#inference-servers)
- [Embedding libraries and runtimes](#embedding-libraries-and-runtimes)
- [Embedding and semantic caches](#embedding-and-semantic-caches)
- [Chunking](#chunking)
- [Embedded vector indexes](#embedded-vector-indexes)
- [Vector databases](#vector-databases)
- [Evaluation](#evaluation)
- [Research](#research)
- [Related lists](#related-lists)

## Inference servers

- [Infinity](https://github.com/michaelfeil/infinity) - Serving engine for text embedding, reranking and CLIP models with an OpenAI-compatible API.
- [llama.cpp server](https://github.com/ggml-org/llama.cpp/tree/master/tools/server) - HTTP server in llama.cpp that can serve GGUF embedding models through an OpenAI-compatible embeddings endpoint.
- [Ollama embeddings](https://docs.ollama.com/capabilities/embeddings) - Ollama's documentation for running embedding models locally and calling its embeddings API.
- [Text Embeddings Inference](https://github.com/huggingface/text-embeddings-inference) - Hugging Face server for text embedding, reranking and sequence classification models.
- [vLLM pooling models](https://docs.vllm.ai/en/latest/models/pooling_models/) - vLLM's documentation for serving embedding and other pooling models through its OpenAI-compatible server.

## Embedding libraries and runtimes

- [FastEmbed](https://github.com/qdrant/fastembed) - Python library from Qdrant that runs embedding models on ONNX Runtime without PyTorch.
- [fastembed-rs](https://github.com/Anush008/fastembed-rs) - Rust library for generating embeddings and reranking locally with ONNX models.
- [Optimum](https://github.com/huggingface/optimum) - Python library from Hugging Face that exports and optimizes Transformers and Sentence Transformers models for faster inference.
- [Sentence Transformers](https://github.com/huggingface/sentence-transformers) - Python library for computing, training and fine-tuning embedding and reranker models.
- [Transformers.js](https://github.com/huggingface/transformers.js) - JavaScript library from Hugging Face that runs embedding and other Transformer models in the browser.

## Embedding and semantic caches

- [EmbedCache](https://github.com/Skelf-Research/embedcache) - Rust library and REST API that generates embeddings locally with FastEmbed and caches them in SQLite (maintained by the list authors).
- [GPTCache](https://github.com/zilliztech/GPTCache) - Semantic cache for language model responses that looks up similar earlier queries by embedding.
- [LangChain CacheBackedEmbeddings](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/embeddings/cache.py) - LangChain wrapper that stores computed embeddings in a key-value store so that repeated texts are not embedded again.
- [LiteLLM caching](https://docs.litellm.ai/docs/proxy/caching) - Documentation for the LiteLLM proxy's response and embedding caches, including semantic caching with Redis or Qdrant.
- [LlamaIndex ingestion cache](https://github.com/run-llama/llama_index/blob/main/llama-index-core/llama_index/core/ingestion/cache.py) - Cache used by LlamaIndex ingestion pipelines to skip re-running transformations, including embedding, on unchanged nodes.
- [RedisVL](https://github.com/redis/redis-vl-python) - Python library for Redis vector search that includes a semantic cache and an embeddings cache.

## Chunking

- [Chonkie](https://github.com/feyninc/chonkie) - Python library with several chunking strategies (token, sentence, recursive, semantic) for RAG ingestion.
- [text-splitter](https://github.com/benbrandt/text-splitter) - Rust library, with Python bindings, that splits text into semantic chunks up to a given size in characters or tokens.
- [Unstructured](https://github.com/Unstructured-IO/unstructured) - Python library that partitions documents into elements and chunks them for embedding.

## Embedded vector indexes

- [Faiss](https://github.com/facebookresearch/faiss) - Library from Meta for efficient similarity search and clustering of dense vectors, on CPU and GPU.
- [hnswlib](https://github.com/nmslib/hnswlib) - Header-only C++ library with Python bindings for approximate nearest neighbour search with HNSW graphs.
- [LanceDB](https://github.com/lancedb/lancedb) - Embedded retrieval library built on the Lance columnar format, with vector and full-text search.
- [Memista](https://github.com/Skelf-Research/memista) - Experimental Rust vector search library and REST service that stores metadata in SQLite and vectors in USearch; index dimensions are not yet configurable (maintained by the list authors).
- [sqlite-vec](https://github.com/asg017/sqlite-vec) - SQLite extension for storing and searching vectors.
- [USearch](https://github.com/unum-cloud/usearch) - Single-file vector search engine library with bindings for many languages.
- [Voyager](https://github.com/spotify/voyager) - Spotify's approximate nearest neighbour search library for Python and Java.

## Vector databases

- [Chroma](https://github.com/chroma-core/chroma) - Open source search database for AI applications that stores embeddings with documents and metadata.
- [Milvus](https://github.com/milvus-io/milvus) - Distributed vector database for approximate nearest neighbour search at large scale.
- [pgvector](https://github.com/pgvector/pgvector) - PostgreSQL extension for storing vectors and running exact and approximate nearest neighbour search (PostgreSQL License).
- [Qdrant](https://github.com/qdrant/qdrant) - Vector database and search engine written in Rust, with filtering and a REST and gRPC API.
- [Weaviate](https://github.com/weaviate/weaviate) - Vector database that stores objects together with their vectors and supports hybrid search (BSD-3-Clause).

## Evaluation

- [MTEB](https://github.com/embeddings-benchmark/mteb) - Massive Text Embedding Benchmark: evaluation code for embedding models across many tasks and languages.
- [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - Hugging Face Space that ranks embedding models by MTEB results.

## Research

- [Billion-scale similarity search with GPUs](https://arxiv.org/abs/1702.08734) - Paper describing the GPU algorithms behind Faiss.
- [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320) - Paper introducing HNSW, the index used by many vector search libraries.
- [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147) - Paper on training embeddings that can be truncated to smaller sizes with little loss, which reduces storage and search cost.
- [MTEB: Massive Text Embedding Benchmark](https://arxiv.org/abs/2210.07316) - Paper introducing the MTEB benchmark.
- [Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks](https://arxiv.org/abs/1908.10084) - Paper behind the Sentence Transformers library.

## Related lists

- [awesome-sentence-embedding](https://github.com/Separius/awesome-sentence-embedding) - Pretrained sentence and word embedding models (no longer updated).
- [awesome-vector-database](https://github.com/dangkhoasdc/awesome-vector-database) - Vector search and vector database works and resources.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf-Research, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
