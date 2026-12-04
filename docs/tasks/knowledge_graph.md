# Task: Knowledge Graph Search (GraphRAG) at Ingestion and Retrieval

## Status: proposed (2026-12-04, revised the same day)

Nothing is built yet. §1 is the tech-stack decision and needs sign-off before work starts.
§2–§8 are the design. §9 lists the open questions.

**Depends on `docs/tasks/ragas_evaluation.md`.** The graph is evaluated with that suite, on
the **same test source, `tests/eval/test_data/consumer_law.pdf`**, and the same reviewed
test set (§7.3). Build the Ragas suite and take its baseline **before** step 2 of the
delivery plan (§8). Otherwise the graph's effect can't be measured.

## Goal

Build a **knowledge graph** of the corpus while a document is ingested, and use it as a
**fourth retrieval source** next to vector, BM25 and exact-article search. The graph has to
answer the questions the current retriever can't:

- **Multi-hop questions.** «Потребитель потребовал заменить некачественный товар, а продавец
  затянул замену. Какую неустойку он заплатит?». The right to a replacement is in ст. 18, the
  deadline in ст. 21 and the penalty in ст. 23 («за нарушение предусмотренных статьями 20, 21
  и 22 настоящего Закона сроков…»). Vector search finds one or two of the three at best.
  Across acts it's the same: a duty in Постановление № 719 and its fine in КоАП ст. 21.4.
- **Reference chasing.** «в порядке, установленном статьёй 18 настоящего Закона»: the answer
  is in the article that is referenced, which often shares no words with the question.
- **Entity questions.** «Какие обязанности у продавца перед потребителем?» The answer is
  spread over many articles. Vector top-k returns three of them, while the graph has an edge
  from `Продавец` to every one.

Legal text is a hierarchy of articles that cite each other, inside one act (the consumer law
is dense with «статьями 20, 21 и 22 настоящего Закона») and across acts (`docs/vu_list.md`:
53-ФЗ → Постановление № 719 → Приказ № 700, КоАП гл. 21). That makes it a very good fit for
a graph, and much of the graph can be built **without an LLM**. The design is generic for
Russian legal acts. It isn't tied to one corpus.

**Success criterion** (measured on `consumer_law.pdf` with the Ragas suite, §7.3): on the
test set's `multi`-hop rows, Context Recall and Context Entities Recall improve with
`GRAPH_RETRIEVAL_ENABLED=true` by more than noise (paired bootstrap), and no metric regresses
on the `single`-hop rows.

---

## 1. Tech stack decision

### 1.1. Summary

| Concern | Choice | Version (2026-12) |
|---|---|---|
| Building the graph (Python library) | **`neo4j-graphrag`**. We use its components (schema, LLM entity/relation extractor, pruning, entity resolution, writer) on **our own chunks**. We don't use its loader or splitter | 1.24.0 (2026-11-10), Python 3.10–3.14 |
| Graph database | **Neo4j Community Edition**, one new `neo4j` Compose service | 2026.10.x (calendar versioning) |
| Python driver | `neo4j` (official, has `AsyncGraphDatabase`) | latest 6.x |
| Extraction LLM | Through our existing providers: **Ollama** (`gpt-oss:20b`, default) or **OpenRouter** (via `neo4j-graphrag`'s `OpenAILLM(base_url=…)`) | — |
| Structural + citation layer | **No library**: deterministic code over our `nodes` table and ltree paths | — |

**Principle: PostgreSQL stays the source of truth. Neo4j is a derived, rebuildable index**,
like the BM25 index. Every graph node carries the PostgreSQL UUID it came from. Passage text,
version state (`is_latest`, `deleted_at`, duplicates) and the `latest_only` filter stay in
PostgreSQL. The graph can be dropped and rebuilt from PostgreSQL at any time
(`rebuild_graph` CLI, §3.6).

### 1.2. Why `neo4j-graphrag` for building the graph

Candidates reviewed: Microsoft GraphRAG, LightRAG, LlamaIndex `PropertyGraphIndex`,
`neo4j-graphrag`, Graphiti, LangChain `LLMGraphTransformer`, and our own code on pydantic-ai.

| Library | What it is | Fit for RAG-VU |
|---|---|---|
| **`neo4j-graphrag`** (Neo4j, official) | A component-based KG builder: `GraphSchema` (node types, relationship types, allowed **patterns**), `LLMEntityRelationExtractor`, graph pruning against the schema, entity resolvers, `KGWriter` interface, plus a lexical graph (Document → Chunk) | ✅ **Chosen.** Components can be called one by one from our own stage job, so it fits hexagonal adapters. Parsing, chunking and embedding stay with us. A strict schema with patterns is the best defence against noisy graphs (§2.3). Async. Ollama, OpenAI-compatible, Anthropic and other LLM extras. Actively released (1.24 in Nov 2026) |
| LightRAG (HKUDS) | A full GraphRAG framework with its own chunking, storage tables, LLM calls and query modes (`local`/`global`/`hybrid`/`mix`). Can store everything in PostgreSQL (graph through Apache AGE) | ❌ It replaces our pipeline instead of plugging into it: a second chunk store, second embeddings, its own query flow and Langfuse tracing instead of Phoenix. It knows nothing of our versioning (`is_latest`, clusters), and entity descriptions merge across versions. **Useful as an offline quality baseline** in the Ragas suite (§7.3) |
| Microsoft GraphRAG | Batch indexing with community detection (Leiden) and community summaries; strong at "global" questions about the whole corpus | ❌ Heavy and expensive to index (most tokens go to extraction and summaries), batch-oriented, parquet output, hard to update incrementally. Our questions are local/multi-hop, not "summarise the corpus". Community summaries are an optional later phase (§5.4) |
| LlamaIndex `PropertyGraphIndex` | `SchemaLLMPathExtractor` + many graph stores | ⚠️ Works, but pulls in the LlamaIndex ecosystem (its own Document/Node/LLM abstractions next to ours) for one component |
| Graphiti (Zep) | Temporal knowledge graph for **agent memory**: bi-temporal edges, episode-based incremental updates | ❌ Made for chat episodes, not bulk documents. It makes several LLM calls per episode, which our free/local models can't afford. Its temporal edges are tempting for law redactions, but our versioning already models them (§2.4) |
| LangChain `LLMGraphTransformer` | A prompt over a chunk that returns nodes and relationships | ❌ In `langchain-experimental`, with no entity resolution or pruning, and brings in LangChain |
| Own pydantic-ai extractor | Structured output against our own Pydantic schema | ⚠️ A valid fallback (the repo already has the pydantic-ai skill). But we would rewrite schema pruning, entity resolution and batching that `neo4j-graphrag` already has |

### 1.3. Why Neo4j as the graph database

Candidates reviewed: Neo4j, PostgreSQL + Apache AGE, plain relational tables in PostgreSQL,
FalkorDB, Memgraph, Kuzu / LadybugDB.

| Database | Pros | Cons for RAG-VU |
|---|---|---|
| **Neo4j Community** | The industry standard. **Every** library above supports it, so we aren't locked into `neo4j-graphrag`. Native vector index and full-text index with a **Russian analyzer** (needed for entity linking, §5.1). Cypher with variable-length paths. Graph Data Science (Leiden, PageRank) if we need communities. Neo4j Browser/Bloom to **inspect the extracted graph**, which matters a lot while the ontology is tuned | ✅ **Chosen.** Cost: one more container (JVM, ~1–2 GB RAM). Writes are outside the PostgreSQL transaction, which is handled by keeping the graph derived and idempotent (§3.4). Community Edition is GPLv3, with no online backup and only one user database. That's fine, because the graph is rebuildable, and tests and eval get their own container (§6) |
| PostgreSQL + Apache AGE | The same database, so graph writes are atomic with the inbox/outbox, it joins directly with `documents.is_latest`, and there's one backup | ❌ **Runner-up.** No KG library except LightRAG supports AGE, so every writer and query is hand-written Cypher-in-SQL with `agtype` parsing over asyncpg (`LOAD 'age'` and a `search_path` on every connection). Releases come per PostgreSQL major and lag behind: for PG17 we'd use 1.6/1.7, and `MERGE … ON CREATE SET` only arrives in 1.8.0, which is out for PG18 only. The project has ~236 open issues, no graph algorithms, and no visual explorer. It would also be one more source build in `Dockerfile.postgres`, next to `pg_textsearch` |
| Plain relational tables (`kg_entities`, `kg_relations`, `kg_mentions`) + recursive CTEs | The simplest option: Alembic, SQLAlchemy, fully transactional. 1–2 hop expansion is cheap at our size | ⚠️ Not a graph database, and no ecosystem. **This is the fallback if we decide against a new service.** The design in §2–§5 maps onto it 1:1, because every graph node already carries its PostgreSQL id |
| FalkorDB | Very fast (Redis module, sparse matrices), GraphRAG-SDK | ❌ SSPL license, a smaller ecosystem, and it would replace or sit next to our Redis, which is only the Celery transport. Speed isn't our bottleneck (LLM extraction is) |
| Memgraph | In-memory, Cypher-compatible, MAGE algorithms | ❌ BSL license, RAM-bound, and a smaller GraphRAG ecosystem than Neo4j |
| Kuzu / LadybugDB | Embedded, fast | ❌ Kuzu was **archived on 2025-10-10** (last release 0.11.3). The LadybugDB fork is active but young. Embedded also doesn't suit our multi-container workers |
| PostgreSQL 19 SQL/PGQ | Would be native graph queries in PostgreSQL | ❌ **Reverted from PG19 on 2026-09-07**. PG20 (Sep 2027) at the earliest. Revisit then together with the relational fallback |

**Scale check.** About 10 acts and a few thousand nodes give roughly 10⁴–10⁵ graph nodes and
edges. Any option handles that. The choice is about ecosystem, schema tooling and
inspectability, not throughput.

---

## 2. Graph model

Three layers. Layers A and B are **deterministic** (no LLM, cheap, exact) and give most of
the value for legal text. Layer C uses the LLM.

### 2.1. Layer A: lexical / structural (from `nodes`, no LLM)

```
(:LegalAct {key, identifier, title})                    -- one per cluster / act identity
  -[:HAS_VERSION]-> (:Document {id, cluster_id, version, redaction, file_name})
(:Document) -[:HAS_NODE]-> (:Section|:Article|:ArticlePart|:Preamble {id, node_type, number, path, title})
(:Article)  -[:PART_OF]->  (:Section)                    -- from the ltree `path`
(:ArticlePart) -[:PART_OF]-> (:Article)
(:Chunk {id, position}) -[:FROM_NODE]-> (node)
(:Chunk) -[:NEXT]-> (:Chunk)
```

- Every `id` is the PostgreSQL UUID (`documents.id`, `nodes.id`, `chunks.id`). The graph
  stores **no passage text**, only ids, numbers and titles. Text is always loaded from
  PostgreSQL, so `latest_only` and soft-delete filtering keep one implementation.
- `LegalAct.key` is `law_identifier()` (`app/domain/versioning/law_identifier.py`) when the
  document has one. Otherwise it is the `cluster_id`. Versions of one act hang under one
  `LegalAct`.
- Node labels come from `NodeType` (`app/domain/documents/node_type.py`). `CONTENTS`,
  `HEADER`, `FOOTER` and `IMAGE` nodes are not written.

### 2.2. Layer B: citations (regex over node text, no LLM)

```
(:Article|:ArticlePart) -[:REFERS_TO {raw, kind}]-> (:Article|:ArticlePart|:LegalAct)
```

A new pure-domain module `app/domain/graph/citation_parser.py` finds references such as:

- internal: «статьёй 8 настоящего Федерального закона», «пунктом 3 статьи 10», «частью 2
  настоящей статьи»;
- external with an identifier: «Федеральным законом от 28.03.1998 № 53-ФЗ», «статьёй 21.4
  Кодекса Российской Федерации об административных правонарушениях», «КоАП РФ»;
- by-law references: «Положением о воинском учёте, утверждённым постановлением Правительства
  РФ от 27.11.2006 № 719».

Resolution:

- An internal reference resolves to the node with that number in the **same document**.
- An external reference resolves to a `LegalAct` by identifier, using the same normalisation
  as `law_identifier`. A short-name alias table (`КоАП РФ` → `30.12.2001 N 195-ФЗ`, …) lives
  in `app/domain/graph/act_aliases.py`.
- When the cited act isn't ingested yet, create a **placeholder** `(:LegalAct {identifier,
  placeholder: true})`. It is completed when that act arrives, because both sides `MERGE` on
  `LegalAct.key`. Article-level targets inside a placeholder act are kept as
  `{article: "21.4"}` on the edge and re-resolved by the `rebuild_graph` CLI.

### 2.3. Layer C: semantic entities (LLM, strict schema)

A fixed **generic legal** schema: the types are concepts every Russian act has (who, which
duty or right, what deadline, which penalty), so the same schema works on the evaluation
source (`consumer_law.pdf`) and on the military-registration acts. Open-ended extraction
produces noisy graphs, so `GraphSchema` is given **patterns** and
`additional_node_types=False`, `additional_relationship_types=False`,
`additional_patterns=False`.

| Node type | Examples: consumer law (evaluation) | Examples: воинский учёт |
|---|---|---|
| `Authority` | Роспотребнадзор, суд, орган местного самоуправления | военный комиссариат, Минобороны |
| `Subject` | потребитель, продавец, изготовитель, исполнитель, импортёр, уполномоченная организация | гражданин, работодатель, ответственный за военно-учётную работу, призывник |
| `Obligation` | заменить товар ненадлежащего качества, вернуть уплаченную сумму | сообщить об изменении семейного положения, представить сведения |
| `Right` | право на отказ от исполнения договора, право на замену товара | право на отсрочку |
| `Deadline` | в течение семи дней, в двадцатидневный срок, гарантийный срок | в двухнедельный срок |
| `DocumentForm` | кассовый чек, договор, акт выполненных работ | личная карточка Т-2, форма № 10, военный билет |
| `Sanction` | неустойка в размере одного процента цены товара, штраф 50 % от присуждённой суммы, компенсация морального вреда | предупреждение или штраф от … до … рублей |
| `Procedure` | проверка качества товара, экспертиза товара | постановка на воинский учёт, бронирование |
| `Term` | defined terms (the preamble: «потребитель — гражданин, …») | «воинский учёт — это …» |

| Pattern |
|---|
| `(Subject)-[:HAS_OBLIGATION]->(Obligation)` |
| `(Subject)-[:HAS_RIGHT]->(Right)` |
| `(Obligation)-[:WITHIN]->(Deadline)` |
| `(Obligation)-[:TOWARDS]->(Authority)` |
| `(Obligation)-[:USES_FORM]->(DocumentForm)` |
| `(Obligation)-[:SANCTIONED_BY]->(Sanction)` |
| `(Authority)-[:CARRIES_OUT]->(Procedure)` |
| `(Procedure)-[:REQUIRES]->(DocumentForm)` |
| `(Authority)-[:ISSUES]->(DocumentForm)` |

Provenance: every entity gets `-[:MENTIONED_IN]->(:Chunk)` and every relationship gets a
`source_chunk_ids` list property. Retrieval reaches passages through these (§5).

**The schema is a starting point.** It is reviewed in Neo4j Browser on `consumer_law.pdf`
(the evaluation source) and on one military-registration act (53-ФЗ) before the full corpus
is extracted (§8, step 3). It lives in one module
(`app/adapters/outbound/graph/legal_graph_schema.py`) so it can be changed in one place. The
extraction prompt says that names stay in **Russian, in the nominative case, singular**.

### 2.4. Versions

- Layers A and B are written **per document version**, so each version has its own `Document`,
  `Article` and `Chunk` nodes. Retrieval doesn't care: it returns `nodes.id` values and
  PostgreSQL filters them by `latest_only` exactly as today (`candidate_queries.py`).
- Layer C entities are **shared across versions** (one `Subject {name: "работодатель"}`).
  Their `MENTIONED_IN` edges point at version-specific chunks, so an old version's mentions
  are filtered out by PostgreSQL.
- So the versioning endpoint (`POST /documents/{id}/versioning`), duplicates and soft deletes
  need **no graph change**. Only wiping the data (`make flush`, `make down-v`) has to clear
  the graph too (§3.5).

### 2.5. Identity and idempotency

- Structural nodes `MERGE` on their PostgreSQL `id`.
- Entities `MERGE` on `key = uuid5(GRAPH_NAMESPACE, f"{label}:{normalized_name}")`, where
  `normalized_name` is NFKC + lower case + collapsed whitespace + `ё→е`. Then
  `neo4j-graphrag`'s resolver merges near-duplicates **within a label** (exact match on the
  normalised name first; fuzzy/semantic resolution only after review, because «гражданин» and
  «гражданин, пребывающий в запасе» must stay apart).
- Each entity has `embedding` (name + short description, embedded with our `Embedder` port,
  768 dims with `qwen3-embedding:0.6b`) for the vector index used in entity linking.

---

## 3. Ingestion

### 3.1. A new pipeline stage `graph`

`PipelineStage.GRAPH` is added **after `VERSIONING`**, so the document's cluster and duplicate
status are known before extraction:

```
… ─► DocumentEmbeddedEvent ─► [versioning] ─► DocumentVersionedEvent ─► [graph] ─► DocumentGraphedEvent → SUCCEEDED
```

- `GraphStageJob(StageJob)` in `app/application/use_cases/stages/graph_stage_job.py`, consumer
  and queue `graph`, `GRAPH_ROUTE` in `default_event_routes.py`, `DocumentGraphedEvent` in
  `default_event_registry.py`, and `graphed` / `graphed_at` on `Pipeline` (new migration, the
  same pattern as `20261125_0001`).
- The rerun endpoint and CLI get `graph` as a stage for free
  (`GET /documents/{id}/rerun/graph`). That's how the ontology is iterated on without
  re-parsing.
- **Duplicates** (versioning marked `duplicate_of`) and **`GRAPH_ENABLED=false`**: the stage
  completes immediately with no work, so the pipeline still reaches `SUCCEEDED`.
- A new Compose service `worker-graph` (`--queues=graph`, `--concurrency=1`). It is bound by
  LLM calls, and one local Ollama model can't serve parallel extractions well.

### 3.2. `prepare` and `compute`

`InboxJobRunner` runs a stage as claim → `prepare` (short read transaction) → `compute` (no
PostgreSQL transaction) → `persist` (inside the transaction that also writes the next event
and marks the inbox row processed). The slow work and the Neo4j write therefore belong in
`compute`.

1. **Load** (`_load`, in `prepare`): the document's nodes through
   `NodeRepository.list_with_text` (already ordered by path), and their chunks through
   `ChunkRepository`.
2. **Layer A** from nodes and ltree paths: pure, no I/O.
3. **Layer B**: `CitationParser` over node text: pure, no I/O.
4. **Layer C**: the `GraphExtractor` port → `Neo4jGraphragExtractor` adapter.
   - The extraction unit is a **retrievable node** (article / article part), not a chunk.
     Legal nodes are semantic units and there are fewer of them than chunks, which means
     fewer LLM calls. A node longer than `GRAPH_EXTRACTION_MAX_TOKENS` falls back to its
     chunks.
   - Every unit's input is prefixed with its breadcrumbs (act title › section › article), so
     the LLM knows the context.
   - Concurrency `GRAPH_EXTRACTION_CONCURRENCY` (default 1 for Ollama), with a per-call retry
     and backoff on 429/5xx.
   - A unit whose output fails to parse after a retry is **skipped and counted**
     (`graph.extraction_failures` on the span). One bad article doesn't fail the document. The
     stage fails only when more than `GRAPH_MAX_FAILURE_RATIO` (0.2) of units fail.
5. **Embed** entity names and descriptions through the existing `Embedder` port, in batches
   (`EMBEDDING_BATCH_SIZE`).
6. **Write the graph** as the last step of `compute`, through the `GraphWriter` port →
   `Neo4jGraphWriter` adapter:
   1. `DETACH DELETE` the document's existing layer-A/B subgraph and its `MENTIONED_IN` edges
      (by `document_id`), so a rerun starts clean.
   2. `MERGE` layers A, B and C in batches (`UNWIND $rows … MERGE`).

   Writing in `persist` instead would hold the PostgreSQL transaction (and its row locks on
   the pipeline and document) open for the whole Neo4j write.

### 3.3. `persist` / `_store`

`_store` writes only PostgreSQL: the extraction cache rows (§3.6) and
`DocumentGraphedEvent`, with counts (entities, relations, citations) in its payload. Then
`StageJob.persist` advances the pipeline as for any stage. `GRAPH` is now the last stage, so
`pipeline.complete(GRAPH)` sets `SUCCEEDED` and `document.succeed()` runs here, not after
versioning.

### 3.4. Consistency without a distributed transaction

The inbox gives at-least-once delivery, and every graph write is an idempotent `MERGE` keyed
by PostgreSQL ids, with a document-scoped delete first. So:

- A crash after the Neo4j write but before the PostgreSQL commit means redelivery, the same
  writes again, and the same graph.
- A pipeline that was cancelled mid-stage (forced re-upload) may leave a subgraph for a
  document that is never searched. That's harmless, because PostgreSQL filters it out, and
  `rebuild_graph --prune` removes it.
- If Neo4j is down, the stage fails like any other stage and is redelivered or rerun. Retrieval
  falls back to the three existing sources (§5.3).

### 3.5. Deletion

The code has **no job that hard-deletes documents**. Soft-deleted documents and duplicates
keep their rows and are filtered out in PostgreSQL (§2.4), so their subgraphs are harmless.
Data is only ever wiped as a whole:

- `make flush` (drops the PostgreSQL schema) also runs `rebuild_graph --wipe`, which
  `MATCH (n) DETACH DELETE n` and recreates the constraints and indexes.
- `make down-v` also removes the `rag_vu-neo4j-data` volume.
- `rebuild_graph --prune` removes subgraphs of documents that no longer exist in PostgreSQL,
  and entities left without `MENTIONED_IN` edges
  (`MATCH (e) WHERE NOT (e)-[:MENTIONED_IN]->() DETACH DELETE e`).
- `GraphWriter.delete_document(id)` exists for the future hard-delete job and for
  `rebuild_graph --document`.

### 3.6. `rebuild_graph` CLI

`uv run python -m app.adapters.inbound.cli.rebuild_graph [--document UUID] [--layers A,B] [--prune] [--wipe]`

- It rebuilds from PostgreSQL. Layers A and B take seconds for the whole corpus. Layer C reruns
  extraction, or reuses the **extraction cache** (`graph_extractions` table: `node_id`,
  `content_hash`, `schema_version`, JSON result). A schema change then re-extracts only what
  changed, and a re-upload of an unchanged article costs no LLM call.

---

## 4. Code layout (hexagonal, follows `AGENTS.md`)

One class per file, functions ≤ 30 lines, imports at module scope.

```
app/domain/graph/
  citation.py                 Citation (value object: source node, target act/article/part, raw text)
  citation_parser.py          CitationParser (pure regex; Russian legal reference grammar)
  act_aliases.py              short names → identifiers (КоАП РФ, ТК РФ, …)
  graph_entity.py, graph_relation.py, graph_mention.py
  structural_graph_builder.py StructuralGraphBuilder (Node list + paths → layer A rows)
  entity_key.py               normalisation + uuid5 key
app/application/ports/
  graph_extractor.py          GraphExtractor.extract(units) -> ExtractedGraph
  graph_writer.py             GraphWriter.write_document(...), delete_document(id)
  graph_retriever.py          GraphRetriever.related(query, query_vector, seed_node_ids, k) -> list[GraphHit]
app/application/dto/
  extraction_unit.py, extracted_graph.py, graph_hit.py
app/application/use_cases/stages/graph_stage_job.py
app/application/tracing/traced_graph_retriever.py
app/adapters/outbound/graph/
  neo4j_driver_factory.py     AsyncDriver from settings
  legal_graph_schema.py       neo4j-graphrag GraphSchema (§2.3)
  neo4j_graphrag_extractor.py LLMEntityRelationExtractor + pruning + resolver behind GraphExtractor
  extraction_llm_factory.py   OllamaLLM / OpenAILLM(base_url=OPENROUTER_URL) from settings
  neo4j_graph_writer.py       UNWIND/MERGE batches
  neo4j_graph_retriever.py    entity linking + expansion Cypher (§5)
  graph_schema_migrations.py  constraints and indexes (idempotent, run on startup and by the CLI)
app/adapters/inbound/cli/rebuild_graph.py
```

`neo4j-graphrag` is imported **only** in `app/adapters/outbound/graph/`. The application layer
knows only the ports, so a later move to AGE or relational tables is a new adapter.

---

## 5. Retrieval

### 5.1. Graph source (`retrieval.graph`)

`Neo4jGraphRetriever.related(query, query_vector, seed_node_ids, k)` returns ranked
`nodes.id` values, from three expansions. Each one is a single Cypher query, and there is **no
LLM call at query time**:

1. **Entity linking.** Seed entities come from the full-text index (Russian analyzer) on
   `name` (top `GRAPH_SEED_K`), fused with the vector index on entity `embedding` against the
   query vector we already compute.
2. **Entity expansion.** From the seeds, follow semantic relationships up to
   `GRAPH_MAX_HOPS` (default 2), then `MENTIONED_IN` → `Chunk` → `FROM_NODE` → node. Score =
   seed similarity × `GRAPH_HOP_DECAY`^hops × log(1 + mention count).
3. **Citation expansion.** From the **top `GRAPH_CITATION_SEEDS` (5) candidates of the
   vector/BM25 sources** (`seed_node_ids`), follow `REFERS_TO` one hop in both directions
   (what this article cites, and what cites it). This is what brings in КоАП 21.4 for a
   question about a duty in Постановление № 719.

The retriever returns `(node_id, graph_score, path_summary)`. **Passage text is loaded in
PostgreSQL** by a new `node_candidates(node_ids, latest_only)` in
`app/adapters/outbound/retrieval/candidate_queries.py`, built from the existing
`version_filters` and `_node_rows`. Rows are formatted with `build_retrieved_context` like
the BM25 and article sources, so graph passages carry the same `Документ:` / `Breadcrumbs:`
header (the Ragas article hit-rate check parses it). The graph never surfaces an old or
deleted version.

### 5.2. Fusion

`SqlAlchemyHybridRetriever._ranked` gets a fourth source, `graph`, in `fuse_rankings` (RRF,
`RRF_K`). It runs **after** vector and BM25, because citation expansion needs their top
results. It is traced in its own RETRIEVER span like the others. The rest of the flow
(reranking, the multi-version logic, `collapse_unchanged`, prompting) is unchanged.

To keep `SqlAlchemyHybridRetriever` within the coding rules, the graph source is injected as an
optional `GraphRetriever` (absent → three sources, as today). It isn't hard-wired.

### 5.3. Degradation

When `GRAPH_RETRIEVAL_ENABLED=false`, Neo4j is unreachable, or the query exceeds
`GRAPH_QUERY_TIMEOUT_MS` (default 1500), the graph source returns `[]` with a logged warning
and an error on its span, the same pattern as BM25 in `_bm25`. Answers never fail because of
the graph.

### 5.4. Later phases (only if the evaluation asks for them)

- **Graph facts in the prompt.** Add the relationships along the winning paths as a short
  `Связи:` block («Работодатель → обязан → представить сведения → в 2-недельный срок →
  военкомат [ст. …]»), with source node links. Measure Faithfulness before keeping it.
- **Query-time keyword extraction** with a small LLM, for questions whose entities the
  full-text index misses.
- **Communities / global questions.** Leiden (Neo4j GDS) over layer C with community
  summaries, in the style of Microsoft GraphRAG, only if users ask corpus-wide questions
  («какие органы участвуют в воинском учёте?»).

---

## 6. Configuration (`AppSettings`, `.env.example`, Compose)

| Setting | Default | Notes |
|---|---|---|
| `GRAPH_ENABLED` | `false` | Ingestion: run layer extraction in the `graph` stage |
| `GRAPH_RETRIEVAL_ENABLED` | `false` | Query: add the `graph` source |
| `NEO4J_URI` | `bolt://neo4j:7687` | |
| `NEO4J_USER` / `NEO4J_PASSWORD` | `neo4j` / — | Password from `.env`, never committed |
| `NEO4J_DATABASE` | `neo4j` | Community Edition has exactly **one** user database, so this can't separate prod, test and eval (see Compose below) |
| `GRAPH_SCHEMA_VERSION` | `1` | Bumped with every change to `legal_graph_schema.py` or the extraction prompt; keys the extraction cache and the Ragas corpus fingerprint |
| `GRAPH_LLM_PROVIDER` | `ollama` | `ollama` or `openrouter`, independent of `QUERY_LLM_PROVIDER` |
| `GRAPH_LLM_MODEL` | `gpt-oss:20b` | Must support JSON / structured output |
| `GRAPH_EXTRACTION_CONCURRENCY` | `1` | |
| `GRAPH_EXTRACTION_MAX_TOKENS` | `1500` | Above this a node is extracted chunk by chunk |
| `GRAPH_MAX_FAILURE_RATIO` | `0.2` | |
| `GRAPH_SEED_K` | `10` | |
| `GRAPH_MAX_HOPS` | `2` | |
| `GRAPH_HOP_DECAY` | `0.5` | |
| `GRAPH_CITATION_SEEDS` | `5` | |
| `GRAPH_CANDIDATE_K` | `= RETRIEVAL_CANDIDATE_K` | |
| `GRAPH_QUERY_TIMEOUT_MS` | `1500` | |

**LLM budget note.** OpenRouter `:free` models allow **20 requests/minute and 50 requests/day**
(1,000/day after buying ≥ 10 credits). One law has hundreds of articles, so free OpenRouter
models can't extract the corpus in a reasonable time. **Local Ollama is the default for
extraction**, and the extraction cache (§3.6) makes reruns cheap.

Compose:

- `neo4j` service: image `neo4j:2026.10-community`, volumes for `/data` and `/logs`, ports
  `${PORT_PREFIX}474` (Browser) and `${PORT_PREFIX}687` (Bolt), heap and page cache capped
  (`NEO4J_server_memory_heap_max__size=1G`, `NEO4J_server_memory_pagecache_size=512M`), and
  a healthcheck. Add the `neo4j` dependency to `worker-graph`, `query` and `api`.
- `worker-graph` service (§3.1).
- **A separate `neo4j-test` service** (profiles `test` and `eval`, no published ports, a
  `tmpfs` data directory). Community Edition can't host a second database, and
  `rag_vu_db`, `rag_vu_test` and `rag_vu_eval` sharing one graph would mix their entities
  and break the integration tests' counts. Integration tests read `NEO4J_TEST_URI`, the Ragas
  suite reads `TEST_EVAL_NEO4J_URI` (both `bolt://neo4j-test:7687`, with the eval suite
  wiping the graph whenever it re-ingests). Graph tests are skipped when the variable is
  unset, the same as `TEST_DATABASE_URL`. The integration and eval suites run one at a time,
  so they can share the container.
- `make flush` and `make down-v` clear the graph too (§3.5).

Dependencies (`pyproject.toml`): `neo4j-graphrag[ollama,openai]` (pin a minor version) and
`neo4j`.

---

## 7. Tests and evaluation

### 7.1. Unit (`tests/unit`, no services)

- `CitationParser`: internal, external, by-law, «настоящей статьи», «пункт 3 части 2 статьи
  10», abbreviations (КоАП, ТК), ranges («статьи 8–10»), and **negatives**: dates, «N 2300-1»
  inside the act's own title, amending-law lists.
- `StructuralGraphBuilder`: the hierarchy from ltree paths, skipped node types, chunk order.
- `entity_key`: normalisation (case, `ё`, whitespace, NFKC) and stable uuid5.
- `GraphStageJob` with fake ports: duplicates and `GRAPH_ENABLED=false` skip, the
  failure-ratio threshold, idempotent rerun (the writer is called with delete-then-merge).
- Retriever fusion with a fake `GraphRetriever`: absent / empty / failing source → the same
  results as today.
- `CitationParser` on real text from `consumer_law.pdf` (parsed once into a fixture):
  «статьями 20, 21 и 22 настоящего Закона» in ст. 23 resolves to three internal targets.
- **Update existing tests** for the sixth stage: `tests/unit/domain/test_pipeline.py`,
  `tests/unit/application/test_pipeline_flow.py`, `test_stage_jobs.py`, the fakes in
  `tests/unit/fakes/pipeline_harness.py`, and in integration
  `test_an_upload_runs_all_five_stages` (rename it, add `graphed` to its `SELECT`, expect
  `graph` after `versioning` in the drained order).

### 7.2. Integration (`tests/integration`, PostgreSQL + Neo4j)

- Write a document twice → identical node and relationship counts (idempotency).
- A citation to a not-yet-ingested act → placeholder, completed after that act is imported.
- Entity expansion returns only `is_latest` nodes when `latest_only=True`, and old-version
  nodes when `False`.
- Neo4j down → the query still answers from three sources, and the span is marked as an error.
- `rebuild_graph --prune` removes the subgraph of a document missing from PostgreSQL and
  orphaned entities; `--wipe` leaves an empty graph with its constraints.
- `PipelineRunner` (`tests/integration/pipeline_runner.py`) gets a `GraphStageJob` with a
  fake extractor (no LLM) and the real `Neo4jGraphWriter`, so the full six-stage flow runs
  against `neo4j-test`. With `NEO4J_TEST_URI` unset it uses `GRAPH_ENABLED=false` (stage
  completes with no work).

### 7.3. Ragas (`tests/eval`, see `docs/tasks/ragas_evaluation.md`)

The graph is evaluated with the Ragas suite **as specified there, with the same test source
and the same test set**: `tests/eval/test_data/consumer_law.pdf` and
`consumer_law_testset.jsonl`. There is no second corpus or second test set. That file's
changes for this task (already written into it):

- **Multi-hop rows.** Every row has `hops: "single" | "multi"`. A `multi` row lists two or
  more `reference_articles` that its answer needs, and the test set holds at least
  `min_multi_hop_samples` (15) of them. Examples on the consumer law:
  - «Потребитель потребовал заменить некачественный товар, а продавец затянул замену. Какую
    неустойку он заплатит?» (ст. 18, 21, 23)
  - «Продавец не устранил недостатки товара в срок. Какие ещё требования может предъявить
    потребитель и что грозит продавцу?» (ст. 18, 20, 23)
  - «Можно ли вернуть товар надлежащего качества, купленный через интернет, и в какой срок
    продавец обязан вернуть деньги?» (ст. 25, 26.1, 22)
- **All-articles hit@k** (deterministic, no judge): the share of `multi` rows whose
  retrieved contexts cover **every** reference article. "Any article" is too easy for a
  multi-hop question. Every metric is also reported per `hops` group.
- **Graph-aware corpus fingerprint and manifest.** The fingerprint includes `GRAPH_ENABLED`,
  `GRAPH_SCHEMA_VERSION` and the extraction model, so a corpus ingested without the graph
  is never reused for a graph run. The manifest records `GRAPH_RETRIEVAL_ENABLED` and the
  other `GRAPH_*` retrieval settings.

**How the comparison runs.** Ingest once with `GRAPH_ENABLED=true` (with
`GRAPH_RETRIEVAL_ENABLED=false` the graph is built but not queried, so this corpus serves both
runs). Then:

1. Run the suite with `GRAPH_RETRIEVAL_ENABLED=false` and promote it as the baseline
   (`make eval-baseline`). The same judge, test set and Ragas version are used, so the
   manifests are comparable.
2. Run it with `GRAPH_RETRIEVAL_ENABLED=true`. The suite's paired-bootstrap regression gate
   (§4.6 of the Ragas task) now compares graph-on with graph-off sample by sample, and its
   95% interval is the measured effect.

**Acceptance** (on the paired intervals from step 2):

