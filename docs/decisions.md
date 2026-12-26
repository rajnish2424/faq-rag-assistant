## ADR-001: Embedding model and dimensions
- Decision: gemini-embedding-001, 768 dims, RETRIEVAL_DOCUMENT / RETRIEVAL_QUERY
- Alternatives considered: 3072 dims; gemini-embedding-2
- Evidence: 768d | RETRIEVAL_QUERY     | top-1: [2 1 5 7 6] | top score per query: [0.704 0.682 0.752 0.696 0.576]
 768d | SEMANTIC_SIMILARITY | top-1: [2 1 5 7 6] | top score per query: [0.811 0.782 0.876 0.802 0.689]
3072d | RETRIEVAL_QUERY     | top-1: [2 1 5 7 6] | top score per query: [0.718 0.697 0.764 0.712 0.593]
3072d | SEMANTIC_SIMILARITY | top-1: [2 1 5 7 6] | top score per query: [0.82  0.793 0.882 0.815 0.709]
- Trade-off accepted: Won't handle multilingual queries
- Revisit when: multilingual queries appear
