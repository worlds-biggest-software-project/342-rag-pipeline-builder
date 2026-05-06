# Standards & API Reference

> Project: RAG Pipeline Builder · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 25010:2023 — Systems and software Quality Requirements and Evaluation (SQuaRE)**
- URL: https://www.iso.org/standard/78176.html
- Relevance: Defines quality characteristics (reliability, maintainability, performance efficiency, security) applicable when specifying and measuring RAG pipeline quality. Useful for framing non-functional requirements and evaluation criteria for a pipeline builder product.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- Relevance: Enterprise buyers require RAG systems that process proprietary documents to comply with ISO 27001 controls covering data classification, access control, and audit logging. A RAG pipeline builder that targets enterprise deployments should document how it supports ISO 27001 compliance, particularly for document storage and retrieval access control.

**ISO/IEC 42001:2023 — Artificial Intelligence Management System**
- URL: https://www.iso.org/standard/81230.html
- Relevance: The first international standard specifically for AI management systems. Covers risk management, transparency, and accountability for AI applications. RAG systems surfacing potentially sensitive enterprise data fall within its scope, particularly around output accuracy and context faithfulness.

**ISO 8601 — Date and Time Formats**
- URL: https://www.iso.org/standard/70907.html
- Relevance: Relevant for timestamping ingestion events, document versions, and evaluation runs within a RAG pipeline. Using ISO 8601 ensures interoperability across logging and observability integrations.

---

### W3C & IETF Standards

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://www.rfc-editor.org/rfc/rfc7231
- Relevance: Foundational standard for the REST APIs that RAG pipeline builders expose for ingestion, querying, and evaluation endpoints. Compliance ensures correct use of HTTP methods, status codes, and content negotiation.

**RFC 9110 — HTTP Semantics (supersedes RFC 7231)**
- URL: https://www.rfc-editor.org/rfc/rfc9110
- Relevance: The authoritative current HTTP semantics standard. All REST API endpoints in a pipeline builder should conform to RFC 9110 for method safety, idempotency, and status code selection.

**RFC 8288 — Web Linking**
- URL: https://www.rfc-editor.org/rfc/rfc8288
- Relevance: Defines the `Link` header for expressing relationships between resources, applicable when RAG pipeline APIs return paginated results or link document resources to their source collections.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://www.rfc-editor.org/rfc/rfc6749
- Relevance: The standard for delegated access control. A RAG pipeline builder exposing REST APIs should use OAuth 2.0 for authenticating downstream consumers of pipeline endpoints, particularly for multi-tenant deployments where different users may access different document namespaces.

**RFC 7519 — JSON Web Token (JWT)**
- URL: https://www.rfc-editor.org/rfc/rfc7519
- Relevance: JWT is the standard token format used with OAuth 2.0 and OpenID Connect. RAG pipeline builders that enforce per-user document access scoping typically propagate user identity through JWTs from the authentication layer to the retrieval layer.

**RFC 7807 — Problem Details for HTTP APIs**
- URL: https://www.rfc-editor.org/rfc/rfc7807
- Relevance: Standardises JSON error response structure for REST APIs. Using RFC 7807 `application/problem+json` responses makes RAG pipeline API errors machine-readable and consistent across all endpoints.

**W3C PROV-DM — Provenance Data Model**
- URL: https://www.w3.org/TR/prov-dm/
- Relevance: Defines concepts for describing the provenance of data (who created it, when, from what source). Applicable to RAG pipelines that need to track the provenance chain from source document to retrieved chunk to generated answer, supporting audit and explainability requirements.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- Relevance: The dominant standard for describing REST APIs. RAG pipeline builder APIs (ingest, query, evaluate, manage pipelines) should be described using OpenAPI 3.1 to enable automatic SDK generation, interactive documentation, and integration testing. Both Haystack (via Hayhooks) and LangChain (via LangServe) already generate OpenAPI specs for deployed pipelines.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/draft/2020-12
- Relevance: Used to validate request and response payloads for pipeline API endpoints. JSON Schema is the validation vocabulary used within OpenAPI 3.1. Also relevant for defining the schema of chunked document metadata, embedding vectors, and evaluation results exchanged between pipeline stages.

**Protocol Buffers (protobuf) / gRPC**
- URL: https://protobuf.dev/; https://grpc.io/docs/
- Relevance: Several vector databases (Qdrant, Weaviate) expose gRPC endpoints alongside REST for high-throughput embedding ingestion and vector search. A pipeline builder that integrates with these stores at scale should understand protobuf-defined interfaces. NVIDIA NIM microservices also expose gRPC endpoints.

**OpenAI API Specification (de facto standard)**
- URL: https://platform.openai.com/docs/api-reference
- Relevance: The OpenAI chat completions and embeddings API has become a de facto interface standard adopted by Ollama, NVIDIA NIM, and many self-hosted models. A RAG pipeline builder should expose or target OpenAI-compatible endpoints to maximise provider portability.

**LangChain Expression Language (LCEL)**
- URL: https://python.langchain.com/docs/expression_language/
- Relevance: A widely adopted de facto composition standard for LLM pipelines. LCEL's pipe (`|`) operator pattern and Runnable interface are influential across multiple frameworks and tools. Pipeline builders targeting LangChain users must be LCEL-compatible.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) + PKCE (RFC 7636)**
- URL: https://www.rfc-editor.org/rfc/rfc7636
- Relevance: OAuth 2.0 with PKCE (Proof Key for Code Exchange) is the recommended flow for securing pipeline API access from SPA or CLI clients without exposing client secrets. Enterprise RAG deployments must propagate the authenticated user's identity to the retrieval layer for access-scoped query execution.

**OpenID Connect 1.0**
- URL: https://openid.net/connect/
- Relevance: Identity layer on top of OAuth 2.0; used by enterprise RAG deployments integrated with corporate IdPs (Okta, Azure AD, Google Workspace). Enables user identity propagation through to document-level access control in the retrieval stage.

**OWASP LLM Top 10 (2025 edition)**
- URL: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Relevance: OWASP's LLM-specific risk framework covers prompt injection, insecure output handling, sensitive information disclosure, and supply chain vulnerabilities — all directly relevant to RAG pipelines that ingest proprietary documents and expose LLM-generated answers to users. Security review of a RAG pipeline builder should map controls to the OWASP LLM Top 10.

**NIST AI RMF (AI Risk Management Framework)**
- URL: https://www.nist.gov/system/files/documents/2023/01/26/AI RMF 1.0.pdf
- Relevance: NIST's voluntary framework for identifying and managing AI risks. Applicable when enterprise buyers need to assess a RAG pipeline builder against US federal agency risk standards. Covers trustworthiness dimensions: validity, reliability, explainability, accountability, and privacy.

**GDPR (Regulation EU 2016/679)**
- URL: https://gdpr.eu/
- Relevance: RAG pipelines that ingest and index personal data about EU data subjects are subject to GDPR. Key implications: the right to erasure requires that individual documents (and their derived embeddings) can be deleted from the vector store; data residency requirements may constrain vector store hosting options.

**AES-256 Encryption (FIPS 197)**
- URL: https://csrc.nist.gov/publications/detail/fips/197/final
- Relevance: The standard encryption algorithm required for data at rest in SOC 2 Type II and NIST-aligned deployments. Vector databases storing proprietary document embeddings should encrypt data at rest using AES-256.

---

### MCP Server Specifications

**Model Context Protocol (MCP) — November 2025 Specification**
- URL: https://modelcontextprotocol.io/specification/2025-11-25
- Relevance: MCP is Anthropic's open protocol enabling LLM applications to connect to external data sources and tools through a standardised interface. RAG via MCP resources is one of MCP's primary use cases: exposing a document store or vector index as addressable MCP resources that an agent can retrieve on demand. MCP's three primitives (Resources, Tools, Prompts) directly map to the three stages of a RAG pipeline (document context, retrieval function, query templates). Langflow already exports flows as MCP servers; a RAG pipeline builder that supports MCP server export would be compatible with any MCP-compliant agent host.

**MCP SDKs**
- Python SDK: https://github.com/modelcontextprotocol/python-sdk
- TypeScript SDK: https://github.com/modelcontextprotocol/typescript-sdk
- Relevance: Official SDKs for building MCP servers in Python and TypeScript. A pipeline builder that wants to export pipelines as MCP tool servers should implement the server-side interface using these SDKs.

---

## Similar Products — Developer Documentation & APIs

### LlamaIndex

- **Description:** Leading open-source RAG orchestration framework. Provides document loaders, chunkers, indexers, retrievers, and query engines. LlamaCloud offers a managed hosted service.
- **API Documentation:** https://developers.llamaindex.ai/python/framework/
- **SDKs/Libraries:**
  - Python: `pip install llama-index`
  - TypeScript: `npm install llamaindex`
  - LlamaCloud Python SDK: `pip install llama-cloud>=2.1`
- **Developer Guide:** https://developers.llamaindex.ai/python/framework/getting_started/starter_example/
- **Standards:** Python library API; LlamaCloud REST API follows OpenAPI patterns
- **Authentication:** LlamaCloud uses API keys (`LLAMA_CLOUD_API_KEY`); OSS requires no authentication

