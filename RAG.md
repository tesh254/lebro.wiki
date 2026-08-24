# RAG

Lebro composes chunkers, embedders, vector stores, indexers, retrievers, rerankers, and retrieval tools to ground agents in documents.

Keep metadata filters, `TopK`, and `MaxTopK` configuration-owned so a model cannot broaden its corpus. Make empty retrieval results produce an honest refusal rather than a guess.

```go
retriever, err := lebro.NewVectorRetriever(lebro.VectorRetrieverConfig{
	Embeddings: embeddings, Store: vectorStore, Index: "handbook", TopK: 2, CandidateTopK: 4,
	Filter: lebro.VectorMetadataFilter{Match: publicOnly},
})
```

Run [rag-chunkers](https://github.com/tesh254/lebro/tree/main/examples/rag-chunkers), [rag-retrieval](https://github.com/tesh254/lebro/tree/main/examples/rag-retrieval), [rag-tools](https://github.com/tesh254/lebro/tree/main/examples/rag-tools), or external-service [vector-qdrant](https://github.com/tesh254/lebro/tree/main/examples/vector-qdrant).
