# Selection Matrix

Pick embedding model and vector DB based on corpus characteristics and scale.

## Embedding model

| Need | Pick | Notes |
|---|---|---|
| General English, cost-sensitive | OpenAI `text-embedding-3-small` | 1536 dims, cheap, strong baseline |
| General English, max quality | OpenAI `text-embedding-3-large` or Voyage `voyage-3-large` | Higher cost, higher recall |
| Multilingual | `intfloat/multilingual-e5-large` | Open weights; 100+ languages |
| Domain-specific (legal/biomed/code) | Domain-tuned model (e.g. `BAAI/bge-*`, `nomic-embed-text-v1.5`) or fine-tune | General embedders fail on heavy jargon |
| Self-hosted, low ops | `BAAI/bge-small-en-v1.5` | Tiny, fast, surprisingly strong |

## Vector database

| DB | Scale | Hosted? | Hybrid search | Metadata filtering |
|---|---|---|---|---|
| FAISS | Up to ~10M (single node) | No (library) | No (manual) | No (in app code) |
| Chroma | Up to ~10M | Self / hosted | Limited | Yes |
| pgvector | Up to ~50M | Self (Postgres) | Yes (with extensions) | Excellent (SQL) |
| Pinecone | 100M+ | Hosted only | Yes (sparse-dense) | Yes |
| Milvus / Zilliz | 100M+ | Self / hosted | Yes | Yes |
| Weaviate | 10M-100M | Self / hosted | Yes | Yes |

**Default path:** prototype on FAISS or Chroma. Move to pgvector if you already run Postgres. Move to Pinecone/Milvus when you cross ~10M chunks or need multi-region.