---

### LangChain + LangSmith

- **Description:** Broad LLM orchestration framework with LCEL composition, 50+ vector store integrations, and LangSmith for production observability and evaluation.
- **API Documentation:** https://docs.langchain.com; https://docs.langchain.com/langsmith/observability
- **SDKs/Libraries:**
  - Python: `pip install langchain langchain-core langchain-community`
  - JavaScript/TypeScript: `npm install @langchain/core`
  - LangSmith SDK: `pip install langsmith`
- **Developer Guide:** https://docs.langchain.com/oss/python/langchain/rag
- **Standards:** LCEL Runnable interface; LangServe generates OpenAPI 3.1 specs; LangSmith REST API
- **Authentication:** LangSmith uses API keys (`LANGCHAIN_API_KEY`); OAuth 2.0 for enterprise accounts

---

### Haystack (deepset)

- **Description:** Modular production-oriented RAG and agent pipeline framework. Pipelines are serialisable directed graphs; Hayhooks deploys them as REST APIs.
- **API Documentation:** https://docs.haystack.deepset.ai/reference/
- **SDKs/Libraries:**
  - Python: `pip install haystack-ai`
  - Hayhooks (REST deployment): `pip install hayhooks`
- **Developer Guide:** https://docs.haystack.deepset.ai/docs/intro; https://docs.haystack.deepset.ai/docs/hayhooks
- **Standards:** REST/JSON via Hayhooks; auto-generates OpenAPI 3.1 specs; YAML pipeline serialisation format
- **Authentication:** API key via HTTP header for Hayhooks endpoints; deepset Cloud uses OAuth 2.0

---

### Flowise

- **Description:** Open-source visual LangChain/LangGraph builder with Node.js runtime. Each flow is deployable as a REST API endpoint.
- **API Documentation:** https://docs.flowiseai.com/api-reference
- **SDKs/Libraries:**
  - Self-hosted: Docker (`docker run -d -p 3000:3000 flowiseai/flowise`)
  - REST API: bearer token per flow endpoint
- **Developer Guide:** https://docs.flowiseai.com/
- **Standards:** REST/JSON; OpenAPI-compatible endpoint structure; bearer token authentication
- **Authentication:** Bearer token per flow; admin API key for management endpoints

---

### Langflow

- **Description:** Open-source Python-based visual LangChain/LangGraph builder. Flows export as REST API, OpenAI-compatible chat endpoint, or MCP server.
- **API Documentation:** https://docs.langflow.org/api-flows
- **SDKs/Libraries:**
  - Python: `pip install langflow`
  - REST API for all flow management and execution
- **Developer Guide:** https://docs.langflow.org/
- **Standards:** REST/JSON; OpenAI chat completions-compatible endpoint; MCP server protocol; OpenAPI spec available
- **Authentication:** API key; OAuth 2.0 in DataStax hosted version

---

### Dify

- **Description:** Full-stack open-source agentic workflow and RAG platform. Exposes a REST API for knowledge base management, application queries, and workflow execution.
- **API Documentation:** https://docs.dify.ai/api-reference
- **SDKs/Libraries:**
  - Python SDK: `pip install dify-client`
  - JavaScript SDK: `npm install @dify-ai/client`
  - Docker Compose self-hosted deployment
- **Developer Guide:** https://docs.dify.ai/
- **Standards:** REST/JSON; OpenAPI specification available; Knowledge Pipeline plugin SDK for custom connectors
- **Authentication:** API key per application; OAuth 2.0 for workspace user management

---

### Pinecone

- **Description:** Fully managed serverless vector database optimised for RAG retrieval. Provides dense and sparse vector search with namespace-based multi-tenancy.
- **API Documentation:** https://docs.pinecone.io/reference/api/
- **SDKs/Libraries:**
  - Python: `pip install pinecone-client`
  - JavaScript/TypeScript: `npm install @pinecone-database/pinecone`
  - Go, Java SDKs available
- **Developer Guide:** https://docs.pinecone.io/guides/get-started/overview
- **Standards:** REST/JSON; OpenAPI 3.0 spec; gRPC available for high-throughput ingestion
- **Authentication:** API key (`PINECONE_API_KEY`); project-scoped keys for multi-tenant isolation

---

### Weaviate

- **Description:** Open-source vector database with native hybrid search (BM25 + vector), GraphQL query interface, and built-in multi-tenancy and RBAC.
- **API Documentation:** https://docs.weaviate.io/weaviate
- **SDKs/Libraries:**
  - Python: `pip install weaviate-client`
  - TypeScript: `npm install weaviate-client`
  - Go, Java SDKs available
