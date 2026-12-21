# Retrieval-Augmented Generation

Retrieval-augmented generation (RAG) gives a language model documents fetched at question time instead of relying only on what it learned during training. A retriever looks up relevant passages in an index, the passages are inserted into the prompt, and the model answers using that context, usually with citations. It is the usual way to make an assistant answer questions about private or recent documents.

## Pipeline

1. **Load and parse** the source documents: PDF, HTML, Markdown, office files, database rows.
2. **Split into chunks** small enough to embed and to fit in the prompt, often following document structure (headings, sections) and with some overlap.
3. **Embed** each chunk with an embedding model.
4. **Index** the vectors in a vector database, or a library such as FAISS, together with metadata for filtering.
5. **Retrieve** the chunks closest to the question, optionally combining dense vectors with keyword search (hybrid search) and re-ranking the candidates with a cross-encoder.
6. **Generate** an answer from the retrieved context, instructing the model to quote or cite its sources.
7. **Evaluate** both halves: retrieval (context precision and recall) and the generated answer (faithfulness, answer relevance).

## A small example

```python
import faiss
import numpy as np
from sentence_transformers import SentenceTransformer

chunks = [
    "FastAPI is built on Starlette and Pydantic.",
    "Uvicorn is an ASGI server for Python.",
    "Retrieval-augmented generation adds retrieved documents to the prompt.",
]

model = SentenceTransformer("all-MiniLM-L6-v2")
index = faiss.IndexFlatL2(model.get_sentence_embedding_dimension())
index.add(np.asarray(model.encode(chunks), dtype="float32"))

question = "Which library does FastAPI build on?"
_, ids = index.search(np.asarray(model.encode([question]), dtype="float32"), 2)
print([chunks[i] for i in ids[0]])
```

This is the retrieval half only. The retrieved chunks are then placed in the prompt of a chat model; see [LargeLanguageModels](LargeLanguageModels).

## Libraries

| Area | Libraries |
| --- | --- |
| Document parsing | [Unstructured](https://github.com/Unstructured-IO/unstructured), [Docling](https://github.com/docling-project/docling) |
| Embeddings | [sentence-transformers](https://www.sbert.net/), [fastembed](https://github.com/qdrant/fastembed), [transformers](https://github.com/huggingface/transformers), [text-embeddings-inference](https://github.com/huggingface/text-embeddings-inference) |
| Vector stores | [FAISS](https://github.com/facebookresearch/faiss), [Chroma](https://github.com/chroma-core/chroma), [Qdrant](https://github.com/qdrant/qdrant), [Weaviate](https://github.com/weaviate/weaviate), [Milvus](https://github.com/milvus-io/milvus), [pgvector](https://github.com/pgvector/pgvector), [LanceDB](https://github.com/lancedb/lancedb), [sqlite-vec](https://github.com/asg017/sqlite-vec) |
| Frameworks | [LlamaIndex](https://github.com/run-llama/llama_index), [LangChain](https://github.com/langchain-ai/langchain), [Haystack](https://github.com/deepset-ai/haystack) |
| Re-ranking | [sentence-transformers](https://www.sbert.net/) cross-encoders, [FlashRank](https://github.com/PrithivirajDamodaran/FlashRank) |
| Evaluation | [Ragas](https://github.com/vibrantlabsai/ragas), [TruLens](https://github.com/truera/trulens) |

The frameworks above bundle parsing, splitting, embedding and retrieval into one pipeline and add higher-level features such as query rewriting, hybrid retrieval and evaluation helpers.

## See also

- [AIAgents](AIAgents) -- when retrieval is one tool among several
- [LargeLanguageModels](LargeLanguageModels) -- model clients and inference
- [PythonForArtificialIntelligence](PythonForArtificialIntelligence) -- earlier AI and machine learning libraries
