# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: RAG Pipeline Builder · Created: 2026-05-25

## Philosophy

This model collapses the 17-table normalized schema into 7 core tables by embedding related data as JSONB documents within their parent entities. Organisations embed their user roster, API keys, and embedding model registry. Pipelines embed their complete graph (nodes, edges, canvas layout) and deployment configuration. Collections embed document metadata and chunking configuration. Evaluation runs embed the complete query-by-query trace with RAGAS metrics and retrieval hits. The principle: loading a pipeline or an evaluation run should return everything needed to render, debug, or replay it in one query.

The relational anchors — `collections`, `pipelines`, and `eval_runs` — remain as standalone tables because they have independent lifecycles: collections grow with ingested documents, pipelines are versioned and deployed independently, and evaluation runs are the primary unit of quality comparison. Cost records remain relational for billing aggregation.

**Best for:** Early-stage RAG platforms prioritising development speed, rapid iteration on pipeline node types, and single-query debugging of evaluation traces. Ideal for single-org or small-team deployments where the pipeline graph and evaluation results are the primary access patterns.

**Trade-offs:**
- (+) 7 tables — minimal migration surface as pipeline node types evolve
- (+) Single-row fetch loads a complete pipeline with all nodes, edges, and canvas layout
- (+) Evaluation traces embedded in eval_runs enable single-query debugging
- (+) JSONB flexibility accommodates new node types without schema migration
- (+) Document metadata evolves freely per source type (PDF pages, Notion blocks, API responses)
- (-) Cross-pipeline analytics (which embedding model performs best) require JSONB extraction
- (-) No foreign-key enforcement between embedded document references and collections
- (-) Chunk-level provenance queries require JSONB path expressions
- (-) GDPR erasure requires scanning JSONB arrays rather than CASCADE delete

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OpenAPI 3.1 | Pipeline API spec embedded in `pipelines.deployment_json.api_spec` |
| JSON Schema 2020-12 | Node config schemas in `pipelines.graph_json.nodes[].config_schema` |
| MCP | MCP server export in `pipelines.deployment_json.mcp` |
| RAGAS | Metrics embedded in `eval_runs.queries_json[].metrics` (faithfulness, relevancy, precision, recall) |
| MTEB / BEIR | Model scores in `organisations.embedding_models_json[].mteb_retrieval_score` |
| W3C PROV-DM | Provenance chain in `collections.documents_json[].chunks[].provenance` |
| OAuth 2.0 / OIDC | User auth; workspace-scoped API keys in `organisations.api_keys_json[]` |
| GDPR | Document-level deletion from `collections.documents_json[]` with re-embedding trigger |
| ISO/IEC 42001 | Risk metadata in `pipelines.deployment_json.risk_metadata` |

---

## Core Tables

### organisations

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT UNIQUE NOT NULL,
    plan            TEXT NOT NULL DEFAULT 'free' CHECK (plan IN ('free','pro','enterprise')),
    settings_json   JSONB NOT NULL DEFAULT '{}',

    users_json      JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","email":"dev@example.com","full_name":"Jane Dev",
    --   "role":"developer","auth_provider":"github","is_active":true,
    --   "last_login_at":"2026-05-25T10:00:00Z"}]

    api_keys_json   JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","name":"prod-key","key_prefix":"rpb_","key_hash":"sha256...",
    --   "scopes":["query","ingest"],"workspace_slug":"main",
    --   "expires_at":null,"is_active":true}]

    workspaces_json JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","name":"Production","slug":"prod","namespace":"prod",
    --   "members":[{"user_id":"uuid","role":"editor"}],"is_active":true}]

    embedding_models_json JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","name":"text-embedding-3-large","slug":"oai-te3l",
    --   "provider":"openai","model_id":"text-embedding-3-large","dimensions":3072,
    --   "max_tokens":8191,"mteb_retrieval_score":0.685,
    --   "cost_per_1k_tokens_cents":0.013,"is_active":true}]

    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_orgs_slug ON organisations(slug);
