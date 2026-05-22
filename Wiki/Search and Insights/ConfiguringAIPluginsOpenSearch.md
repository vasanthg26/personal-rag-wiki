---
title: Configuring AI Plugins with OpenSearch for PeopleSoft
created: 2026-05-22
updated: 2026-05-22
source: Configuring_AI_Plugins_with_OpenSearch_45.pdf
tags: [search-and-insights, opensearch, ai, semantic-search, peopletools, blueprint4d]
---

# Configuring AI Plugins with OpenSearch for PeopleSoft

## Summary
Presented by Kevin Feeley (UC Berkeley) at Blueprint 4D 2026, this session covers enabling AI-powered search in PeopleSoft using OpenSearch ML plugins. The session covers three search modes (Keyword, Semantic, Conversational), the specific model and APIs required, and the PT_SEARCH application package changes needed to support neural query format.

## Key Points
- PT 8.61: OpenSearch ML plugins are NOT loadable; PT 8.62 is required
- Three search types: Keyword (default), Semantic/Symantec (context/intent aware), Conversational (LLM-synthesized answers)
- Model: `huggingface/sentence-transformers/msmarco-distilbert-base-tas-b` (ONNX format, dimension 768)
- Ingest pipeline uses `text_embedding` processor; search pipeline uses `neural_query_enricher`
- PT_SEARCH application package must be modified to support the neural query format
- Hybrid Search (combining keyword + semantic) does not work — missing `normalization-processor`

## Details
### Search Type Comparison
| Search Type | How It Works | PeopleSoft Use Case |
|-------------|--------------|---------------------|
| Keyword | Exact term matching (default) | Simple field lookups, IDs |
| Semantic | Embedding-based similarity | Natural language HR/Finance queries |
| Conversational | LLM synthesizes answer from results | "Explain this policy" type queries |

### Version Requirements
- **PT 8.61**: ML plugins cannot be loaded into the OpenSearch cluster — semantic and conversational search are unavailable
- **PT 8.62**: ML plugin loading is enabled — all three search types are available
- Customers on 8.61 must upgrade PeopleTools before attempting AI plugin configuration

### Model Configuration
The recommended model for PeopleSoft semantic search:
- **Model**: `huggingface/sentence-transformers/msmarco-distilbert-base-tas-b`
- **Format**: ONNX (required for OpenSearch ML)
- **Dimension**: 768 (must match `knn_vector` field definition in the index)

Key OpenSearch API sequence:
1. `GET _nodes/plugins` — verify ML plugin is loaded
2. `PUT /_cluster/settings` — enable ML node settings
3. `POST model_groups/_register` — create a model group
4. `POST models/_register` — register the ONNX model
5. `POST models/_deploy` — deploy model to the cluster

### Index and Pipeline Setup
**Ingest pipeline**: Add a `text_embedding` processor that calls the deployed model to generate embeddings at index time. Every document ingested gets an embedding stored in the `knn_vector` field.

**Search pipeline**: Add a `neural_query_enricher` processor that automatically enriches incoming queries with neural/embedding-based matching when semantic search is selected.

**Index mapping update**: The target index must include a `knn_vector` field configured with:
- `method: hnsw` (Hierarchical Navigable Small World — approximate nearest neighbor)
- `engine: nmslib`
- `dimension: 768`

### PT_SEARCH Application Package Changes
The `PT_SEARCH` application package handles query formatting for PeopleSoft Search Framework. The package must be modified to:
- Detect when semantic search mode is selected
- Format the query as a neural query (not a standard keyword query)
- Pass the deployed model ID in the query

Without this modification, PeopleSoft sends keyword-format queries even when semantic search is configured in the Search Instance settings.

### Hybrid Search Limitation
Hybrid Search (combining keyword + semantic scoring) requires OpenSearch's `normalization-processor`. This processor is not available in the version bundled with PeopleSoft. Hybrid search cannot be enabled until Oracle ships a compatible OpenSearch version.

## Related Concepts
- [[PeopleToolsRoadmap2026]] — PT 8.62/8.63 requirements and the NL Search Service that builds on OpenSearch
- [[SearchAndInsightsDeploymentTips]] — Deployment prerequisites and troubleshooting for the Search and Insights stack
- [[CustomizationInsights2026]] — Uses OpenSearch for Insights dashboards alongside the search features configured here

## Source Excerpts
> "PT 8.61 plugins are not loadable. You must be on PeopleTools 8.62 before any of this works."

> "The PT_SEARCH package is the bridge between PeopleSoft's search framework and OpenSearch's neural query format. If you skip modifying it, you are sending keyword queries regardless of your configuration."

## Log
- 2026-05-22: Page created from Configuring_AI_Plugins_with_OpenSearch_45.pdf
