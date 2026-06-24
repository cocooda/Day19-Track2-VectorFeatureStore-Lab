# Reflection

**Which search mode wins on which query type:**
- **Exact queries**: Keyword search (BM25) wins because it relies on exact term overlap, accurately matching specific technical terms.
- **Paraphrase queries**: Semantic search (Vector) wins since it captures the underlying intent and meaning even when verbatim words are absent.
- **Mixed queries**: Hybrid search wins by blending exact keyword hits with broader semantic matches, handling both term specificity and conceptual relevance.

**Why hybrid is useful:**
Hybrid search is useful because real-world queries are unpredictable—users mix exact terminology with descriptive paraphrasing. By leveraging Reciprocal Rank Fusion (RRF), hybrid search balances the strengths of both sparse (BM25) and dense (Vector) retrievers, consistently delivering high precision across diverse query patterns.

**When not to use hybrid:**
You might avoid hybrid search when strict latency or resource constraints apply, as it requires running two separate retrieval pipelines and merging the results. Additionally, if the domain heavily relies solely on exact IDs, part numbers, or exact keyword matches (e.g., structured log searching), the overhead of semantic search adds little value and BM25 alone is sufficient.
