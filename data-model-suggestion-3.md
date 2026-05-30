# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: RAG Pipeline Builder · Created: 2026-05-25

## Philosophy

Every state change in the platform — document ingestion, chunk creation, pipeline deployment, evaluation completion, retrieval query — is recorded as an immutable event in an append-only store. The current state of any entity is derived by replaying its event stream. This makes the platform's entire history queryable: what was the chunking strategy when that evaluation ran? Which documents were in the collection when that query scored 0.3 faithfulness? When did the embedding model change and did quality improve?

Events are grouped into streams (pipeline, collection, document, evaluation, query, organisation, billing). Read models are materialised projections optimised for specific access patterns: the pipeline canvas, the evaluation dashboard, the document registry, cost analytics, and quality trends. When the product needs a new view — say, a "chunk reuse" report showing which chunks appear in the most retrievals — a new projection replays existing events without schema changes.

**Best for:** Teams that need full auditability of RAG pipeline evolution, time-travel debugging ("replay the evaluation as if the collection had yesterday's documents"), and the ability to derive new analytics from historical events without backfilling. Ideal for regulated environments where document provenance and pipeline lineage must be reconstructable.

**Trade-offs:**
- (+) Complete audit trail by construction — every change is an event
- (+) Time-travel: replay evaluation at any historical collection state
- (+) New read models from existing events — no data backfill needed
- (+) Document provenance chain fully reconstructable from events
- (+) Pipeline version comparison is event replay, not snapshot diff
- (-) 8 tables (3 infrastructure + 5 read models) — more operational complexity
- (-) Event replay for large collections (millions of chunks) requires snapshots
- (-) Read models must be kept consistent with event stream via projections
- (-) Developers must think in events, not CRUD — higher learning curve

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0.2 | Event envelope: `ce_source`, `ce_type`, `ce_specversion`, `ce_time` on every event |
| OpenAPI 3.1 | Pipeline deployment events include OpenAPI spec in event data |
| JSON Schema 2020-12 | Node config schemas validated at event write time |
| MCP | Pipeline deployment events include MCP server configuration |
| RAGAS | Evaluation events carry RAGAS metric payloads |
| MTEB / BEIR | Embedding model registration events include MTEB scores |
| W3C PROV-DM | Event streams model provenance: document → chunks → embeddings → retrievals → answers |
| GDPR | Right-to-erasure: tombstone events on document streams, projection replay excludes tombstoned documents |
| ISO/IEC 42001 | AI risk events on pipeline streams for compliance reporting |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL CHECK (stream_type IN ('pipeline','collection','document',
                                                          'evaluation','query','org','billing')),
    stream_id       UUID NOT NULL,
    event_type      TEXT NOT NULL,
    event_version   INTEGER NOT NULL DEFAULT 1,
    sequence_num    BIGINT NOT NULL,
    data            JSONB NOT NULL,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata includes: actor_id, actor_type, ip_address, correlation_id, causation_id
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_num)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, sequence_num);
CREATE INDEX idx_events_type ON event_store(event_type, created_at DESC);
CREATE INDEX idx_events_ce ON event_store(ce_type, ce_time DESC);
CREATE INDEX idx_events_correlation ON event_store((metadata->>'correlation_id'));
```

#### Event Types by Stream

**pipeline stream:**
- `pipeline_created` — name, slug, workspace, pipeline_type
- `pipeline_graph_updated` — nodes[], edges[], canvas_json
- `pipeline_node_configured` — node_key, config changes
- `pipeline_version_published` — version number, snapshot of full graph
- `pipeline_deployed` — endpoint_url, api_spec, mcp_config
- `pipeline_undeployed` — reason
- `pipeline_code_exported` — language (python/typescript), code hash
- `pipeline_archived` — reason

**collection stream:**
- `collection_created` — name, slug, workspace, embedding_model, vector_store, chunking_config
- `collection_chunking_updated` — old_strategy, new_strategy, re_embed_triggered
- `collection_embedding_model_changed` — old_model, new_model, re_embed_triggered
- `collection_access_control_updated` — old_policy, new_policy

**document stream:**
- `document_ingested` — filename, source_type, source_uri, mime_type, file_size, content_hash, metadata
- `document_chunked` — chunk_count, strategy, chunk_size, overlap
- `document_embedded` — embedding_model, vector_count, duration_ms
- `document_chunk_created` — chunk_index, token_count, chunk_type, start_byte, end_byte, page_number
- `document_access_tags_updated` — old_tags, new_tags
- `document_re_embedded` — reason (model_change, chunking_change), old_model, new_model
- `document_deleted` — reason (tombstone for GDPR erasure)
- `document_archived` — reason

**evaluation stream:**
- `eval_run_started` — pipeline_id, pipeline_version, collection_id, run_type, query_count
- `eval_query_executed` — query_text, expected_answer, generated_answer, metrics (faithfulness, relevancy, precision, recall), retrieval_hits[], latency breakdown, token counts, cost
- `eval_run_completed` — summary metrics, total_cost, total_latency
- `eval_run_failed` — error details
- `chunking_benchmark_started` — strategies[], sample_queries[]
- `chunking_benchmark_result` — strategy, metrics, recommendation

**query stream:**
- `query_received` — query_text, pipeline_id, collection_id, user_id, namespace
- `query_transformed` — original_query, transformed_query, method (hyde, step_back, decomposition)
- `chunks_retrieved` — chunk_ids[], scores[], method (dense, sparse, hybrid, graph), latency_ms
- `chunks_reranked` — reranked_chunk_ids[], model, latency_ms
- `answer_generated` — answer_text, model, provider, tokens_input, tokens_output, cost_cents, latency_ms
- `query_completed` — total_latency_ms, total_cost_cents

**org stream:**
- `org_created`, `org_plan_changed`, `org_settings_updated`
- `user_invited`, `user_role_changed`, `user_deactivated`
- `workspace_created`, `workspace_member_added`, `workspace_member_removed`
- `api_key_created`, `api_key_revoked`
- `embedding_model_registered`, `embedding_model_deactivated`

**billing stream:**
- `usage_recorded` — stage (embedding, retrieval, reranking, generation, evaluation), model, tokens, cost_cents
- `daily_usage_aggregated` — workspace, pipeline, stage breakdowns
- `monthly_invoice_generated` — line items, total

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    sequence_num    BIGINT NOT NULL,
    snapshot_data   JSONB NOT NULL,
    event_count     INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, sequence_num)
);

CREATE INDEX idx_snapshots_stream ON stream_snapshots(stream_type, stream_id, sequence_num DESC);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_sequence   BIGINT NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    status          TEXT NOT NULL DEFAULT 'running'
                    CHECK (status IN ('running','paused','rebuilding','failed')),
    error_message   TEXT,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Model Tables

### rm_pipelines

```sql
CREATE TABLE rm_pipelines (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    workspace_slug  TEXT NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    current_version INTEGER NOT NULL DEFAULT 1,
    pipeline_type   TEXT NOT NULL,
    graph_json      JSONB NOT NULL,
    canvas_json     JSONB,
    deployment_json JSONB,
    export_python   TEXT,
    export_typescript TEXT,
    collection_slugs TEXT[] NOT NULL DEFAULT '{}',
    node_types      TEXT[] NOT NULL DEFAULT '{}',
    is_deployed     BOOLEAN NOT NULL DEFAULT false,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID,
    last_eval_at    TIMESTAMPTZ,
    last_eval_faithfulness NUMERIC(5,4),
    event_count     INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_pipelines_org ON rm_pipelines(org_id, workspace_slug) WHERE is_active;
CREATE INDEX idx_rm_pipelines_nodes ON rm_pipelines USING GIN (node_types);
```

### rm_collections

```sql
CREATE TABLE rm_collections (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    workspace_slug  TEXT NOT NULL,
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL,
    embedding_model_slug TEXT NOT NULL,
    embedding_model_dimensions INTEGER,
    vector_store    TEXT NOT NULL,
    chunking_strategy TEXT NOT NULL,
    chunk_size      INTEGER,
    chunk_overlap   INTEGER,
    access_control  TEXT NOT NULL DEFAULT 'workspace',
    document_count  INTEGER NOT NULL DEFAULT 0,
    chunk_count     INTEGER NOT NULL DEFAULT 0,
    embedded_count  INTEGER NOT NULL DEFAULT 0,
    pending_count   INTEGER NOT NULL DEFAULT 0,
    failed_count    INTEGER NOT NULL DEFAULT 0,
    total_size_bytes BIGINT NOT NULL DEFAULT 0,
    documents_json  JSONB NOT NULL DEFAULT '[]',
    -- Materialized document registry with current status
    last_ingestion_at TIMESTAMPTZ,
    event_count     INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_collections_org ON rm_collections(org_id, workspace_slug);
```

### rm_eval_dashboard

```sql
CREATE TABLE rm_eval_dashboard (
    id              UUID PRIMARY KEY,
    org_id          UUID NOT NULL,
    pipeline_id     UUID NOT NULL,
    pipeline_slug   TEXT NOT NULL,
    pipeline_version INTEGER NOT NULL,
    collection_id   UUID NOT NULL,
    collection_slug TEXT NOT NULL,
    run_type        TEXT NOT NULL,
    status          TEXT NOT NULL,
    query_count     INTEGER NOT NULL DEFAULT 0,
    completed_count INTEGER NOT NULL DEFAULT 0,
    avg_faithfulness NUMERIC(5,4),
    avg_relevancy   NUMERIC(5,4),
    avg_context_precision NUMERIC(5,4),
    avg_context_recall NUMERIC(5,4),
    avg_latency_ms  INTEGER,
    p95_latency_ms  INTEGER,
    total_tokens    BIGINT NOT NULL DEFAULT 0,
    total_cost_cents BIGINT NOT NULL DEFAULT 0,
    worst_queries_json JSONB NOT NULL DEFAULT '[]',
    -- Top 5 worst-scoring queries for quick triage
    chunking_comparison_json JSONB,
    -- For chunking_benchmark runs: {"strategies":[{"name":"recursive","faithfulness":0.89,...}]}
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    event_count     INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_eval_pipeline ON rm_eval_dashboard(pipeline_id, created_at DESC);
CREATE INDEX idx_rm_eval_org ON rm_eval_dashboard(org_id, updated_at DESC);
```

### rm_cost_analytics

```sql
CREATE TABLE rm_cost_analytics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    period          DATE NOT NULL,
    period_type     TEXT NOT NULL CHECK (period_type IN ('daily','monthly')),
    workspace_slug  TEXT,
    pipeline_slug   TEXT,
    stage           TEXT CHECK (stage IN ('embedding','retrieval','reranking',
                                          'generation','evaluation')),
    model           TEXT,
    provider        TEXT,
    api_calls       INTEGER NOT NULL DEFAULT 0,
    tokens_input    BIGINT NOT NULL DEFAULT 0,
    tokens_output   BIGINT NOT NULL DEFAULT 0,
    total_cost_cents BIGINT NOT NULL DEFAULT 0,
    avg_latency_ms  INTEGER,
    query_count     INTEGER NOT NULL DEFAULT 0,
    event_count     INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, period, period_type, workspace_slug, pipeline_slug, stage, model)
);

CREATE INDEX idx_rm_cost_org ON rm_cost_analytics(org_id, period_type, period DESC);
```

### rm_quality_trends

```sql
CREATE TABLE rm_quality_trends (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    pipeline_slug   TEXT NOT NULL,
    collection_slug TEXT NOT NULL,
    period          DATE NOT NULL,
    eval_run_count  INTEGER NOT NULL DEFAULT 0,
    query_count     INTEGER NOT NULL DEFAULT 0,
    avg_faithfulness NUMERIC(5,4),
    avg_relevancy   NUMERIC(5,4),
    avg_context_precision NUMERIC(5,4),
    avg_context_recall NUMERIC(5,4),
    avg_latency_ms  INTEGER,
    total_cost_cents BIGINT NOT NULL DEFAULT 0,
    document_count_at_time INTEGER,
    chunk_count_at_time INTEGER,
    embedding_model_at_time TEXT,
    chunking_strategy_at_time TEXT,
    knowledge_gap_topics TEXT[] NOT NULL DEFAULT '{}',
    event_count     INTEGER NOT NULL DEFAULT 0,
    last_event_at   TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, pipeline_slug, collection_slug, period)
);

CREATE INDEX idx_rm_quality_org ON rm_quality_trends(org_id, pipeline_slug, period DESC);
```

---

## Example Event Sequences

### Document ingestion through to embedding

```
stream: document/doc-uuid-1
  seq 1: document_ingested        {filename:"report.pdf", source_type:"upload", mime_type:"application/pdf", file_size_bytes:2048000, content_hash:"sha256...", collection_id:"coll-uuid"}
  seq 2: document_chunked         {chunk_count:156, strategy:"recursive", chunk_size:512, overlap:50}
  seq 3: document_chunk_created   {chunk_index:0, token_count:128, chunk_type:"heading", start_byte:0, end_byte:245, page_number:1}
  ...
  seq 158: document_chunk_created {chunk_index:155, token_count:98, chunk_type:"text", start_byte:1995000, end_byte:1995340, page_number:42}
  seq 159: document_embedded      {embedding_model:"text-embedding-3-large", vector_count:156, duration_ms:4500}
```

### Evaluation run with RAGAS metrics

```
stream: evaluation/eval-uuid-1
  seq 1: eval_run_started         {pipeline_id:"pipe-uuid", pipeline_version:3, collection_id:"coll-uuid", run_type:"manual", query_count:50}
  seq 2: eval_query_executed      {query:"What is RAG?", generated_answer:"...", metrics:{faithfulness:0.95, relevancy:0.92, precision:0.88, recall:0.91}, retrieval_hits:[{chunk_id:"...", rank:1, score:0.94}], latency:{retrieval_ms:42, reranking_ms:110, generation_ms:850}, tokens:{input:1200, output:350}, cost_cents:2}
  ...
  seq 51: eval_query_executed     {query:"How does hybrid retrieval work?", ...}
  seq 52: eval_run_completed      {avg_faithfulness:0.89, avg_relevancy:0.85, avg_precision:0.82, avg_recall:0.87, total_cost_cents:98, total_latency_ms:52750}
```

### Pipeline evolution and deployment

```
stream: pipeline/pipe-uuid-1
  seq 1: pipeline_created         {name:"Product FAQ RAG", slug:"product-faq", workspace:"prod", pipeline_type:"rag"}
  seq 2: pipeline_graph_updated   {nodes:[{key:"retriever",type:"retriever",config:{method:"dense",top_k:10}},...], edges:[...]}
  seq 3: pipeline_version_published {version:1}
  seq 4: pipeline_deployed        {endpoint_url:"/api/v1/pipelines/product-faq/query", api_spec:{...}}
  seq 5: pipeline_graph_updated   {nodes:[{key:"retriever",type:"retriever",config:{method:"hybrid",dense_weight:0.7}},...]}
  seq 6: pipeline_node_configured {node_key:"reranker", config:{model:"rerank-english-v3.0", top_n:5}}
  seq 7: pipeline_version_published {version:2}
  seq 8: pipeline_deployed        {endpoint_url:"/api/v1/pipelines/product-faq/query", mcp:{server_name:"product-faq",...}}
```

---

## Example Queries

### Rebuild a pipeline's state at a specific version

```sql
SELECT e.event_type, e.data, e.ce_time
FROM event_store e
WHERE e.stream_type = 'pipeline'
  AND e.stream_id = $1
  AND e.sequence_num <= (
      SELECT e2.sequence_num FROM event_store e2
      WHERE e2.stream_type = 'pipeline' AND e2.stream_id = $1
        AND e2.event_type = 'pipeline_version_published'
        AND e2.data->>'version' = $2::text
      LIMIT 1
  )
ORDER BY e.sequence_num;
```

### Quality trend across evaluation runs

```sql
SELECT period, avg_faithfulness, avg_relevancy,
       avg_context_precision, avg_context_recall,
       embedding_model_at_time, chunking_strategy_at_time,
       document_count_at_time
FROM rm_quality_trends
WHERE org_id = $1 AND pipeline_slug = $2
ORDER BY period;
```

### Cost breakdown by pipeline stage

```sql
SELECT stage, model, provider,
       SUM(api_calls) AS total_calls,
       SUM(tokens_input + tokens_output) AS total_tokens,
       SUM(total_cost_cents) AS cost_cents
FROM rm_cost_analytics
WHERE org_id = $1 AND period_type = 'daily'
  AND period >= date_trunc('month', now())
GROUP BY stage, model, provider
ORDER BY cost_cents DESC;
```

### Documents affected by an embedding model change

```sql
SELECT e.stream_id AS document_id, e.data->>'filename' AS filename,
       e.data->>'old_model' AS old_model, e.data->>'new_model' AS new_model,
       e.ce_time
FROM event_store e
WHERE e.stream_type = 'document'
  AND e.event_type = 'document_re_embedded'
  AND e.data->>'new_model' = $1
ORDER BY e.ce_time DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_pipelines, rm_collections, rm_eval_dashboard, rm_cost_analytics, rm_quality_trends |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Query-level events for retrieval provenance** — every production query records `chunks_retrieved`, `chunks_reranked`, and `answer_generated` as separate events. This enables retroactive analysis: "which chunks were most frequently retrieved but marked irrelevant?" and "which queries triggered fallback web retrieval?"