- `multi` rows: the lower bound of the interval for Context Recall and for Context Entities
  Recall is **above +0.05**, and all-articles hit@k improves by at least 0.15.
- `single` rows: the regular regression gate passes (no interval entirely below
  `-noise_tolerance`). Noise Sensitivity doesn't rise beyond `noise_tolerance`.
- Both runs are in the `rag_vu_eval` Phoenix project, and the `retrieval.graph` span shows
  why each `multi` row did or didn't improve.

Optional baseline: index `consumer_law.pdf` with LightRAG (`mix` mode, the same Ollama
models) offline and score it on the `multi` rows, to check that our graph is competitive with
an off-the-shelf GraphRAG.

**Limit.** `consumer_law.pdf` is one act, so it measures internal citations and entity
expansion, not cross-act references (layer B's external resolution, placeholders). Those are
covered by the unit and integration tests (§7.1, §7.2) and checked by hand on the
military-registration acts in step 3 of §8.

### 7.4. Tracing (Phoenix)

| Span | Kind | What is recorded |
|---|---|---|
| `pipeline.graph [<id>]` | CHAIN | units extracted, entities and relations per type, citations found / resolved / placeholders, extraction failures, LLM model and total tokens, cache hits |
| `graph.extract` | LLM | per unit (sampled): the prompt, the raw output, the parse result |
| `graph.write` | CHAIN | rows written per label and relationship type, duration |
| `retrieval.graph` | RETRIEVER | seed entities with scores, hops, citation edges followed, the first `TOP_K` hits |

---

## 8. Delivery plan

Each step can be merged on its own behind the flags.

0. **Prerequisite:** the Ragas suite (`docs/tasks/ragas_evaluation.md`) works on
   `consumer_law.pdf`, with the `multi`-hop rows reviewed.
1. **Infrastructure.** The `neo4j` service, settings, driver factory, graph schema
   migrations (constraints on `id` / `key`, full-text and vector indexes), and an empty
   `GraphStageJob` that completes immediately. Pipeline stage, event, route, migration.
2. **Layers A + B** (no LLM): `StructuralGraphBuilder`, `CitationParser`, writer, and
   `rebuild_graph --layers A,B`. Then the **citation expansion** retrieval only. *Measure
   with Ragas here first.* Citations alone may give most of the gain at zero LLM cost.
3. **Layer C on `consumer_law.pdf`** (the evaluation source) and on 53-ФЗ: extractor,
   schema, cache. Review both graphs in Neo4j Browser with a domain eye and tune the schema
   and prompt. Check the cross-act citations of 53-ФЗ by hand.
4. **Entity expansion** in retrieval, then the Ragas acceptance (§7.3). After that, extract
   the rest of the military-registration corpus.
5. **README, diagrams and `.env.example`**: a new `docs/diagrams/06_graph_stage.md`, an
   update of `05_query_and_retrieval.md`, and the README retrieval-logic section.
6. Optional §5.4 phases, each with its own Ragas comparison.

## 9. Open questions

1. **A new service, or Postgres only?** If adding Neo4j (one JVM container, ~1–2 GB RAM) is
   unacceptable, use the relational fallback from §1.3. The ports and §2–§5 stay the same, and
   only the adapters change.
2. **Should a failing graph stage fail the pipeline?** Proposed: yes above
   `GRAPH_MAX_FAILURE_RATIO`, because rerun is cheap with the cache. The alternative is to make
   `graph` a side consumer of `DocumentVersionedEvent` with its own status, so `SUCCEEDED`
   never waits for the LLM.
3. **Ontology ownership.** Who reviews the layer-C schema and extraction samples (step 3)?
4. **Non-legal documents.** Uploads without article structure get layer A only (sections
   and chunks), and no layer B. The layer-C schema is legal, so it would extract little.
   Proposed: skip layer C for them until there is such a corpus.
5. **Cross-act evaluation.** `consumer_law.pdf` can't measure cross-act references (§7.3,
   limit). If cross-act answers matter, a later task adds a second test source. Until then,
   this task keeps one shared test source, as decided on 2026-12-04.

## Sources

- neo4j-graphrag KG Builder guide: https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_kg_builder.html
- neo4j-graphrag 1.24.0 package info: https://simple-repository.app.cern.ch/project/neo4j-graphrag
- Neo4j 2026.10.2 release notes: https://neo4j.com/release-notes/database/neo4j-2026102/
- Apache AGE releases: https://github.com/apache/age/releases
- LightRAG README: https://raw.githubusercontent.com/hkuds/LightRAG/HEAD/README.md
- Graph RAG in production, 2026 (libraries, cost, incremental updates): https://www.paperclipped.de/en/blog/graph-rag-production/
- Kuzu archived, LadybugDB fork: https://oneuptime.com/blog/post/2026-08-12-kuzu-archived-pin-0-11-3-fork-or-migrate/markdown
- SQL/PGQ reverted from PostgreSQL 19: https://neon.com/postgresql/postgresql-19/sql-pgq-graph-queries
- OpenRouter rate limits: https://openrouter.ai/docs/api/reference/limits.md
