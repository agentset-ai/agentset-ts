# agentset

## 1.10.0

### Minor Changes

- a10ab56: Update the API types to the current OpenAPI spec:

  - `SearchResultSchema.score` is optional, and search results can include `rerankScore`. Code that reads `score` as a number needs a fallback.
  - Hosting `systemPrompt` accepts `null` to reset to the default prompt; `llmModel` adds `openai:gpt-5.5`; the default reranker is `cohere:rerank-v4.0-pro`.
  - The 4 delete operations are typed as `200` with the deleted resource (the client's `delete()` methods still resolve to `void`).
  - Error codes `exceeded_limit` (403) and `invite_pending` (409) and Turbopuffer region `gcp-europe-west1` are added.

## 1.9.1

### Patch Changes

- af8e369: Update OpenAPI types & add getChunksDownloadUrl and getFileDownloadUrl

## 1.9.0

### Minor Changes

- 89b4a95: Sync openapi types

## 1.8.1

### Patch Changes

- 19380f4: Sync openapi types

## 1.8.0

### Minor Changes

- 2a1a884: Sync openapi types

## 1.7.0

### Minor Changes

- 88f5147: Sync openapi types & add hosting resource

## 1.6.0

### Minor Changes

- 8e95a68: Update API types

## 1.5.0

### Minor Changes

- 9b46fbf: Add uploads & re-ingest endpoints

## 1.4.0

### Minor Changes

- d622d48: Sync types with api & fix status filters

## 1.3.0

### Minor Changes

- 04d2bcb: - Add `baseUrl` option to Agentset constructor
  - Sync openapi types with latest API changes

## 1.2.1

### Patch Changes

- d5ea0bf: Update github repo url

## 1.2.0

### Minor Changes

- ec60bbc: Remove chat method & update openapi types

## 1.1.2

### Patch Changes

- b9b9491: Update chat method definition & add `temprature` param

## 1.1.1

### Patch Changes

- c9606b2: Fix release workflow

## 1.1.0

### Minor Changes

- 98f634f: Fix build step

## 1.0.0

### Major Changes

- e135c49: Initial Agentset SDK :tada:
