# RAG Pipeline Builder — Phased Development Plan

> Project: 342-rag-pipeline-builder · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and `data-model-suggestion-1.md` (the normalized relational model, chosen below). It defines the technology stack, project structure, and a phased build of a framework-agnostic visual RAG pipeline builder with built-in evaluation, hybrid retrieval, multi-tenant access control, and MCP export.

---

## Core Requirements (synthesised)

- **What it does:** Design, deploy, and evaluate retrieval-augmented generation pipelines through a visual canvas with bidirectional code export, without locking the user into a single orchestration framework. Ingests documents, chunks and embeds them, retrieves via hybrid (dense + sparse) search, generates answers, and evaluates quality with RAGAS-compatible metrics — all in one product.
- **Who uses it:** AI engineers building knowledge-base assistants; platform teams standardising an internal RAG stack; data teams reducing time-to-query on proprietary corpora; enterprise architects replacing legacy search.
- **Key differentiators:** (1) framework-agnostic visual builder with clean code export; (2) AI chunking-strategy advisor that benchmarks strategies against sample queries; (3) evaluation closed-loop inside the same UI; (4) schema-aware ingestion (PDF tables, images); (5) first-class multi-tenant RBAC at the retrieval layer; (6) MCP server export.
- **Deployment model:** Self-hosted via Docker / Docker Compose (Kubernetes-ready), with an optional managed cloud. API-first with a web UI.
- **Integration surface:** LLM providers (OpenAI, Anthropic, Cohere, Ollama, NVIDIA NIM via OpenAI-compatible API), embedding providers, vector stores (pgvector default; Qdrant, Pinecone, Weaviate, Chroma adapters), RAGAS, MCP hosts.
- **Standards:** OpenAPI 3.1, JSON Schema 2020-12, RFC 9110 (HTTP semantics), RFC 7807 (problem+json errors), RFC 6749/7636 (OAuth 2.0 + PKCE), RFC 7519 (JWT), OpenID Connect, MCP (2025-11), MTEB (model selection), RAGAS metrics, W3C PROV-DM (provenance), OWASP LLM Top 10, ISO 8601 (timestamps), GDPR (right-to-erasure), AES-256 at rest.

### Data Model Decision

Adopt **Data Model Suggestion 1 — Entity-Centric Normalized Relational** (17 tables) as the canonical schema. Rationale: the product targets multi-tenant enterprise deployments where GDPR cascade-erasure, per-document provenance, cross-pipeline cost/quality analytics, and namespace isolation all require foreign-key-backed lineage. RAGAS metrics as first-class columns enable SQL-native quality dashboards. The one concession to Suggestion 2: the visual canvas layout is stored as `pipelines.canvas_json` JSONB for fast single-row render, while the executable graph remains normalized in `pipeline_nodes` / `pipeline_edges` (the canvas is a presentation cache derived from the normalized graph).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Backend language | Python 3.12 | The RAG ecosystem (LlamaIndex, LangChain, Haystack, RAGAS, MCP Python SDK, pdf/table extraction libs) is Python-first. Framework-agnostic component wrapping requires importing all three frameworks — only feasible in Python. |
| API framework | FastAPI | Native OpenAPI 3.1 generation (a stated requirement), Pydantic v2 validation, async support for concurrent retriever/LLM calls, and first-class dependency injection for auth/tenancy. |
| Data validation | Pydantic v2 | Drives request/response models, node config schemas (exported as JSON Schema 2020-12), and settings. |
| Primary database | PostgreSQL 16 + pgvector 0.7 | The 17-table normalized model needs a real RDBMS with FKs, CASCADE, partial/GIN indexes, and `JSONB`. pgvector provides the default zero-extra-dependency vector store so the MVP ships without a separate vector DB. |
| Vector store abstraction | `VectorStore` protocol; pgvector default | Adapters for Qdrant, Pinecone, Weaviate, Chroma added later. Framework-agnostic goal demands a thin store interface, not lock-in. |
| ORM / migrations | SQLAlchemy 2.0 (async) + Alembic | Async ORM matches FastAPI; Alembic gives versioned migrations required by the Definition of Done. |
| Task queue | Celery + Redis | Ingestion (parse → chunk → embed), evaluation runs, and chunking benchmarks are long-running async workloads that must survive request lifecycles and be retryable. |
| Cache / broker | Redis 7 | Celery broker + result backend, plus short-lived query/embedding cache. |
| LLM + embedding access | Provider clients behind an `LLMProvider` / `Embedder` protocol; OpenAI-compatible base | OpenAI API is the de facto standard (Ollama, NIM, many self-hosted models implement it), maximising portability. Anthropic + Cohere native clients added for generation/reranking. |
| Evaluation engine | RAGAS (`ragas`) | The only widely adopted RAG eval framework; metrics (faithfulness, answer relevancy, context precision/recall, noise sensitivity) map directly to `eval_queries` columns. |
| Sparse retrieval | PostgreSQL full-text (`tsvector`) + BM25 scoring | Co-locates sparse index with pgvector for the MVP; avoids a second engine. Reciprocal Rank Fusion combines dense + sparse. |
| Document parsing | `pypdf` + `pdfplumber` (tables), `python-docx`, `beautifulsoup4` (HTML), `markdown-it-py`, `unstructured` (fallback) | Schema-aware ingestion (PDF table extraction) is a differentiator; pdfplumber extracts table structure. |
| Frontend | TypeScript + React 18 + Vite | The visual canvas is the headline feature; React has the strongest graph-canvas ecosystem. |
| Canvas library | React Flow (`@xyflow/react`) | Purpose-built node/edge canvas with handles, custom nodes, and serialisable graph state; used by Langflow. |
| UI components | shadcn/ui + Tailwind CSS | Fast, accessible, themeable component layer for dashboards and config panels. |
| Code export | Jinja2 templates (Python), Handlebars/TS template strings (TypeScript) | Bidirectional export must produce idiomatic framework code from the normalized graph; templating keeps generators auditable. |
| MCP export | `mcp` (Python SDK) | Official server-side SDK; exports a deployed pipeline as Resources (collections) + Tools (query) + Prompts (templates). |
| Auth | OAuth 2.0 + PKCE, JWT (`pyjwt`), OIDC via `authlib` | Standards-required; JWT claims (tenant + access tags) propagate to the retrieval layer for access-scoped queries. |
| Testing | pytest + pytest-asyncio + httpx (backend); Vitest + React Testing Library + Playwright (frontend) | Standard stacks; Playwright covers the canvas E2E flow. |
| Mocking | `respx` (HTTP), `pytest` fixtures, `testcontainers` (Postgres/Redis for integration) | Deterministic provider/LLM mocking; real Postgres for migration and vector tests. |
| Lint / format / types | Ruff + Black + mypy (Python); ESLint + Prettier + tsc (TS) | Required by Definition of Done. |
| Package managers | uv (Python), pnpm (TS) | Fast, lockfile-based, reproducible. |
| Containerisation | Docker + docker-compose | Self-hosted deployment is the primary target; compose wires api, worker, postgres+pgvector, redis, frontend. |
| Errors | RFC 7807 `application/problem+json` | Machine-readable, consistent API errors. |

### Project Structure

```
rag-pipeline-builder/
├── docker-compose.yml
├── Dockerfile.api
├── Dockerfile.worker
├── Dockerfile.frontend
├── pyproject.toml                 # uv-managed backend
├── alembic.ini
├── .env.example
├── backend/
│   ├── ragpb/
│   │   ├── main.py                # FastAPI app factory, router mount, exception handlers
│   │   ├── config.py              # Pydantic Settings (env-driven)
│   │   ├── db/
│   │   │   ├── session.py         # async engine + session dependency
│   │   │   ├── models/            # SQLAlchemy ORM models (one file per domain)
│   │   │   └── migrations/        # Alembic versions
│   │   ├── schemas/               # Pydantic request/response + node config schemas
│   │   ├── api/
│   │   │   ├── deps.py            # auth, tenancy, pagination dependencies
│   │   │   ├── errors.py          # RFC 7807 problem responses
│   │   │   └── routes/            # auth, workspaces, collections, documents,
│   │   │                          #   pipelines, query, eval, export, mcp
│   │   ├── auth/                  # OAuth2/PKCE, JWT, OIDC, RBAC, access tags
│   │   ├── ingestion/
│   │   │   ├── parsers/           # pdf, docx, html, markdown, text, table extractor
│   │   │   ├── chunking/          # fixed, sentence, recursive, semantic strategies
│   │   │   └── pipeline.py        # parse → chunk → embed orchestration
│   │   ├── embeddings/            # Embedder protocol + provider adapters
│   │   ├── vectorstores/          # VectorStore protocol + pgvector + adapters
│   │   ├── retrieval/             # dense, sparse(BM25), RRF fusion, reranker
│   │   ├── llm/                   # LLMProvider protocol + provider adapters
│   │   ├── execution/             # graph runtime: topological exec of nodes
│   │   ├── nodes/                 # node registry + typed node implementations
│   │   ├── evaluation/            # RAGAS runner, golden set, benchmarker
│   │   ├── advisor/               # AI chunking advisor, query reformulation (HyDE)
│   │   ├── agentic/               # query grading, doc relevance, reformulation loop
│   │   ├── export/                # python + typescript code generators, MCP export
│   │   ├── mcpserver/             # runtime MCP server wrapping a deployed pipeline
│   │   ├── cost/                  # cost/latency profiler + cost_records writer
│   │   ├── tasks/                 # Celery app + ingest/eval/benchmark tasks
│   │   └── observability/         # per-query trace recorder
│   └── tests/
│       ├── unit/
│       ├── integration/
│       ├── e2e/
│       └── fixtures/              # sample.pdf, golden_queries.json, etc.
└── frontend/
    ├── package.json               # pnpm
    ├── vite.config.ts
    ├── src/
    │   ├── api/                   # generated OpenAPI client
    │   ├── canvas/                # React Flow canvas, custom nodes, edge validation
    │   ├── nodes/                 # node config panels (one per node type)
    │   ├── pages/                 # dashboard, pipeline editor, eval, trace viewer
    │   ├── components/            # shadcn/ui-based shared components
    │   └── lib/                   # auth, query client, code-view pane
    └── tests/
```

---

## Phase 1: Foundation & Tenancy

### Purpose
Establish the runnable skeleton: FastAPI app, async Postgres with the normalized schema, Alembic migrations, Docker Compose stack, configuration, RFC 7807 error handling, and the multi-tenant auth layer. After this phase, the API boots, migrations apply, a user can authenticate, and every request is scoped to an organisation/workspace. Nothing RAG-specific runs yet, but the tenancy and access-control spine that the retrieval layer depends on exists.

### Tasks

#### 1.1 — Project scaffold, config, and Docker Compose

**What**: Bootable backend + frontend skeleton with a compose stack (api, worker, postgres+pgvector, redis, frontend).

**Design**:
- `config.py` using `pydantic_settings.BaseSettings`:
  ```python
  class Settings(BaseSettings):
      database_url: str            # postgresql+asyncpg://...
      redis_url: str = "redis://redis:6379/0"
      jwt_secret: str
      jwt_algorithm: str = "HS256"
      access_token_ttl_seconds: int = 3600
      oidc_issuer: str | None = None
      default_embedding_provider: str = "openai"
      openai_api_key: str | None = None
      anthropic_api_key: str | None = None
      cohere_api_key: str | None = None
      data_at_rest_key: str | None = None   # AES-256 key for sensitive fields
      env: str = "development"
      model_config = SettingsConfigDict(env_file=".env")
  ```
- `main.py`: `create_app()` factory mounts `/api/v1` routers, registers RFC 7807 exception handlers, adds CORS, and a `/healthz` returning `{"status":"ok","db":bool,"redis":bool}`.
- `docker-compose.yml` services: `postgres` (`pgvector/pgvector:pg16`), `redis:7`, `api`, `worker`, `frontend`; healthchecks gate `api` on `postgres`.

**Testing**:
- `Unit: Settings loads from env → fields populated, defaults applied when unset`
- `Unit: missing jwt_secret → ValidationError naming jwt_secret`
- `Integration (testcontainers): GET /healthz → 200, db true, redis true`
- `E2E: docker compose up → /healthz reachable on host port`

#### 1.2 — Database models & migrations (normalized schema)

**What**: SQLAlchemy 2.0 ORM models for all 17 tables from Data Model Suggestion 1, plus the initial Alembic migration.

**Design**:
- Domains and tables: Org/Access (`organisations`, `users`, `api_keys`, `workspaces`, `workspace_members`); Documents (`embedding_models`, `collections`, `documents`, `chunks`); Authoring (`pipelines`, `pipeline_nodes`, `pipeline_edges`); Evaluation (`eval_runs`, `eval_queries`, `retrieval_hits`); Cost/Audit (`cost_records`, `audit_log`).
- Enable extensions in migration: `CREATE EXTENSION IF NOT EXISTS vector; ... "uuid-ossp"`.
- `chunks` carries a pgvector `embedding` column added in Phase 3; Phase 1 creates the base columns and provenance fields (`start_byte`, `end_byte`, `page_number`, `section_title`, `chunk_type`).
- All timestamps `TIMESTAMPTZ` (ISO 8601 on the wire). All money in integer `*_cents`.
- Indexes per the data model (e.g. `idx_documents_access` GIN on `access_tags`, partial `idx_pipelines_workspace WHERE is_active`).
- `audit_log` declared `PARTITION BY RANGE (created_at)` with an initial monthly partition.

**Testing**:
- `Integration (testcontainers): alembic upgrade head → all 17 tables + indexes exist`
- `Integration: insert org → workspace → collection → document → chunk, then DELETE document → chunks CASCADE-removed (count 0)`
- `Integration: duplicate (org_id,email) on users → IntegrityError`
- `Unit: ORM model round-trips JSONB defaults ('{}' / '[]') correctly`

#### 1.3 — Auth: OAuth2 + PKCE, JWT, RBAC, tenancy dependency

**What**: Authentication endpoints and a `current_principal` dependency that resolves tenant + role + access tags for every request.

**Design**:
- Endpoints: `POST /api/v1/auth/token` (password + PKCE code exchange), `POST /api/v1/auth/refresh`, optional OIDC callback `GET /api/v1/auth/oidc/callback` via authlib.
- JWT claims (RFC 7519): `sub` (user id), `org` (org id), `wsp` (active workspace), `role`, `tags` (access tags []), `scopes`, `exp`, `iat`.
- API-key auth alternative: header `Authorization: Bearer rpb_<key>`; look up by `key_prefix`, verify `key_hash` (argon2), check `scopes`/`workspace_id`.
- `Principal` dataclass: `{ user_id, org_id, workspace_id, role, scopes, access_tags, actor_type }`.
- `require_scope(scope)` and `require_role(min_role)` dependencies; role order `viewer<developer<admin<owner`.
- All tenant-scoped queries MUST filter by `org_id` (and `workspace_id` where applicable) sourced from `Principal`, never from the request body.

**Testing**:
- `Unit: JWT encode/decode round-trip → claims preserved; tampered signature → InvalidTokenError`
- `Unit: argon2 verify of stored api_keys.key_hash → match/no-match`
- `Integration: POST /auth/token valid creds → 200 + access/refresh tokens`
- `Integration: POST /auth/token bad password → 401 problem+json (RFC 7807), title "invalid_credentials"`
- `Integration: request with viewer role to a developer-scoped endpoint → 403 problem+json`
- `Integration: api key scoped to workspace A querying workspace B → 403`

#### 1.4 — RFC 7807 errors, pagination, audit logging

**What**: Consistent error envelope, `Link`-header pagination, and an audit-log writer for mutations.

**Design**:
- Exception handler maps domain exceptions → `application/problem+json`: `{type, title, status, detail, instance, errors?}`.
- Pagination dependency: `?limit&cursor`; responses set `Link: <...>; rel="next"` (RFC 8288).
- `audit.record(actor, action, entity_type, entity_id, changes)` inserts into `audit_log`; called by a FastAPI dependency on all non-GET routes.

**Testing**:
- `Unit: ValidationError → problem+json with field-level errors[]`
- `Unit: NotFoundError → 404 problem+json`
- `Integration: list endpoint with >limit rows → Link rel=next present; following cursor returns next page; final page omits Link`
- `Integration: create collection → audit_log row with action="collection.create"`

---

## Phase 2: Document Ingestion & Chunking