2. **Evaluation as event stream** — each `eval_query_executed` event carries the full RAGAS metric payload, retrieval hits, latency breakdown, and cost. The `rm_eval_dashboard` projection materialises summary statistics. New projections (e.g., per-chunk retrieval frequency) can replay evaluation events without re-running evaluations.

3. **Document lifecycle as event stream** — the document stream captures ingestion → chunking → embedding with per-chunk events. GDPR erasure is a `document_deleted` tombstone event; the collection projection replays and excludes tombstoned documents. This preserves the audit trail (the document existed and was deleted) while removing it from active retrieval.

4. **Quality trends as a dedicated read model** — `rm_quality_trends` snapshots RAGAS metrics alongside the collection and pipeline state at evaluation time (document count, chunk count, embedding model, chunking strategy). This enables correlating quality changes with infrastructure changes without joining events.

5. **Pipeline version as event milestone** — `pipeline_version_published` is a marker event. Replaying events up to this marker reconstructs the exact pipeline state at that version. This is more powerful than storing version snapshots because intermediate edits between versions are also visible.

6. **Billing as event stream** — every API call (embedding, retrieval, reranking, generation) produces a `usage_recorded` event. The `rm_cost_analytics` projection aggregates these into daily/monthly rollups. Billing disputes are resolved by replaying the raw usage events.

7. **CloudEvents envelope on every event** — `ce_source`, `ce_type`, `ce_specversion`, and `ce_time` conform to CloudEvents 1.0.2. Events can be exported to external event buses (Kafka, EventBridge) without transformation.

8. **Correlation IDs for request tracing** — `metadata.correlation_id` links events across streams for a single user request (e.g., a query that triggers retrieval events on the query stream and usage events on the billing stream). This provides distributed-tracing-like correlation without an external tracing system.

9. **Knowledge gap detection from event replay** — by replaying `query_received` events and comparing query topics to `document_ingested` events, a projection can surface topics that users ask about but the corpus doesn't cover. This is stored in `rm_quality_trends.knowledge_gap_topics`.

10. **Chunking benchmarks as evaluation events** — `chunking_benchmark_started` and `chunking_benchmark_result` events capture the automated chunking advisor's experiments. The `rm_eval_dashboard` projection includes `chunking_comparison_json` for benchmark runs, showing which strategy scored best on the sample queries.