```

### collections

Collections remain relational — they are the anchor for document management and are referenced by pipelines and evaluation runs.

```sql
CREATE TABLE collections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    workspace_slug  TEXT NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    description     TEXT,
    embedding_model_slug TEXT NOT NULL,
    vector_store    TEXT NOT NULL DEFAULT 'pgvector'
                    CHECK (vector_store IN ('pgvector','pinecone','weaviate','qdrant',
                                            'chroma','milvus','opensearch')),
    vector_store_config_json JSONB NOT NULL DEFAULT '{}',

    chunking_json   JSONB NOT NULL DEFAULT '{}',
    -- Example: {"strategy":"recursive","chunk_size":512,"chunk_overlap":50,
    --   "separators":["\n\n","\n"," "]}

    documents_json  JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","filename":"report.pdf","source_type":"upload",
    --   "source_uri":"s3://bucket/report.pdf","mime_type":"application/pdf",
    --   "file_size_bytes":2048000,"page_count":42,"content_hash":"sha256...",
    --   "metadata":{"author":"Jane","department":"engineering"},
    --   "access_tags":["engineering","public"],
    --   "status":"embedded","chunk_count":156,
    --   "ingested_at":"2026-05-25T10:00:00Z"}]

    access_control  TEXT NOT NULL DEFAULT 'workspace'
                    CHECK (access_control IN ('workspace','rbac','attribute')),
    document_count  INTEGER NOT NULL DEFAULT 0,
    chunk_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, workspace_slug, slug)
);

CREATE INDEX idx_collections_org ON collections(org_id, workspace_slug);
CREATE INDEX idx_collections_docs ON collections USING GIN (documents_json);
```

### pipelines

Pipelines embed their complete graph definition, node configurations, and deployment settings.

```sql
CREATE TABLE pipelines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    workspace_slug  TEXT NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    description     TEXT,
    pipeline_type   TEXT NOT NULL DEFAULT 'rag'
                    CHECK (pipeline_type IN ('rag','agentic_rag','hybrid','graph_rag',
                                              'ingestion','evaluation')),

    graph_json      JSONB NOT NULL,
    -- Example: {"nodes":[
    --   {"key":"loader","type":"document_loader","label":"PDF Loader",
    --    "config":{"source_types":["pdf","docx"],"ocr_enabled":true},
    --    "position":{"x":100,"y":200}},
    --   {"key":"chunker","type":"chunker","label":"Recursive Chunker",
    --    "config":{"strategy":"recursive","chunk_size":512,"overlap":50}},
    --   {"key":"embedder","type":"embedder","label":"OpenAI Embeddings",
    --    "config":{"model_slug":"oai-te3l"}},
    --   {"key":"retriever","type":"retriever","label":"Hybrid Retriever",
    --    "config":{"method":"hybrid","dense_weight":0.7,"sparse_weight":0.3,
    --      "top_k":10,"collection_slug":"docs"}},
    --   {"key":"reranker","type":"reranker","label":"Cohere Reranker",
    --    "config":{"model":"rerank-english-v3.0","top_n":5}},
    --   {"key":"generator","type":"llm_generator","label":"Claude Sonnet",
    --    "config":{"model":"claude-sonnet-4-6","provider":"anthropic",
    --      "temperature":0.1,"max_tokens":2048}}],
    --  "edges":[
    --   {"source":"loader","target":"chunker","type":"data"},
    --   {"source":"chunker","target":"embedder","type":"data"},
    --   {"source":"retriever","target":"reranker","type":"data"},
    --   {"source":"reranker","target":"generator","type":"data"}]}

    deployment_json JSONB NOT NULL DEFAULT '{}',
    -- Example: {"is_deployed":true,"endpoint_url":"/api/v1/pipelines/my-rag/query",
    --   "api_spec":{"openapi":"3.1.0","info":{"title":"My RAG Pipeline"}},
    --   "mcp":{"server_name":"my-rag","transport":"stdio",
    --     "resources":[{"uri":"rag://docs","name":"Document Search"}],
    --     "tools":[{"name":"query","description":"Query the knowledge base"}]},
    --   "risk_metadata":{"iso42001_scope":"limited","data_classification":"internal"}}

    export_code_python TEXT,
    export_code_typescript TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, workspace_slug, slug, version)
);