### Purpose
Build the document domain: collections, document upload from multiple sources, multi-format parsing (including schema-aware PDF table extraction), and configurable chunking strategies — run asynchronously via Celery. After this phase, a user can create a collection, upload documents, and see them parsed into typed chunks with byte-range provenance. No embeddings yet; this is the substrate retrieval will index.

### Tasks

#### 2.1 — Collections & embedding-model registry

**What**: CRUD for `collections` and the org-scoped `embedding_models` registry.

**Design**:
- `POST/GET/PATCH/DELETE /api/v1/collections`; collection holds `embedding_model_id`, `vector_store`, `chunking_strategy`, `chunk_size`, `chunk_overlap`, `access_control`.
- Embedding-model registry seeded with common models incl. MTEB retrieval scores and `cost_per_1k_tokens_cents` (e.g. `text-embedding-3-large` dim 3072, MTEB 0.685).
- Collection deletion cascades to documents/chunks (GDPR erasure path).

**Testing**:
- `Unit: collection create with chunk_overlap >= chunk_size → ValidationError`
- `Integration: create collection referencing unknown embedding_model_id → 422 problem+json`
- `Integration: DELETE collection → documents and chunks CASCADE removed`

#### 2.2 — Document parsers (schema-aware)

**What**: A `Parser` protocol with implementations for PDF, DOCX, HTML, Markdown, and plain text that emit structured blocks.

**Design**:
```python
class Block(TypedDict):
    type: Literal["text","table","image_caption","code","heading"]
    content: str          # tables serialised as Markdown
    page_number: int | None
    section_title: str | None
    start_byte: int | None
    end_byte: int | None

class Parser(Protocol):
    mime_types: set[str]
    def parse(self, data: bytes, filename: str) -> list[Block]: ...
```
- PDF: `pdfplumber` extracts tables as `type="table"` (Markdown grid); body text as `type="text"` with `page_number`; headings detected by font-size heuristic.
- `content_hash` (sha256) computed for dedup; duplicate hash in a collection → skip re-parse, link to existing.
- Registry resolves parser by MIME; unknown MIME → `unstructured` fallback, else `UnsupportedMediaType` (415).

**Testing**:
- `Fixture: sample.pdf with a table → blocks include one type="table" with Markdown rows; page_number set`
- `Fixture: sample.docx → heading + text blocks ordered`
- `Unit: unsupported .xyz mime → UnsupportedMediaType (415 problem+json)`
- `Unit: identical bytes uploaded twice → second returns existing document id, no new chunks`

#### 2.3 — Chunking strategies

**What**: Pluggable chunkers: fixed-size, sentence, recursive (separator-based), and a semantic chunker stub.

**Design**:
```python
class Chunker(Protocol):
    name: str
    def chunk(self, blocks: list[Block], *, size: int, overlap: int) -> list[ChunkDraft]: ...

@dataclass
class ChunkDraft:
    chunk_index: int
    content: str
    token_count: int          # tiktoken cl100k_base
    chunk_type: str
    page_number: int | None
    section_title: str | None
    start_byte: int | None
    end_byte: int | None
    metadata: dict
```
- Recursive splits on `["\n\n","\n",". "," "]` honouring `size`/`overlap`; never splits a `table` block.
- Token counts via `tiktoken`.

**Testing**:
- `Unit: recursive chunker, 1000-token text, size=512 overlap=50 → 3 chunks, overlap region matches`
- `Unit: table block preserved as a single chunk regardless of size`
- `Unit: chunk_index is contiguous and unique`

#### 2.4 — Ingestion task (async) & document upload API

**What**: Upload endpoints and the Celery task chain parse → chunk → persist with status transitions.

**Design**:
- `POST /api/v1/collections/{id}/documents` (multipart upload) or `{source_type,url}` for URL/S3/Drive/Notion sources; enqueues `ingest_document.delay(document_id)`.
- Status state machine on `documents.status`: `pending → processing → chunked → (embedded in Phase 3) | failed`. Errors set `failed` + `error_message`.
- Task is idempotent on `document_id`; rerun replaces chunks transactionally.
- `GET /api/v1/documents/{id}` returns status; `GET .../chunks` lists chunks with provenance.

**Testing**:
- `Integration (mocked storage): upload sample.pdf → task runs (eager) → document.status="chunked", chunks persisted with token_count`
- `Integration: parser raises → status="failed", error_message set, 0 chunks`
- `Integration: re-ingest same document → old chunks replaced, no duplicates (unique chunk_index holds)`
- `E2E: upload → poll GET document until chunked → GET chunks returns provenance fields`

---

## Phase 3: Embeddings & Hybrid Retrieval

### Purpose
Turn chunks into searchable vectors and implement the core retrieval engine: dense (pgvector), sparse (Postgres FTS/BM25), and Reciprocal Rank Fusion — the de facto 2026 production default. After this phase, a query against a collection returns ranked, access-scoped chunks. This is the heart of the product's retrieval quality.

### Tasks

#### 3.1 — Embedder protocol & providers; embed step

**What**: `Embedder` interface with OpenAI-compatible and Cohere adapters; extend the ingestion task to embed chunks.

**Design**:
```python
class Embedder(Protocol):
    model_id: str
    dimensions: int
    async def embed(self, texts: list[str]) -> list[list[float]]: ...
    async def embed_query(self, text: str) -> list[float]: ...
```
- OpenAI-compatible adapter takes `base_url` (works for Ollama/NIM) + `api_key`.
- Migration adds `chunks.embedding vector(N)` and an HNSW index `USING hnsw (embedding vector_cosine_ops)`. Dimension comes from the collection's embedding model; collections with differing dims use a partitioned/per-collection index strategy (store dimension on collection; reject mismatches).
- Ingestion task batches `embed()` (batch size 96), writes vectors, sets `is_embedded=true`, advances `documents.status` to `embedded`. Records cost into `cost_records` (stage=`embedding`).

**Testing**:
- `Unit (respx-mocked OpenAI): embed(["a","b"]) → 2 vectors of len=dimensions`
- `Unit: provider 429 → retried with backoff, then surfaced as EmbeddingError after max retries`
- `Integration: ingest → chunks have non-null embedding; cost_records embedding row written`

#### 3.2 — Dense, sparse, and RRF fusion retrieval

**What**: Retriever components and a `hybrid` retriever combining them via RRF, with access-tag filtering.

**Design**:
```python
@dataclass
class RetrievedChunk:
    chunk_id: UUID; content: str; score: float
    method: Literal["dense","sparse","hybrid"]
    rank: int; document_id: UUID; page_number: int | None; chunk_type: str

class Retriever(Protocol):
    async def retrieve(self, query: str, *, top_k: int,
                       access_tags: list[str]) -> list[RetrievedChunk]: ...
```
- Dense: `ORDER BY embedding <=> :qvec LIMIT k`, filtered `WHERE collection_id=:c AND (access_tags && :user_tags OR access_control='workspace')`.
- Sparse: `to_tsvector(content) @@ plainto_tsquery(:q)` ranked by `ts_rank_cd`; BM25-style.
- RRF: `score = Σ 1/(k_const + rank_i)`, `k_const=60`; configurable `dense_weight`/`sparse_weight`.
- Access scoping enforced in SQL from `Principal.access_tags` — never trust client-supplied tags.

**Testing**:
- `Integration (real Postgres + fixed vectors): dense retrieve → chunks ordered by cosine similarity`
- `Integration: sparse retrieve for keyword present only in one chunk → that chunk ranked first`
- `Unit: RRF of two ranked lists → known fused order for hand-computed example`
- `Integration: user lacking tag "finance" → finance-tagged chunks excluded from results`

#### 3.3 — Reranker (optional node)

**What**: A reranker wrapper (Cohere `rerank` / cross-encoder) reordering top-k to top-n.

**Design**: `Reranker.rerank(query, chunks, top_n) -> list[RetrievedChunk]`; records cost (stage=`reranking`). Degrades gracefully to identity if no reranker configured.

**Testing**:
- `Unit (mocked Cohere): rerank reorders by returned relevance, truncates to top_n`
- `Unit: reranker unavailable → falls back to input order, logs warning`

---

## Phase 4: Pipeline Graph, Execution Runtime & Query API

### Purpose
Introduce pipelines as executable graphs of typed nodes and an execution runtime that runs a query through them, producing an answer plus a per-query trace. This binds ingestion, retrieval, and generation into the user-defined pipeline and exposes the primary `query` API. After this phase the product delivers end-to-end RAG: define a pipeline, query it, get a traced answer.

### Tasks

#### 4.1 — Node registry & typed node config schemas

**What**: A registry mapping `node_type` → implementation + Pydantic config model (exported as JSON Schema 2020-12).

**Design**:
- Node types (from data model): `document_loader, chunker, embedder, vector_store, bm25_index, retriever, reranker, fusion, query_transformer, llm_generator, prompt_template, output_parser, router, evaluator, guardrail, mcp_tool, custom`.
- Each node: `class Node(Protocol): type: str; ConfigModel: type[BaseModel]; async def run(self, ctx, inputs) -> dict`.
- `GET /api/v1/nodes` returns the catalogue with each node's JSON Schema for the frontend config panels.

**Testing**:
- `Unit: registry returns config JSON Schema for retriever node with dense_weight/sparse_weight/top_k`
- `Unit: invalid retriever config (top_k<=0) → ValidationError`

#### 4.2 — Pipeline CRUD, versioning & graph validation

**What**: CRUD for `pipelines`/`pipeline_nodes`/`pipeline_edges` with version bump on edit and DAG validation.

**Design**:
- `POST /api/v1/pipelines`, `PATCH` creates a new `version` (immutable history; `UNIQUE(workspace_id,slug,version)`).
- Validation: graph is a DAG (no cycles except explicitly allowed `conditional`/`fallback` loop-back for agentic mode); edge type compatibility (a `retriever` output may feed `reranker`/`generator`); exactly one terminal generator for `rag` type.
- `canvas_json` stores positions for render; nodes/edges remain normalized.

**Testing**:
- `Unit: cyclic data edges in a 'rag' pipeline → ValidationError "cycle detected"`
- `Unit: retriever → chunker edge (type-incompatible) → ValidationError`
- `Integration: PATCH pipeline → new version row; previous version intact`

#### 4.3 — LLM provider abstraction & generation node

**What**: `LLMProvider` protocol with OpenAI/Anthropic/Cohere/Ollama adapters and the `llm_generator` node with prompt templating.

**Design**:
```python
class LLMProvider(Protocol):
    async def complete(self, *, system: str, messages: list[Message],
                       temperature: float, max_tokens: int) -> Completion
# Completion: {text, input_tokens, output_tokens, model, provider}
```
- Default RAG prompt template:
  ```
  System: You answer strictly from the provided context. If the answer is not in
  the context, say you don't know. Cite sources by [n].
  User: Question: {{query}}
  Context:
  {{#each chunks}}[{{@index}}] {{content}} (source: {{document}} p.{{page}})
  {{/each}}
  ```
- OWASP LLM Top 10: context is delimited and the system prompt forbids out-of-context answers (prompt-injection mitigation, A01); a guardrail node hook is reserved.

**Testing**:
- `Unit (mocked): complete() → Completion with token counts; cost recorded stage=generation`
- `Unit: prompt template renders chunks with [n] citations and source metadata`