- **Developer Guide:** https://docs.weaviate.io/weaviate/quickstart
- **Standards:** REST/JSON and GraphQL APIs; gRPC for performance-critical paths; OpenAPI 3.0 spec
- **Authentication:** API key; OAuth 2.0 / OIDC for enterprise; RBAC on collection and object level

---

### Qdrant

- **Description:** High-performance open-source vector database with REST and gRPC APIs. Fastest p95 latency among benchmarked vector databases (20ms at 15,000 QPS). Single-binary deployment.
- **API Documentation:** https://qdrant.tech/documentation/
- **SDKs/Libraries:**
  - Python: `pip install qdrant-client`
  - JavaScript/TypeScript: `npm install @qdrant/js-client-rest`
  - Rust, Go, Java SDKs available
- **Developer Guide:** https://qdrant.tech/documentation/quickstart/
- **Standards:** REST/JSON (OpenAPI spec); gRPC (protobuf-defined); collections, points, and payload filtering API
- **Authentication:** API key; JWT for multi-tenant deployments

---

### NVIDIA NeMo Retriever / RAG Blueprint

- **Description:** GPU-accelerated NIM microservices for text embedding, reranking, OCR, and table/chart extraction from PDFs. OpenAI-compatible API surface.
- **API Documentation:** https://docs.nvidia.com/nemo/retriever/latest/; https://docs.nvidia.com/nim/index.html
- **SDKs/Libraries:**
  - NIM Docker containers (GPU-accelerated)
  - Python integration via OpenAI-compatible client: `pip install openai`
  - RAG Blueprint GitHub: https://github.com/NVIDIA-AI-Blueprints/rag
- **Developer Guide:** https://build.nvidia.com/nvidia/build-an-enterprise-rag-pipeline
- **Standards:** OpenAI-compatible REST/JSON API; OpenAPI spec for RAG server; Triton Inference Server gRPC
- **Authentication:** NVIDIA NGC API key for NIM image pull and API access

---

### RAGAS

- **Description:** Open-source evaluation framework for RAG pipelines. Provides LLM-as-judge metrics including faithfulness, answer relevancy, context precision, context recall, and noise sensitivity.
- **API Documentation:** https://docs.ragas.io/en/stable/
- **SDKs/Libraries:**
  - Python: `pip install ragas`
- **Developer Guide:** https://docs.ragas.io/en/stable/getstarted/
- **Standards:** Python library API; LangChain and LlamaIndex native integration; outputs to pandas DataFrames and LangSmith datasets
- **Authentication:** Uses the caller's LLM API key for judge model invocations (OpenAI, Anthropic, etc.)

---

## Notes

**MTEB and BEIR as Evaluation Reference Points**

The Massive Text Embedding Benchmark (MTEB) is the authoritative benchmark for comparing embedding models used in the retrieval stage of RAG pipelines. It covers 56+ tasks with retrieval-specific scoring using nDCG@10. The BEIR (Benchmarking Information Retrieval) suite (18 datasets, zero-shot evaluation) is now incorporated within MTEB and remains the standard for measuring cross-domain retrieval generalisation. A RAG pipeline builder that surfaces embedding model selection should reference MTEB retrieval scores to guide users. The MTEB leaderboard is maintained at https://huggingface.co/spaces/mteb/leaderboard.

**Emerging: Attestation-Based OAuth 2.0 (IETF Draft, March 2026)**

An IETF draft from early 2026 introduces attestation-based client authentication for OAuth 2.0, enabling clients to prove authenticity without exposing secrets to the authorisation server. This is directly relevant to RAG pipeline builders that need to propagate user identity from the query client through to the retrieval layer in enterprise deployments. Implementors should monitor this draft as it progresses toward RFC status.

**MCP Roadmap (2026)**

The MCP 2026 roadmap prioritises three areas: tighter enterprise authorisation patterns (per-tool scopes, IdP integration), richer resource semantics (typed schemas, streaming, partial reads), and content provenance signals. All three areas have direct relevance to RAG pipeline builders: typed document resources, streaming retrieved content, and provenance chains from source document to retrieved chunk are natural uses of forthcoming MCP capabilities.

**Hybrid Retrieval as Emerging De Facto Pattern**

By 2026, hybrid retrieval combining BM25 and dense embeddings with reciprocal rank fusion has become the expected production pattern. Dense retrieval outperforms BM25 by 15–25% on BEIR datasets; hybrid adds a further 2–5% gain on out-of-domain queries. A RAG pipeline builder should implement hybrid retrieval as the default retrieval strategy, not an advanced option.
