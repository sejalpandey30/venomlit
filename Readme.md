# Venom Knowledge Graph & AI Literature Mining

## Problem Statement

Venom research data is scattered across disconnected sources—protein and sequence databases, taxonomic and geographic registries, immunology and antivenom records, and peer-reviewed scientific articles. Because these sources are siloed and use inconsistent names, synonyms, and formats, it is difficult to connect species, toxins, gene families, geographic regions, neutralizing antibodies, and publications in one place. Key findings on venom composition, bioactivity, and neutralization often remain buried in unstructured papers and tables rather than being queryable and searchable.

---

## Solution

Build a **Venom Knowledge Graph** paired with an **AI-powered scientific literature mining pipeline**:

* **Unified Knowledge Graph:** Model `Species`, `Toxin`, `GeneFamily`, `Location`, `Antibody`, and `Publication` as connected entities so researchers can run multi-hop queries across biology, geography, neutralization data, and source literature.
* **Structured Seed Ingestion:** Populate the initial graph from authoritative curated databases (such as UniProt/Tox-Prot, NCBI Taxonomy, and geographic occurrence sources) to establish clean canonical entities before mining free text.
* **AI Literature Mining & Summarization:** Scrape scientific literature, extract toxin names, species names, locations, and antibody/assay mentions, normalize entities to reduce duplicates, and generate searchable summaries tied to source citations (`evidence_pmid`).

---

## Planning Phase & Structure

### 1. Scope & Research Questions

* Define the initial taxonomic scope (for example, starting with a focused venomous clade such as *Elapidae* or *Viperidae*).
* List core multi-hop questions the system should answer (e.g., cross-neutralizing antibodies for toxins from species in a specific region, or shared gene families across species).
* Set data provenance rules upfront: separate curated database records from literature-mined extractions and keep source paper IDs on mined links.

### 2. Core System Structure (Logical Components)

* **Graph Layer:** Stores canonical nodes (`Species`, `Toxin`, `GeneFamily`, `Location`, `Antibody`, `Publication`) and typed relationships (`PRODUCES`, `BELONGS_TO`, `INHABITS`, `NEUTRALIZES` / `TESTED_AGAINST`, `MENTIONS`).
* **Seed Ingestion Layer:** Pulls structured records from sequence, taxonomy, and location sources to establish baseline entities and identifiers.
* **Literature Mining Layer:** Fetches articles, extracts toxin and species mentions (plus locations and antibodies), normalizes names against reference vocabularies, and produces searchable summaries.
* **Query & Retrieval Layer:** Supports structured graph queries, keyword/summary search, and later semantic/hybrid search over paper summaries.

### 3. Phased Execution Plan

* **Phase 1 — Foundation & Seed Graph:** Finalize the graph schema, set uniqueness rules, and load a focused seed dataset of species, toxins, and gene families.
* **Phase 2 — Literature Miner & Entity Linking:** Build the paper scraper and AI extractor for toxin names, species names, and searchable summaries; normalize entities and validate extraction quality on a small labeled sample.
* **Phase 3 — Geography & Antibodies:** Add geographic locations and antibody/neutralization links so regional and therapeutic questions can be queried end-to-end.
* **Phase 4 — Search, Retrieval & Interface:** Add searchable summary indexing and a clean query/exploration interface once data quality and provenance are reliable.

---

## Starting the Repository (High-Level Setup)

Keep the initial repository lightweight and modular while the exact directory layout is still evolving:

1. **Initialize the repo and environment:** Create the Git repository, Python virtual environment, dependency list, and environment variable template (`.env.example`) for database and model credentials.
2. **Stand up the graph database:** Run a local graph database instance (such as Neo4j) with basic uniqueness constraints so entities do not silently duplicate.
3. **Build one seed loader first:** Write a small script that ingests a limited batch of reviewed venom records into the graph and verify relationships with a basic query.
4. **Build one literature mining prototype:** Run a small script over a handful of papers to extract species and toxin names plus a searchable summary, log raw vs. normalized names, and inspect outputs before scaling up.

---

## Additional Planning Points

* **Entity Normalization & Ambiguity Handling:** Define how raw extracted names map to canonical IDs (exact match, synonym lookup, fuzzy/embedding match) and how unmatched names are tagged for review instead of silently creating duplicates.
* **Evaluation & Quality Baseline:** Create a small manually labeled set of papers/abstracts early to track extraction precision, recall, and summary usefulness before scaling batch mining.
* **Rate Limits, Caching & Reproducibility:** Cache fetched articles and model responses locally during development, log prompt/model versions and timestamps, and make ingestion scripts idempotent so re-runs do not corrupt the graph.