#### 4.4 — Execution runtime, query API & per-query trace

**What**: Topological executor that runs a query through the graph and the `POST /query` endpoint returning answer + trace.

**Design**:
- `POST /api/v1/pipelines/{slug}/query` body `{query, top_k?, stream?}` → `{answer, citations[], trace}`.
- Executor topologically orders nodes, passes typed payloads along edges, times each node, accumulates tokens/cost.
- Trace structure (observability):
  ```python
  @dataclass
  class QueryTrace:
      query: str
      retrieved: list[RetrievedChunk]       # → persisted as retrieval_hits on eval
      answer: str
      per_node: list[NodeTiming]            # node_key, ms, tokens_in, tokens_out
      retrieval_latency_ms: int; generation_latency_ms: int; total_latency_ms: int
      total_tokens: int; cost_cents: int
  ```
- Access scoping: `Principal.access_tags` flow into the retriever node.
- Streaming via SSE when `stream=true`.

**Testing**:
- `Integration (mocked LLM, real Postgres+pgvector): query a 3-node pipeline → answer non-empty, trace lists retrieved chunks with ranks/scores and per-node timings`
- `Integration: query with top_k=2 → exactly 2 retrieved chunks in trace`
- `Integration: pipeline missing generator → 422 at validation time, not query time`
- `E2E: ingest fixture corpus → create rag pipeline → query → answer cites a fixture document`

---

## Phase 5: Evaluation In The Loop (RAGAS)

### Purpose
Close the build-evaluate-improve loop inside the product. Run a golden query set against a pipeline, compute RAGAS-compatible metrics, persist per-query results and retrieval hits, and surface quality trends across pipeline versions — the differentiator that today requires a separate tool.

### Tasks

#### 5.1 — Golden query sets & eval-run lifecycle

**What**: Manage golden query sets and the `eval_runs` lifecycle as an async task.

**Design**:
- `POST /api/v1/pipelines/{slug}/eval` body `{golden_set_id|queries[], run_type}` → enqueues `run_eval.delay(eval_run_id)`.
- `eval_runs.status`: `pending → running → completed | failed | cancelled`.
- Golden query: `{query_text, expected_answer?}`. Reference-free RAGAS metrics need no `expected_answer` except context_recall.

**Testing**:
- `Integration: create eval run → status transitions pending→running→completed (eager task)`
- `Unit: cancel a pending run → status="cancelled", task not executed`

#### 5.2 — RAGAS metric computation & persistence

**What**: For each golden query, execute the pipeline, run RAGAS, persist `eval_queries` + `retrieval_hits`, aggregate `eval_runs` averages.

**Design**:
- Metrics → columns: `faithfulness, answer_relevancy, context_precision, context_recall, noise_sensitivity` on `eval_queries`; per-query latency/tokens/cost stored alongside.
- Each retrieved chunk → `retrieval_hits` (rank, score, method, was_relevant from RAGAS context utilisation).
- Run aggregates write `avg_*` columns + `total_latency_ms/total_tokens/total_cost_cents` on `eval_runs`.
- RAGAS judge model uses the configured LLM key; cost recorded stage=`evaluation`.

**Testing**:
- `Integration (mocked judge LLM returning fixed scores): run eval on 3 queries → 3 eval_queries rows, metrics persisted, eval_runs.avg_faithfulness = mean`
- `Integration: retrieval_hits rows link eval_query → chunk with rank/score`
- `Unit: provenance query (eval_query → retrieval_hits → chunks → documents) returns source filenames/pages`

#### 5.3 — Quality trend & trace viewer APIs

**What**: Endpoints powering the dashboard: quality trend across versions and full per-query trace.

**Design**:
- `GET /api/v1/pipelines/{slug}/eval/trend` → per-version avg metrics + cost/latency (the data-model trend query).
- `GET /api/v1/eval/{run_id}/queries/{qid}` → query, answer, retrieved chunks (with content + provenance), metrics, latency, tokens, cost.

**Testing**:
- `Integration: two eval runs on v1 and v2 → trend returns two ordered rows with avg metrics`
- `Integration: trace endpoint → full chunk content + page + RAGAS scores for one query`

---

## Phase 6: Visual Canvas & Bidirectional Code Export

### Purpose
Deliver the headline UX: a React Flow canvas to author pipelines visually, config panels driven by node JSON Schemas, a live trace viewer, and bidirectional export to idiomatic Python/TypeScript. This is what differentiates the product from code-only frameworks and from Haystack-locked deepset Studio.

### Tasks

#### 6.1 — Frontend app shell, auth & generated API client

**What**: React/Vite app with OAuth2/PKCE login, routing, and an OpenAPI-generated typed client.

**Design**: PKCE flow against `/auth/token`; token stored in memory + refresh; client generated from the FastAPI OpenAPI 3.1 spec. Pages: Dashboard, Collections, Pipeline Editor, Evaluation, Settings.

**Testing**:
- `Unit (Vitest): PKCE code_verifier/code_challenge generation matches RFC 7636`
- `E2E (Playwright, mocked API): login → dashboard renders workspaces`

#### 6.2 — React Flow canvas, node palette & edge validation

**What**: Drag-and-drop canvas with a node palette, connection handles, and client-side edge-type validation mirroring the backend.

**Design**: Custom node components per `node_type`; palette from `GET /nodes`; invalid connections rejected with inline messaging; canvas state serialises to the pipeline graph (`nodes`, `edges`, `canvas_json`). Auto-validate via `POST /pipelines/{slug}/validate` (dry-run).