CREATE INDEX idx_pipelines_org ON pipelines(org_id, workspace_slug) WHERE is_active;
CREATE INDEX idx_pipelines_graph ON pipelines USING GIN (graph_json);
```

### eval_runs

Evaluation runs embed the complete query-by-query trace including retrieval hits and RAGAS metrics.

```sql
CREATE TABLE eval_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    pipeline_id     UUID NOT NULL REFERENCES pipelines(id),
    pipeline_version INTEGER NOT NULL,
    collection_id   UUID NOT NULL REFERENCES collections(id),
    name            TEXT,
    run_type        TEXT NOT NULL DEFAULT 'manual'
                    CHECK (run_type IN ('manual','scheduled','ci','chunking_benchmark')),
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','running','completed','failed','cancelled')),

    queries_json    JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id":"uuid","query":"What is retrieval augmented generation?",
    --   "expected_answer":"RAG is...",
    --   "generated_answer":"Retrieval-augmented generation (RAG) is...",
    --   "metrics":{"faithfulness":0.92,"answer_relevancy":0.88,
    --     "context_precision":0.85,"context_recall":0.90,"noise_sensitivity":0.15},
    --   "retrieval_hits":[
    --     {"chunk_id":"uuid","rank":1,"score":0.945,"method":"hybrid",
    --      "chunk_preview":"RAG combines retrieval with generation...","was_relevant":true},
    --     {"chunk_id":"uuid","rank":2,"score":0.891,"method":"hybrid",
    --      "chunk_preview":"The technique was introduced by...","was_relevant":true}],
    --   "latency":{"retrieval_ms":45,"reranking_ms":120,"generation_ms":890,"total_ms":1055},
    --   "tokens":{"input":1200,"output":350},
    --   "cost_cents":2,
    --   "embedding_model":"text-embedding-3-large","llm_model":"claude-sonnet-4-6"}]

    summary_json    JSONB NOT NULL DEFAULT '{}',
    -- Example: {"query_count":50,"avg_faithfulness":0.89,"avg_relevancy":0.85,
    --   "avg_context_precision":0.82,"avg_context_recall":0.87,
    --   "total_latency_ms":52750,"avg_latency_ms":1055,
    --   "total_tokens":77500,"total_cost_cents":98}

    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_eval_runs_pipeline ON eval_runs(pipeline_id, created_at DESC);
CREATE INDEX idx_eval_runs_collection ON eval_runs(collection_id);
CREATE INDEX idx_eval_runs_queries ON eval_runs USING GIN (queries_json);
```

### cost_records

```sql
CREATE TABLE cost_records (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organisations(id),
    workspace_slug  TEXT,
    pipeline_slug   TEXT,
    period          DATE NOT NULL,
    period_type     TEXT NOT NULL CHECK (period_type IN ('daily','monthly')),
    stage           TEXT CHECK (stage IN ('embedding','retrieval','reranking',
                                          'generation','evaluation')),
    model           TEXT,
    provider        TEXT,
    api_calls       INTEGER NOT NULL DEFAULT 0,
    tokens_input    BIGINT NOT NULL DEFAULT 0,
    tokens_output   BIGINT NOT NULL DEFAULT 0,
    total_cost_cents BIGINT NOT NULL DEFAULT 0,
    avg_latency_ms  INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, workspace_slug, pipeline_slug, period, period_type, stage, model)
);

CREATE INDEX idx_cost_org ON cost_records(org_id, period_type, period DESC);
```

### audit_log

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL CHECK (actor_type IN ('user','system','api_key','ai')),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID,
    changes_json    JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Example Queries

### Load a complete pipeline with graph and deployment config

```sql
SELECT p.*, o.name AS org_name
FROM pipelines p
JOIN organisations o ON o.id = p.org_id
WHERE p.id = $1;
```

### Evaluation quality comparison across pipeline versions

```sql
SELECT p.version,
       er.summary_json->>'avg_faithfulness' AS faithfulness,
       er.summary_json->>'avg_relevancy' AS relevancy,
       er.summary_json->>'avg_context_precision' AS precision,
       er.summary_json->>'avg_context_recall' AS recall,
       er.summary_json->>'total_cost_cents' AS cost_cents
