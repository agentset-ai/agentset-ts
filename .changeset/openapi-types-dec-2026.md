---
"agentset": minor
---

Update the API types to the current OpenAPI spec:

- `SearchResultSchema.score` is optional, and search results can include `rerankScore`. Code that reads `score` as a number needs a fallback.
- Hosting `systemPrompt` accepts `null` to reset to the default prompt; `llmModel` adds `openai:gpt-5.5`; the default reranker is `cohere:rerank-v4.0-pro`.
- The 4 delete operations are typed as `200` with the deleted resource (the client's `delete()` methods still resolve to `void`).
- Error codes `exceeded_limit` (403) and `invite_pending` (409) and Turbopuffer region `gcp-europe-west1` are added.