**Testing**:
- `Unit: connecting retriever→chunker handle → rejected with reason`
- `E2E: drag loader, chunker, embedder, retriever, generator; connect; save → pipeline persists with 5 nodes`

#### 6.3 — Schema-driven config panels & trace viewer

**What**: Auto-generated node config forms from JSON Schema, plus a query playground showing the per-query trace.

**Design**: JSON-Schema-to-form renderer; playground calls `/query`, renders answer with `[n]` citations linking to retrieved chunks, a node-timing waterfall, and token/cost totals.

**Testing**:
- `Unit: retriever schema → form with dense_weight slider, top_k number, validation on bounds`
- `E2E: run a query in playground → answer, citations, and per-node latency waterfall render`

#### 6.4 — Bidirectional code export (Python & TypeScript)

**What**: Generate idiomatic LangChain/LlamaIndex/Haystack-style code from the normalized graph, with a visual↔code toggle.

**Design**:
- Jinja2 templates map node types → framework constructs (target framework selectable; LangChain default for the agnostic core). Output stored in `pipelines.export_code_python` / `export_code_typescript`.
- `GET /api/v1/pipelines/{slug}/export?lang=python&framework=langchain` returns runnable code.
- Reverse (code→graph) is parse-light for MVP: only round-trips code the generator itself produced (AST markers), enough to satisfy bidirectional toggle without a full parser.

**Testing**:
- `Unit: 5-node rag graph → Python export contains retriever, generator, and RRF fusion calls; imports resolve`
- `Unit: exported Python is syntactically valid (compile() succeeds)`
- `E2E: toggle canvas→code→canvas → graph unchanged (round-trip stable)`

---

## Phase 7: AI Advisor & Agentic RAG

### Purpose
Add the AI-native automation that the research identifies as the biggest untapped opportunity: an automated chunking-strategy advisor, query reformulation (HyDE/step-back), and an agentic RAG loop (query grading → retrieval → document relevance → reformulate). These turn weeks of manual tuning into automated recommendations.

### Tasks

#### 7.1 — Automated chunking-strategy benchmarker

**What**: Run multiple chunking strategies over a sample document set, evaluate each against a sample query set, and recommend the best.

**Design**:
- `POST /api/v1/collections/{id}/chunking-benchmark` body `{strategies[], sample_queries[]}` → eval run with `run_type='chunking_benchmark'`.
- For each strategy: build an ephemeral collection variant, embed, retrieve, score context_precision/recall via RAGAS; rank strategies by a weighted quality-minus-cost score.
- Returns a ranked recommendation with per-strategy metrics; advisor writes a summary the UI surfaces.

**Testing**:
- `Integration (mocked judge): benchmark fixed/recursive/sentence → ranked list with metrics; recommended = highest context_recall`
- `Unit: scoring function ranks strategy A>B given A higher recall at equal cost`

#### 7.2 — Query reformulation (HyDE & step-back)

**What**: `query_transformer` node implementations for HyDE and step-back prompting.

**Design**: HyDE generates a hypothetical answer, embeds it for dense retrieval; step-back generates a more general query. Configurable; recorded in trace as a transform step.

**Testing**:
- `Unit (mocked LLM): HyDE produces a hypothetical doc; its embedding is used as the dense query vector`
- `Integration: pipeline with step-back transform → trace shows original + reformulated query`

#### 7.3 — Agentic RAG loop

**What**: Query grading, document relevance scoring, conditional reformulation/web-fallback loop with a max-iteration guard.

**Design**: Router/evaluator nodes implement: grade query → retrieve → grade docs → if low relevance, reformulate and retry (≤ `max_iterations=3`) → generate. Uses `conditional`/`fallback` edges allowed by Phase 4 validation.

**Testing**:
- `Integration (mocked graders): low-relevance first pass → loop reformulates once → second pass passes → answer generated; trace shows 2 iterations`
- `Unit: iteration cap → loop stops at max_iterations, returns best-effort answer`

---

## Phase 8: MCP Export, Cost Profiler & Multimodal Ingestion

### Purpose
Round out the v1.1 differentiators: deploy any pipeline as an MCP tool server, expose a per-query cost/latency profiler, and add multimodal (table + image caption) ingestion. These make the product agent-ecosystem-ready and enterprise-credible.

### Tasks

#### 8.1 — MCP server export

**What**: Export a deployed pipeline as an MCP server (Resources = collections, Tools = `query`, Prompts = templates).

**Design**:
- `pipelines.mcp_export_json` config; runtime `mcpserver/` wraps the executor using the Python `mcp` SDK (stdio + HTTP transports).
- `query` tool input `{query, top_k?}`; collection exposed as resource URI `rag://{workspace}/{collection}`.
- `POST /api/v1/pipelines/{slug}/mcp/start` launches the server process; aligns with MCP 2025-11 spec.

**Testing**:
- `Integration (MCP test client): list_tools → "query"; call_tool query → answer text`
- `Integration: list_resources → collection resource URI present`

#### 8.2 — Cost & latency profiler

**What**: Per-query and aggregated cost/latency breakdown across stages, written to `cost_records` and exposed via API.

**Design**: Executor already records per-node tokens/cost; profiler aggregates into `cost_records` (stage = embedding/retrieval/reranking/generation/evaluation) daily/monthly. `GET /api/v1/cost?period=month` returns the data-model cost-per-stage query.

**Testing**:
- `Integration: run queries → cost_records rows per stage; monthly aggregate matches sum of per-query costs`
- `Unit: per-query trace cost_cents = Σ stage costs`

#### 8.3 — Multimodal ingestion (tables & image captions)