FROM eval_runs er
JOIN pipelines p ON p.id = er.pipeline_id
WHERE p.org_id = $1 AND p.slug = $2
  AND er.status = 'completed'
ORDER BY p.version, er.created_at;
```

### Find pipelines using a specific node type

```sql
SELECT p.id, p.name, p.version, node->>'key' AS node_key, node->>'label' AS label
FROM pipelines p,
     jsonb_array_elements(p.graph_json->'nodes') AS node
WHERE p.org_id = $1
  AND node->>'type' = 'reranker'
  AND p.is_active;
```

### Worst-performing queries in an evaluation run

```sql
SELECT q->>'query' AS query_text,
       (q->'metrics'->>'faithfulness')::numeric AS faithfulness,
       (q->'metrics'->>'answer_relevancy')::numeric AS relevancy,
       (q->'latency'->>'total_ms')::integer AS latency_ms
FROM eval_runs er,
     jsonb_array_elements(er.queries_json) AS q
WHERE er.id = $1
ORDER BY (q->'metrics'->>'faithfulness')::numeric ASC
LIMIT 10;
```

### Documents in a collection by status

```sql
SELECT doc->>'filename' AS filename, doc->>'status' AS status,
       doc->>'mime_type' AS mime_type, (doc->>'chunk_count')::integer AS chunks,
       doc->>'ingested_at' AS ingested_at
FROM collections c,
     jsonb_array_elements(c.documents_json) AS doc
WHERE c.id = $1
ORDER BY doc->>'ingested_at' DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation (with users, API keys, workspaces, embedding models) | 1 | organisations |
| Collections (with documents) | 1 | collections |
| Pipelines (with graph, nodes, deployment) | 1 | pipelines |
| Evaluation (with queries, retrieval hits, metrics) | 1 | eval_runs |
| Cost Records | 1 | cost_records |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **6** | |

---

## Key Design Decisions

1. **Pipeline graph embedded as JSONB** — the complete node/edge graph with canvas positions, configurations, and deployment settings lives in a single row. This mirrors the primary access pattern: loading a pipeline renders the entire canvas. A GIN index on `graph_json` supports containment queries (find pipelines using a specific node type).

2. **Evaluation traces embedded in eval_runs** — each eval run embeds its complete query set with per-query RAGAS metrics, retrieval hits (with chunk previews), latency breakdown, and token counts. Summary statistics are pre-computed in `summary_json`. This enables single-query debugging without joins.

3. **Documents embedded in collections** — document metadata (filename, source, status, chunk count) is embedded in the collection row. The actual chunks and embeddings live in the vector store, not in PostgreSQL. The `documents_json` array is the document registry; the vector store is the retrieval index.

4. **Embedding models in organisation** — the embedding model registry is org-scoped configuration that changes infrequently. Pipelines and collections reference models by slug, decoupling the registry from usage.

5. **Cost records remain relational** — billing queries need fast aggregation across periods, stages, and models. A pre-aggregated relational table avoids expensive JSONB extraction across all eval runs.

6. **Workspace-scoped namespacing via slugs** — rather than a separate `workspaces` table with foreign keys, workspaces are embedded in the org and referenced by slug in collections and pipelines. This simplifies queries while maintaining logical isolation.

7. **MCP export as deployment metadata** — MCP server configuration is nested inside `deployment_json` on the pipeline, keeping deployment concerns together. As MCP evolves, the JSONB structure can accommodate new fields without migration.

8. **Chunking config embedded in collection** — `chunking_json` stores the strategy, chunk size, overlap, and separators. When the chunking strategy changes, the collection is re-processed and `documents_json` statuses reset to trigger re-embedding.

9. **Retrieval hit previews in eval queries** — each retrieval hit in `queries_json[].retrieval_hits[]` includes a `chunk_preview` (first ~200 chars of the chunk content). This avoids a round-trip to the vector store when reviewing evaluation results in the UI.

10. **Summary statistics pre-computed** — `summary_json` on eval_runs stores aggregate metrics (averages, totals) computed at run completion. The quality trend dashboard reads summary rows, not individual queries.