**What**: Extend the PDF parser to extract images and caption them with a vision model; store as `chunk_type='image_caption'`.

**Design**: Vision model (OpenAI-compatible vision endpoint) captions extracted images; table blocks already captured (2.2) embedded as `chunk_type='table'`. Captions/tables retrievable like text.

**Testing**:
- `Integration (mocked vision): PDF with an image → image_caption chunk created and retrievable`
- `Fixture: PDF with a table → table chunk retrievable and rendered in trace`

---

## Phase 9: Vector-Store Adapters, Hardening & Deployment

### Purpose
Make the platform production- and standards-ready: pluggable vector stores beyond pgvector, security hardening (OWASP LLM Top 10, AES-256 at rest, GDPR erasure), and full container/K8s deployment with the auto-generated OpenAPI surface verified.

### Tasks

#### 9.1 — Vector-store adapters (Qdrant, Pinecone, Weaviate, Chroma)

**What**: Implement the `VectorStore` protocol for external stores; collections select a backend.

**Design**: `VectorStore.upsert/query/delete(namespace, ...)`; namespace = workspace namespace for multi-tenant isolation (Pinecone namespaces, Qdrant payload filter, Weaviate tenants). Dense retrieval delegates to the configured store; sparse stays in Postgres (or store-native BM25 where available).

**Testing**:
- `Integration (testcontainers Qdrant): upsert + query → top-k by cosine matches pgvector reference within tolerance`
- `Integration: namespace isolation — query in namespace A never returns namespace B vectors`
- `Unit (mocked Pinecone): upsert batches respect store limits`

#### 9.2 — Security hardening & GDPR erasure

**What**: OWASP LLM Top 10 controls, AES-256 encryption of sensitive fields, and a verified right-to-erasure flow.

**Design**: Prompt-injection mitigations (context delimiting, output constraint, optional guardrail node); secrets/PII columns encrypted with `data_at_rest_key` (AES-256-GCM); `DELETE /api/v1/documents/{id}` CASCADE-removes chunks + vectors (including external store deletes) and records an audit entry; rate limiting on `/query` and `/auth/token`.

**Testing**:
- `Integration: delete document → chunks gone from Postgres AND external vector store; audit_log records deletion`
- `Unit: injected prompt in a document chunk does not override system instruction (mocked LLM asserts system prompt precedence in messages)`
- `Integration: >N requests/min to /query → 429 problem+json`

#### 9.3 — Deployment, OpenAPI verification & docs

**What**: Production Docker/K8s deployment, OpenAPI 3.1 spec verification, and operator documentation.

**Design**: Multi-stage Dockerfiles; `docker-compose.prod.yml`; optional Helm chart; `GET /api/v1/openapi.json` is the canonical spec used by the generated frontend client and SDK; CI validates the spec (RFC 9110 method/status conformance) and runs the full test suite.

**Testing**:
- `Integration: GET /openapi.json → valid OpenAPI 3.1; every route present with request/response schemas`
- `E2E: docker compose -f docker-compose.prod.yml up → ingest → query → eval smoke test passes`
- `CI: spectral/openapi lint passes; all unit+integration suites green`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Tenancy            ─── required by everything
    │
Phase 2: Ingestion & Chunking            ─── requires Phase 1
    │
Phase 3: Embeddings & Hybrid Retrieval   ─── requires Phase 2
    │
Phase 4: Graph Runtime & Query API       ─── requires Phase 3
    ├── Phase 5: Evaluation (RAGAS)       ─── requires Phase 4
    └── Phase 6: Visual Canvas & Export   ─── requires Phase 4 (can parallel with Phase 5)
         │
Phase 7: AI Advisor & Agentic RAG        ─── requires Phase 5 (benchmarker) + Phase 4
    │
Phase 8: MCP, Cost Profiler, Multimodal  ─── 8.1 requires Phase 4; 8.2 requires Phase 4;
    │                                          8.3 requires Phase 2/3 — all three parallelisable
Phase 9: Adapters, Hardening, Deployment ─── requires Phase 4 (9.1), Phase 2/4 (9.2), all (9.3)
```

Parallelism:
- Phase 5 (Evaluation) and Phase 6 (Canvas) can be built concurrently once Phase 4 lands.
- Within Phase 8, tasks 8.1 / 8.2 / 8.3 are independent.
- Phase 9.1 (vector adapters) can begin as soon as Phase 3's `VectorStore` protocol exists.

MVP boundary: **Phases 1–6** deliver the stated MVP (ingestion, hybrid retrieval, visual canvas + code export, RAGAS evaluation, REST API + OpenAPI, per-query trace). **Phases 7–8** deliver the v1.1 should-haves; **Phase 9** delivers production hardening and the backlog adapters.

---

## Definition of Done (per phase)

A phase is complete only when:

1. All tasks implemented and merged.
2. All unit and integration tests pass (`pytest`, `vitest`); E2E tests for the phase pass (`playwright`).
3. Linting/formatting passes: `ruff`, `black --check`, `eslint`, `prettier --check`.
4. Type checking passes: `mypy` (backend), `tsc --noEmit` (frontend).
5. `docker compose build` succeeds for all changed services.
6. The phase's headline capability works end-to-end against the fixture corpus.
7. New configuration options documented in `.env.example` and README.
8. New/changed API endpoints appear correctly in `GET /api/v1/openapi.json` (OpenAPI 3.1) with request/response schemas and RFC 7807 error responses.
9. Database changes ship as a reversible Alembic migration; `upgrade head` and `downgrade -1` both succeed on a clean database.
10. Tenant scoping verified: no endpoint added in the phase can read or mutate data outside the caller's `org_id` / workspace.
```
