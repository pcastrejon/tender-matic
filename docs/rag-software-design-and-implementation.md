# RAG Software Design and Implementation

- **Project:** Tender-matic supervised prototype
- **Implementation reviewed:** 2026-10-19
- **Scope:** Current Python implementation, not a production-readiness certification.

## Contents

1. [Explain it in one minute](#1-explain-it-in-one-minute)
2. [Scope and implementation status](#2-scope-and-implementation-status)
3. [High-level architecture](#3-high-level-architecture)
4. [Technology stack and component map](#4-technology-stack-and-component-map)
5. [Building the local evidence corpus](#5-building-the-local-evidence-corpus)
6. [How hybrid retrieval works](#6-how-hybrid-retrieval-works)
7. [Detailed end-to-end sequence](#7-detailed-end-to-end-sequence)
8. [Exactly how RAG interacts with the Claude API](#8-exactly-how-rag-interacts-with-the-claude-api)
9. [Evidence validation and local drafting](#9-evidence-validation-and-local-drafting)
10. [Privacy and trust boundaries](#10-privacy-and-trust-boundaries)
11. [Design decisions and tradeoffs](#11-design-decisions-and-tradeoffs)
12. [Limitations and possible improvements](#12-limitations-and-possible-improvements)
13. [Operation and verification](#13-operation-and-verification)
14. [Python comment guide](#14-python-comment-guide)
15. [Presentation walkthrough and glossary](#15-presentation-walkthrough-and-glossary)

## 1. Explain it in one minute

Tender-matic uses **retrieval-augmented generation (RAG)** to compare a new tender's
requirements with what the company previously proposed. Instead of asking Claude
to invent a solution from its general knowledge, Python finds relevant passages
in a company-local proposal corpus and adds reviewed excerpts to the model's
request. Claude returns structured assessments, questions, and risks; local code
checks their references and a human confirms their meaning.

The process has two distinct information sources:

- **New tenders define what is required.** They are parsed locally and selected
  excerpts are sent through a privacy gate for requirement extraction.
- **Historical delivered, internally validated proposals define admissible
  capability evidence.** They are indexed and searched locally, per requirement.
  A proposal proves what was proposed at that time, not current availability,
  successful delivery, or compliance with this tender.

**The key sentence to explain the architecture:** Python retrieves; the operator
authorizes disclosure; Claude assesses supplied evidence; local code validates
and cites; the BID team decides.

This is application-orchestrated RAG, not model training, not a hosted Claude
knowledge base, and not an autonomous agent searching company files. Neither the
proposal database nor its embeddings are uploaded to Claude.

## 2. Scope and implementation status

Read this together with [the maintained checkpoint](../spec/progress.md),
[the implementation plan](../spec/prototype-implementation-plan.md), and
[the privacy rules](../spec/privacy-and-security.md).

| Surface | Implemented behavior | Important qualification |
| --- | --- | --- |
| Local intake | TXT, Markdown, text-layer PDF, DOCX to normalized passages and warnings | No OCR or legacy DOC; parsing does not establish proposal eligibility |
| Local corpus | SQLite FTS5 plus locally computed multilingual embeddings | Exact vector scan, not a scalable approximate-nearest-neighbor service |
| Requirement extraction | Reviewed tender excerpts to structured requirements through a model protocol | Claude transport exists; live provider approval and execution remain unverified |
| Evidence matching | Reviewed requirement text plus per-requirement proposal candidates to an evidence matrix | Caller supplies candidates; the matcher itself does not search |
| Local orchestration | `LocalRehearsal` connects intake, extraction, retrieval, matching, and drafting | Validated with synthetic replay and injected fake models/review callbacks |
| Draft | Deterministic Markdown with local citations, gaps, conflicts, questions, risks, warnings | Not a separate LLM-written proposal narrative or an approved submission |
| Natural-language agent/tool use | Phase 0 simulates an allowlisted `inspect_workspace` tool | No integrated live `tool_use`/`tool_result` API loop |

The connected Python service must not be confused with an attended user-facing
workflow. There is no complete interactive review runner, approved real-corpus
rehearsal, or demonstrated live end-to-end Claude run. Proposed improvements below
are not claims of implemented functionality.

## 3. High-level architecture

Solid arrows show the implemented service path; external Claude calls occur only
when the caller injects the real adapter instead of a fake model. The human gates
are callback contracts; an attended interface still needs implementation.

```mermaid
flowchart TB
    subgraph LOCAL["Company-controlled environment"]
        P["Approved historical proposals"]
        PI["Local parsing and indexing"]
        DB[("SQLite: raw passages, FTS5, vectors, local provenance")]
        T["New tender files"]
        TI["Local parsing and extraction warnings"]
        G1["Privacy review: tender excerpts"]
        RA["RequirementAnalyzer: validate requirement JSON"]
        R["Retrieve relevant proposals per requirement"]
        G2["Privacy review: requirements and evidence"]
        M["EvidenceMatcher: validate assessments and citations"]
        H["Human semantic assessment review"]
        D["Local Markdown renderer and source references"]
        BID["Unapproved draft for BID review"]
        P --> PI --> DB
        T --> TI --> G1
        RA --> R
        DB --> R
        R --> G2
        M --> H --> D --> BID
    end
    subgraph EXTERNAL["Claude Messages API: only reviewed context"]
        C1["Extract explicit tender requirements"]
        C2["Assess supplied requirement and evidence pairs"]
    end
    G1 -->|"Opaque source IDs and approved text"| C1
    C1 -->|"Structured requirement JSON"| RA
    G2 -->|"Opaque requirement/evidence IDs and approved text"| C2
    C2 -->|"Structured assessment JSON"| M
```

**How to read it:** the left-to-right business story is tender -> requirements ->
proposal evidence -> reviewed assessment -> draft. Historical corpus construction
is a separate preparation step. The two Claude boxes are separate model
completions, not a persistent session with access to the corpus.

## 4. Technology stack and component map

Declared dependencies are in [pyproject.toml](../pyproject.toml); lower bounds are
not a reproducible lockfile.

| Layer | Technology | Role and entry point |
| --- | --- | --- |
| Runtime | Python >=3.12 | Typed dataclasses, protocols, injected model/reviewer dependencies |
| Parsing | `pypdf>=5.0`, `python-docx>=1.1`, standard-library UTF-8 handling | [ingestion.py](../src/tender_matic/ingestion.py), [ingest.py](../src/tender_matic/ingest.py) |
| Lexical retrieval | Python `sqlite3`, SQLite FTS5 `unicode61`, BM25 | [corpus.py](../src/tender_matic/corpus.py): `CorpusIndex` |
| Semantic retrieval | Optional `fastembed>=0.7`, local ONNX-based inference stack | `FastEmbedTextEmbedder`, default `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` |
| Vector storage and fusion | SQLite BLOBs, Python cosine scan, weighted reciprocal-rank fusion | No separate vector database, ANN index, LangChain, or LlamaIndex |
| Privacy | Standard-library patterns plus a local identifier registry and human review | [privacy.py](../src/tender_matic/privacy.py), [privacy_cli.py](../src/tender_matic/privacy_cli.py) |
| Claude transport | Standard-library `urllib.request` over HTTPS, JSON | [analysis.py](../src/tender_matic/analysis.py): `ClaudeMessagesAdapter`; no Anthropic SDK dependency |
| Evidence assessment | Prompted strict JSON plus local validators and mandatory semantic review | [matching.py](../src/tender_matic/matching.py): `EvidenceMatcher` |
| Orchestration | Synchronous Python service | [rehearsal.py](../src/tender_matic/rehearsal.py): `LocalRehearsal.run` |
| Output | Local Markdown, JSON artifacts, filesystem boundary checks | [proposal.py](../src/tender_matic/proposal.py) |
| Verification | `unittest`, fake embeddings/models, mocked HTTP; `reportlab>=4.0` for PDF fixtures | [tests](../tests), optional `test` dependency group |

The checkpoint records an earlier local model check yielding 384-dimensional
vectors and a model description with a 128-token input limit. Those are historical
observations, not fresh measurements in this documentation change. Code records
and checks actual vector dimensions instead of hard-coding 384. First model use
can download weights to the machine's cache; local embedding does not imply that
model provisioning is offline.

### Where to start reading

1. [LocalRehearsal.run](../src/tender_matic/rehearsal.py) for the orchestration.
2. [CorpusIndex.search](../src/tender_matic/corpus.py) for actual retrieval.
3. [RequirementAnalyzer and ClaudeMessagesAdapter](../src/tender_matic/analysis.py)
   for the first request and transport.
4. [EvidenceMatcher.analyze](../src/tender_matic/matching.py) for context
   augmentation, evidence rules, and human acceptance.
5. [render_markdown](../src/tender_matic/proposal.py) for the local final artifact.

## 5. Building the local evidence corpus

### 5.1 Eligibility and parsing

The operator must supply **delivered proposals that were internally validated**.
The software cannot infer that business approval from a file's parse status.
New tenders and generated drafts are not automatically inserted as capability
evidence.

[The parser](../src/tender_matic/ingestion.py) assigns document IDs from a hash of
the relative path and file bytes. Passage IDs hash the document ID, location, and
normalized text. These are stable for identical inputs, but moving or modifying a
file changes identity. These internal hashes are not the proposal evidence UUIDs
sent to the model.

Current retrieval units are:

| Format | Passage granularity | Local source location |
| --- | --- | --- |
| TXT / Markdown | Non-empty line | `line:<n>` |
| Text-layer PDF | Extracted page text | `page:<n>` |
| DOCX | Paragraph or table cell, including supported headers/footers | Paragraph, table/row/cell, and story/section references |

Whitespace is normalized. There is no token-aware overlapping chunker, heading
hierarchy propagation, or neighboring-passage expansion. A PDF page may be too
long for the embedding model, while a DOCX cell may be too small to preserve its
table meaning. See Python comment [RAG-01](../src/tender_matic/ingestion.py#L86).

Ingestion emits a local manifest and normalized document JSON with
`parsed`, `partial`, `unsupported`, or `failed` status and explicit warnings.
The corpus accepts only `parsed` documents. The tender replay can use extracted
passages from partial documents while retaining warnings; these are different
policies for evidence ingestion and requirement analysis.

### 5.2 Storage model

| SQLite object | Main data | Purpose |
| --- | --- | --- |
| `documents` | Internal UUID, unique normalized `source_document_id`, relative path, parsed status, optional date/language | Local document provenance and filtering |
| `passages` | Row ID, opaque evidence UUID, document FK, source passage ID/location, raw text, vector BLOB | Retrieval units and citation linkage |
| `passage_fts` | FTS5 row ID aligned with passage row ID, evidence ID, text | Lexical retrieval; evidence ID is not token-indexed |
| `corpus_metadata` | Embedding model identity and vector dimensions | Reject incompatible embedding spaces |

The vectors are normalized to unit length and stored as little-endian float32
values. Non-finite, empty, and zero vectors are rejected. Query vectors are also
normalized, so their dot product with stored normalized vectors is cosine
similarity, subject to float32 storage precision.

Indexing validates the normalized passages, embeds their raw text locally, then
inserts the document, passage records, and FTS rows in a database transaction.
An already indexed normalized document ID returns zero inserted passages;
this is duplicate skipping, not revision replacement or metadata refresh.
Directory indexing reports skipped invalid artifacts with warnings.

**Model compatibility matters:** the stored model name (or injected embedder
class identity) and dimensions must match future usage. Switching models on a
nonempty corpus is rejected. Model-name equality does not pin a weights revision
or all preprocessing settings; stronger fingerprints are a future improvement.

See [RAG-03](../src/tender_matic/corpus.py#L159) and
[RAG-04](../src/tender_matic/corpus.py#L253).

## 6. How hybrid retrieval works

`CorpusIndex.search` performs two local rankings and combines their positions.
The defaults are:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `limit` | 5 | Maximum number of returned evidence passages |
| `lexical_weight` | 0.5 | FTS rank contribution |
| `semantic_weight` | 0.5 | Vector rank contribution |
| `rrf_constant` | 60 | Rank-fusion smoothing constant |
| Candidate count per branch | `max(limit * 10, 50)` | Pool before fusion and final truncation |
| Metadata filters | None | Optional language and inclusive proposal date range |

### 6.1 Lexical branch

The query is trimmed, split into Unicode alphanumeric terms, quoted, and joined
with FTS `OR`. This favors recall when only some requirement words match. FTS5's
BM25 orders candidates ascending: a better SQLite BM25 result appears first.
`unicode61` tokenization is not a domain thesaurus or a multilingual stemming
pipeline.

### 6.2 Semantic branch

The same query is embedded by the local embedder. All eligible stored vectors
are loaded, compared by cosine similarity, sorted descending, and truncated to
the candidate count. Evidence ID breaks semantic ties. This is **exhaustive
search**, not ANN. With N eligible passages of dimension d, vector scoring costs
O(Nd), plus O(N log N) sorting; rows and scores are materialized in memory.

Language/date filters apply to both branches. They restrict eligibility, not
authority. Language metadata is supplied by the caller, not detected by intake.
The replay only passes query and limit; it does not expose those filters or
fusion controls as workflow settings.

Both branches are currently executed even when one branch's weight is zero;
zeroing a weight does not eliminate embedding cost.

### 6.3 Weighted reciprocal-rank fusion (RRF)

For a candidate e:

```text
score(e) =
    lexical_weight  / (rrf_constant + lexical_rank(e))
  + semantic_weight / (rrf_constant + semantic_rank(e))
```

Ranks start at 1. A missing branch contributes zero. The union is sorted by
descending combined score, then evidence ID, and the first `limit` entries are
returned. BM25 and cosine raw magnitudes are not added together.

For example, with defaults:

- Candidate A: lexical rank 1, semantic rank 3 -> `0.5/61 + 0.5/63`, about 0.01613.
- Candidate B: semantic rank 1 only -> `0.5/61`, about 0.00820.

This illustrates fusion, **not a calibrated relevance threshold**. The score is
not a probability, entailment confidence, evidence quality, or compliance score.
The implementation does not apply a semantic cutoff, reranker, diversity policy,
or support threshold. Even an unrelated corpus can return nearest neighbors.

An empty corpus yields no matches for a valid query. An empty/term-free query is
an error, not a successful empty search. Irrelevant candidates still require a
`gap` assessment rather than a fabricated capability.

See comments [RAG-05](../src/tender_matic/corpus.py#L368) and
[RAG-06](../src/tender_matic/corpus.py#L404).

### 6.4 Retrieval output is not outbound-safe context

`EvidenceMatch` contains `{evidence_id, text, score}`. The ID is an opaque UUID;
the **text is still the original local passage**. `resolve_citation(evidence_id)`
separately returns `{relative_path, source_location, proposal_date, language}`.
Unknown evidence IDs raise an error.

This separation prevents provenance metadata from being accidentally embedded
in the retrieval object; it does not anonymize text. The corpus CLI deliberately
prints raw text and local citations for local inspection. Never pipe that output
directly into Claude. See [RAG-02](../src/tender_matic/corpus.py#L71).

## 7. Detailed end-to-end sequence

This diagram follows a successful nonempty `LocalRehearsal` run against a
previously populated corpus. The API arrows describe using `ClaudeMessagesAdapter`
for both injected model roles; synthetic replay replaces them with fakes.

```mermaid
sequenceDiagram
    autonumber
    actor O as Local operator / reviewer
    participant W as LocalRehearsal
    participant I as Local ingestion
    participant A as RequirementAnalyzer
    participant P as LocalDeidentifier
    participant C as Claude Messages adapter / API
    participant X as CorpusIndex / SQLite
    participant M as EvidenceMatcher
    participant D as Local renderer / writer

    Note over O,X: Preparation: eligible proposals parsed, embedded, and indexed locally
    O->>W: run(tender_directory, artifacts_root, draft_root, relative_path)
    W->>I: Parse tender and write local parsed artifacts
    I-->>W: Passages, provenance, extraction warnings
    Note over W,A: Replay selects all extracted passages, not a minimized production subset
    W->>A: analyze(excerpts, extraction_warnings)
    loop Each selected tender excerpt
        A->>P: sanitize(original text)
        P-->>A: Sanitized text and findings
        A->>O: Original, sanitized preview, local provenance
        O-->>A: Explicit privacy decision
        A->>P: authorize_for_outbound after approval
    end
    Note over A,C: Any denied excerpt aborts before the analysis request
    A->>C: Completion 1: system schema + opaque source IDs / approved text
    C-->>A: Requirement JSON
    A->>A: Validate schema, known sources, confidence, identifier patterns
    A-->>W: Requirements and local source map / warnings

    loop Each extracted requirement
        W->>X: search(requirement.text, limit)
        X->>X: FTS5 BM25 + local query embedding / cosine scan
        X->>X: Weighted RRF and top-k
        X-->>W: Opaque evidence IDs, raw passage text, scores
        W->>X: resolve_citation(evidence_id)
        X-->>W: Local path, location, date, language
    end

    W->>M: analyze(requirements, candidates by requirement, local citations)
    loop Each requirement and unique candidate passage
        M->>P: sanitize(text)
        M->>O: Original, sanitized preview, local provenance
        O-->>M: Explicit privacy decision
        M->>P: authorize_for_outbound after approval
    end
    Note over M,C: Any denied excerpt aborts before the matching request
    M->>C: Completion 2: requirements + reviewed evidence grouped by requirement
    C-->>M: Assessment JSON, questions, risks, warnings
    M->>M: Validate IDs, per-requirement scope, gap/conflict rules, identifiers
    loop Each assessment
        M->>O: Assessment beside raw candidate evidence and citations
        O-->>M: Accept semantic support or reject
    end
    Note over M,D: Any rejection prevents an accepted matrix and final draft
    M-->>W: Validated, human-accepted evidence matrix
    W->>D: Render Markdown with local source labels
    W->>W: Persist local analysis and matrix JSON
    W->>D: Write confined .md path without overwrite
    W->>W: Persist run report with counts, duration, warnings
    D-->>O: Draft for BID review, never automatic submission
```

`LocalRehearsal` calls search once per extracted requirement, resolving citations
locally. Its default `retrieval_limit=5` caps candidates per requirement, not total
context size. If there are R requirements, there can be up to R*k candidate
occurrences in the matching payload; shared evidence can recur across groups.
Unique evidence texts are privacy-reviewed once per matching call.

There is one extraction completion and one matching completion on the successful
path, not one API completion per requirement. No extracted requirements produces
an analysis warning, then the current matcher rejects the empty requirement set;
there is no successful empty draft path.

See [RAG-11](../src/tender_matic/rehearsal.py#L150) and
[RAG-12](../src/tender_matic/rehearsal.py#L231).

## 8. Exactly how RAG interacts with the Claude API

### 8.1 Transport and ownership

[ClaudeMessagesAdapter](../src/tender_matic/analysis.py) implements
`complete(system_prompt, user_content) -> str`. Both the analysis and matching
protocols have this interface, so callers can inject an adapter into either role
or use different configured instances. No approved model identifier is hard-coded.

For each call the adapter:

1. Requires a nonempty model ID and an explicit key or local
   `ANTHROPIC_API_KEY`. The key is a secret, not source code or prompt content.
2. Sends HTTPS `POST https://api.anthropic.com/v1/messages`.
3. Uses `content-type: application/json`, `anthropic-version: 2023-06-01`, and
   the `x-api-key` header.
4. Sets `temperature: 0`, `max_tokens` (default 4096), and a timeout (default
   30 seconds), with one user message and a stage-specific system prompt.
5. Requires an `end_turn` stop reason and text-only content blocks. It joins
   text blocks and returns their text to the stage validator.

Illustrative envelope, with placeholders rather than executable configuration:

```json
{
  "model": "<locally approved model ID>",
  "max_tokens": 4096,
  "temperature": 0,
  "system": "<stage-specific instructions and exact JSON schema>",
  "messages": [
    {
      "role": "user",
      "content": "<JSON-encoded stage payload as a string>"
    }
  ]
}
```

There is no `tools` field, file attachment, database connection, embedding array,
streaming, conversation history, retry/backoff, or server-side structured-output
configuration in this adapter. JSON compliance is requested by prompt and checked
locally. `temperature=0` is not a guarantee of reproducible model behavior.

HTTP/network errors become `ClaudeAPIError`; invalid envelopes, duplicate JSON
keys, non-text blocks, and incomplete responses are rejected. A `max_tokens`
stop is an error, not a partial accepted analysis. The adapter does not expose
token usage/cost or implement automatic repair.

**Boundary caveat:** the adapter accepts strings and does not enforce privacy on
its own. Use the reviewed services; a direct adapter call could bypass their
gates. See [RAG-08](../src/tender_matic/analysis.py#L248).

### 8.2 Completion 1: extract tender requirements

`RequirementAnalyzer` creates a new opaque `src_<uuid>` for each selected
excerpt. A local `ReviewContext` holds its original text, file path, document ID,
passage ID, and location. Each excerpt is sanitized and the callback must return
exactly `True` before release. All excerpts must pass before the request starts.

The user-message content contains only this shape (synthetic illustration):

```json
{
  "sources": [
    {
      "source_id": "src_opaque_example",
      "text": "The system must support multi-factor authentication."
    }
  ]
}
```

The [analysis system prompt](../src/tender_matic/analysis.py) asks Claude to
extract explicit requirements, not infer new ones. The expected response is:

```json
{
  "requirements": [
    {
      "text": "Support multi-factor authentication.",
      "source_ids": ["src_opaque_example"],
      "confidence": 0.95,
      "warnings": []
    }
  ],
  "warnings": []
}
```

The analyzer validates the exact fields, known/nonduplicate source references,
nonempty strings, and finite confidence in [0, 1]. It assigns local sequential
IDs such as `req_001`. Confidence is model-reported extraction confidence, not a
calibrated probability or a retrieval score.

Paths and locations remain in `RequirementAnalysis.source_references`; they
are not sent with the excerpt. Generated requirement/warning text is checked
for configured/direct identifier patterns and blocked when detected. See
[RAG-07](../src/tender_matic/analysis.py#L165).

### 8.3 Between completions: retrieval happens locally

Python uses each validated `Requirement.text` as the search query. The corpus
does not ask Claude for query embeddings or search results. Query embeddings
use the local model associated with the corpus.

This ordering matters: a requirement omitted by extraction has no corresponding
retrieval call. Poor extraction coverage can therefore become a downstream
evidence-coverage problem even if search is working correctly.

### 8.4 Completion 2: augment context with proposal evidence

`EvidenceMatcher` first validates the supplied candidate objects, stable evidence
IDs, local citations, and requirement membership. It re-sanitizes and reviews
requirement text as well as each unique candidate passage, even though requirement
text originated in an earlier model completion.

It then constructs the actual RAG payload:

```json
{
  "requirements": [
    {
      "requirement_id": "req_001",
      "text": "Support multi-factor authentication."
    }
  ],
  "evidence_by_requirement": [
    {
      "requirement_id": "req_001",
      "evidence": [
        {
          "evidence_id": "opaque_evidence_example",
          "text": "The proposed service supports multi-factor authentication."
        }
      ]
    }
  ]
}
```

Only IDs and approved text enter this payload. Retrieval scores, proposal dates,
language metadata, file paths, source locations, source-reference maps, and
identity mappings are excluded. Evidence list order still follows the candidate
order; omitting numerical scores does not eliminate all model ordering bias.

The [matching system prompt](../src/tender_matic/matching.py) prohibits
invented capabilities and combining unrelated claims, requires gaps for missing
support, and treats proposals equally regardless of date. A synthetic response:

```json
{
  "assessments": [
    {
      "requirement_id": "req_001",
      "status": "supported",
      "evidence_ids": ["opaque_evidence_example"],
      "rationale": "The supplied proposal explicitly describes this capability.",
      "questions": [],
      "risks": []
    }
  ],
  "warnings": []
}
```

This is the **augmentation** step: retrieved evidence is inserted into the
request context so Claude can assess it. No model weights are modified. The first
completion's conversation is not forwarded; the matching payload explicitly
supplies the requirements needed for this second task.

See [RAG-09](../src/tender_matic/matching.py#L220).

### 8.5 What the phase 0 tool demo does not do

The command:

```bash
.venv/bin/python -m tender_matic.phase0 "Inspect workspace demo"
```

uses a fixed synthetic `tool_use` block and validates an allowlisted
`inspect_workspace` operation. It makes no Claude request, does not parse
documents, and does not query the corpus.

[Decision D-005](../spec/design-decisions.md) describes an intended runner-owned
Claude API tool loop. The current RAG path is explicit Python orchestration,
not that live loop. The text-only adapter rejects non-text blocks, so it cannot
silently process a Claude `tool_use` response. MCP is not involved in current
retrieval or required to implement the chosen API direction.

## 9. Evidence validation and local drafting

The matching validator checks:

- Exactly one assessment for every input requirement, no unknown or duplicate IDs.
- Status is `supported`, `partial`, `gap`, or `conflict`.
- Referenced evidence belongs to that exact requirement's candidate set.
- `supported`, `partial`, and `conflict` cite evidence.
- No candidates forces `gap`; candidates alone do not force support.
- A conflict cites at least two distinct proposal paths and includes a question.
- Every risk cites known evidence; questions may have no evidence when asking
  for missing tender information.
- Generated rationales, questions, risks, and warnings contain no detected
  configured/direct identifier patterns.

These are structural and policy checks, **not semantic entailment proof**.
Two cited files do not automatically establish contradiction; a cited passage
does not automatically support the rationale. The required
`assessment_reviewer` receives the requirement, assessment, raw candidate
passages, and local citations. Every assessment must be explicitly accepted,
including gaps. A rejection raises an error and prevents an accepted matrix.
See [RAG-10](../src/tender_matic/matching.py#L264).

[The renderer](../src/tender_matic/proposal.py) then creates Markdown without a
third Claude call. It includes the requirement/evidence matrix, extraction
confidence, explicit gaps/conflicts, questions, risks, warnings, and local source
references. Opaque IDs receive consistent labels within a draft (`T1`, `P1`,
etc.); labels are not guaranteed to stay identical across independent runs.
The renderer escapes untrusted Markdown/HTML text and checks mapping consistency.

The writer restricts output to a relative `.md` path under the designated root,
rejects traversal/symlink escapes, and refuses overwrite. The resulting draft
contains resolved paths and locations, so it is **company-local**, not a
de-identified document suitable for automatic redistribution.

`LocalRehearsal` also persists parsed artifacts, `requirement-analysis.json`,
`evidence-matrix.json`, and `rehearsal-report.json` in its local run directory.
The report records counts, warnings, status, and total elapsed duration, not
provider token usage or cost. Candidate retrieval scores are not a complete
persisted retrieval audit trail. Failed runs can leave partial artifacts without
a failure report.

See [RAG-13](../src/tender_matic/proposal.py#L200).

## 10. Privacy and trust boundaries

The binding policy is [Privacy and Security](../spec/privacy-and-security.md).
This explanation does not relax it.

| Data | Stays local? | May reach Claude? |
| --- | --- | --- |
| Original tender/proposal files and normalized artifacts | Yes | No |
| Corpus database, vectors, full raw retrieval output | Yes | No |
| Customer identifiers and token-to-identity registry/mapping | Yes | No |
| File paths, filenames, source locations, document metadata | Yes | Not in the current model payloads |
| Minimum necessary de-identified excerpt text | Retained locally as needed | Only after attended review |
| Opaque source, requirement, and evidence IDs | Local mappings retained | Yes, to support structured references |
| Generated assessment text | Returned to local validators/reviewer | Produced by Claude; still untrusted |
| Draft and resolved citations | Yes | Not automatically sent back |

The redactor detects configured values and selected patterns for email, URL,
phone, IP address, labeled business IDs, and some English/Spanish locations.
It creates consistent category tokens while keeping the reverse map in memory
locally. It cannot reliably remove all names, indirect clues, distinctive
projects, rare combinations of dates/locations, or extraction/OCR errors.

Consequently:

1. An absence of redaction findings does not constitute authorization.
2. Every outbound excerpt requires attended human approval in context.
3. Boolean callbacks are a prototype contract, not authenticated, immutable
   review provenance. Automated `True` callbacks are suitable only for controlled
   synthetic tests, not real-material approval.
4. Output pattern checks do not certify absence of indirect re-identification.
5. Restrict the workspace with company OS controls; do not expose a local service
   to untrusted networks or grant Claude unrestricted shell/filesystem access.
6. Provider retention, processing region, training use, contractual terms, model
   selection, and security/BID approvals must be resolved before live use.

Document text is also untrusted model input: retrieved passages can contain
instructions or misleading claims. Prompts and reference validation reduce some
failure modes but do not provide a demonstrated prompt-injection defense or
truth guarantee. Human review remains necessary.

## 11. Design decisions and tradeoffs

These describe the implemented baseline and existing decisions, not new approvals.
The authoritative decision log is [design-decisions.md](../spec/design-decisions.md).

| Choice | Benefit / rationale | Cost or tradeoff |
| --- | --- | --- |
| Historical proposals only (D-001) | Defensible, bounded evidence source | Excludes useful product/design knowledge; historical claims may be stale |
| Equal evidentiary weight (D-002) | Avoids silently treating recency as truth | People must decide applicability and resolve conflicts |
| Unsupported requirements become gaps (D-003) | Prevents plausible but invented capability claims | Retrieval misses can look like capability gaps; investigate locally |
| Reviewed de-identification (D-004) | Keeps identities and originals local | Human effort, incomplete rule coverage, unverified approval provenance |
| Local hybrid RAG (D-005) | Exact terms plus semantic paraphrases; no remote embedding API | Local model/cache management and retrieval calibration are required |
| Explicit orchestration and review (D-006 baseline) | Predictable stage boundaries and inspectable failures | Less autonomous and no complete attended interface yet |
| OS-level prototype controls (D-007) | Low setup overhead for accompanied operation | No application authorization, tenant isolation, or production access model |
| Local Markdown output (D-008) | Simple, traceable, testable renderer | Not a corporate Word template or a polished model-authored narrative |
| SQLite + Python vector scan | Single local artifact; few moving parts | Linear scoring and in-memory sorting do not scale indefinitely |
| Multilingual MiniLM through fastembed | Practical local semantic baseline | Short model context and unmeasured domain/language relevance |
| Rank fusion instead of raw-score addition | Avoids directly mixing BM25/cosine scales | Ignores score gaps and still needs weights/top-k evaluation |
| Text-only direct HTTPS adapter | Small dependency surface and mockable transport | Manual response validation; no SDK retries/streaming or token accounting |
| Separate local citation map | Claude can cite without source filenames | IDs alone prove reference membership, not correctness or confidentiality |
| One batched matching completion | Simple cross-requirement structure and fewer calls | Context grows with requirements and duplicated evidence; output may truncate |

## 12. Limitations and possible improvements

No item below is implemented or authorized merely by being listed here.
Prioritize against reviewer evidence, privacy requirements, and measured corpus
scale rather than adding an agent framework or vector service by default.

### Priority 1: safe and meaningful evaluation

- **Attended operation and approvals:** build a review interface showing original
  and sanitized text with provenance; bind approval to exact content, policy,
  reviewer, and timestamp. Obtain provider/security/privacy and BID approval
  before specifically cleared live material is used.
- **Chunking and context coverage:** add tokenizer-aware windows below the
  chosen model's limit, preserve headings/table relationships, map subchunks to
  exact source spans, and evaluate overlap/neighbor expansion. More overlap can
  improve recall but adds redundant evidence and review/token cost.
- **Retrieval evaluation:** create an approved company-local labeled
  requirement/passage set; measure Recall@k, Precision@k, MRR/nDCG, multilingual
  cases, negative cases, conflicts, and stale claims. Fake embeddings cannot
  establish semantic relevance.
- **Abstention and semantic correctness:** calibrate low-relevance/no-support
  behavior and retain human assessment acceptance. A reranker or entailment
  model could help but introduces latency, model governance, and additional
  error modes; it must not turn low recall into a claim of proven absence.
- **Prompt-injection evaluation:** use synthetic hostile excerpts, test
  instruction/data separation and unsupported-claim handling, and verify that
  future tool integration cannot gain raw-file access.

### Priority 2: bounded orchestration and traceability

- **Budget/minimization policy:** select tender passages intentionally instead
  of replaying all extracted text; cap tokens, not only result count. Batch
  requirements and deduplicate shared evidence where appropriate while
  preserving per-requirement allowed references. Test batching against coverage
  and context loss.
- **Retrieval audit trail:** record query policy/version, corpus/model revision,
  candidate IDs, ranks/scores, selected context, and reviewer decisions locally.
  Avoid raw sensitive text in ordinary logs and define retention/access.
- **Corpus lifecycle:** add explicit supersession, deletion, correction,
  metadata update, backup, and rebuild procedures; keep FTS/vector/citation
  records consistent. Re-indexing changed IDs currently can leave old versions
  searchable.
- **Transport resilience:** add bounded retries for appropriate transient errors,
  usage/cost capture, correlation IDs, stage timing, and explicit failure
  reports. Never retry by expanding disclosure or treating an invalid response
  as a valid empty result.
- **API output structure:** evaluate provider-supported schema enforcement and
  response size budgets after model approval, retaining local validators.
- **Reproducibility:** pin tested dependencies and model revisions/checksums;
  include preprocessing and dimension information in corpus compatibility checks.

### Priority 3: scale and productization when justified

- Benchmark corpus size, scan memory, latency, and review workload before
  introducing ANN indexing; approximate search trades exact recall for speed
  and adds persistence/synchronization complexity.
- Consider lexical normalization, abbreviations, a locally governed domain
  vocabulary, diversity selection, and reranking only after measuring baseline
  retrieval failures.
- Inventory approved formats before adding OCR or richer table parsing; preserve
  extraction confidence and human review rather than silently accepting OCR text.
- Define application authentication/authorization, document-level permissions,
  encryption, retention/deletion, audit, and incident procedures before broader
  access. Metadata filters are not permission checks.
- If natural-language tool orchestration is added, implement an explicit
  allowlist, schema/path validation, bounded loop, privacy-gated tool results,
  and failure tests. Do not describe the existing phase 0 simulation as that loop.

## 13. Operation and verification

### Local setup and retrieval inspection

Use Python 3.12+ in the project environment:

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e '.[retrieval,test]'
.venv/bin/python -m tender_matic.ingest \
  --input /company-local/approved-proposals/input \
  --output /company-local/approved-proposals/parsed
.venv/bin/tender-matic-corpus index \
  --documents /company-local/approved-proposals/parsed/documents \
  --database /company-local/corpus.sqlite3
.venv/bin/tender-matic-corpus search \
  --database /company-local/corpus.sqlite3 \
  --query "multi-factor authentication" --limit 5
```

These are operator examples, not permission to use customer material here.
Run real-material commands only under company-approved local procedures, never
through an external assistant. Do not commit databases, normalized source text,
identifier registries, mappings, credentials, or generated customer-linked drafts.
Search output is restricted local inspection output, not a model-safe tool result.

The CLI also accepts a metadata sidecar and language/date filters; details are in
[Ingestion and Retrieval](../spec/ingestion-and-retrieval.md). There is no complete
attended `LocalRehearsal` CLI; its constructor requires a corpus, model adapters,
deidentifier, and separate privacy/assessment reviewer callbacks.

### Tests that support these claims

| Test module | What it checks | What it does not establish |
| --- | --- | --- |
| [test_ingestion.py](../tests/test_ingestion.py) | Synthetic formats, warnings, normalized locations and artifact boundaries | Real corpus extraction coverage or OCR quality |
| [test_corpus.py](../tests/test_corpus.py) | Fake lexical/semantic ranking, opacity, citations, duplicate skipping, metadata filters, model compatibility | Actual multilingual relevance, scale, or calibrated score thresholds |
| [test_privacy.py](../tests/test_privacy.py) | Configured/pattern redaction and attended CLI release behavior | Comprehensive anonymization or authenticated review provenance |
| [test_analysis.py](../tests/test_analysis.py) | Review gating, strict schema/references, output blocking, mocked Messages request | Live provider compatibility, quality, or contractual approval |
| [test_matching.py](../tests/test_matching.py) | Supported/partial/gap/conflict rules, candidate scope, citations, human rejection | Automated semantic entailment |
| [test_proposal.py](../tests/test_proposal.py) | Draft structure, escaping, citations, confined no-overwrite writing | Business approval or content confidentiality certification |
| [test_rehearsal.py](../tests/test_rehearsal.py) | Connected synthetic replay, fake completions, local artifacts, blocking gates | Attended real-material or live-provider end-to-end rehearsal |
| [test_live_analysis.py](../tests/test_live_analysis.py) | Opt-in synthetic extraction against configured Claude | Matching, full RAG quality, or approval for customer data |

Focused retrieval followed by the full offline regression:

```bash
.venv/bin/python -B -m unittest discover -s tests -p 'test_corpus.py' -v
.venv/bin/python -B -m unittest discover -s tests -v
git diff --check
```

The full suite's live test is opt-in. Do not enable
`TENDER_MATIC_RUN_LIVE_CLAUDE_TEST=1` without explicit approval and local
`TENDER_MATIC_CLAUDE_MODEL` / `ANTHROPIC_API_KEY` configuration. It uses synthetic
text only and does not validate live matching or end-to-end RAG. Exact commands
and observed results for this documentation change are recorded in
[the checkpoint](../spec/progress.md).

## 14. Python comment guide

These comments explain the non-obvious boundaries and algorithm choices directly
at their implementation sites. Follow the line links or search for the stable
`RAG-xx` marker if later edits move a line.

| Marker and direct comment link | Why this comment matters | Related explanation |
| --- | --- | --- |
| [RAG-01](../src/tender_matic/ingestion.py#L86) | Parser passage units are not token-aware chunks | Section 5.1 |
| [RAG-02](../src/tender_matic/corpus.py#L71) | Opaque evidence ID does not sanitize raw text | Section 6.4 |
| [RAG-03](../src/tender_matic/corpus.py#L159) | Stored/query embeddings must share a model space | Section 5.2 |
| [RAG-04](../src/tender_matic/corpus.py#L253) | Raw local indexing precedes outbound redaction | Sections 5 and 10 |
| [RAG-05](../src/tender_matic/corpus.py#L368) | OR lexical recall, exhaustive semantic scan, shared filters | Sections 6.1 and 6.2 |
| [RAG-06](../src/tender_matic/corpus.py#L404) | Rank fusion is not confidence or authority | Section 6.3 |
| [RAG-07](../src/tender_matic/analysis.py#L165) | Opaque handles cross the API; provenance stays local | Section 8.2 |
| [RAG-08](../src/tender_matic/analysis.py#L248) | Text-only transport does not own privacy or a tool loop | Sections 8.1 and 8.5 |
| [RAG-09](../src/tender_matic/matching.py#L220) | Reviewed requirement-specific evidence is the augmented context | Section 8.4 |
| [RAG-10](../src/tender_matic/matching.py#L264) | Reference validation is not semantic proof | Section 9 |
| [RAG-11](../src/tender_matic/rehearsal.py#L150) | Python owns per-requirement retrieval | Section 7 |
| [RAG-12](../src/tender_matic/rehearsal.py#L231) | Replay selects all tender passages, not a production budget policy | Sections 5.1 and 12 |
| [RAG-13](../src/tender_matic/proposal.py#L200) | Citation reattachment and final rendering are local | Section 9 |

## 15. Presentation walkthrough and glossary

### A synthetic example to explain aloud

1. A tender says, "The system must support multi-factor authentication."
2. Local parsing captures its location. A reviewer approves its de-identified
   excerpt; Claude extracts `req_001` with an opaque source reference.
3. Python searches historical proposals using that requirement text. FTS finds
   exact words; local embeddings can find related wording such as authentication
   even when a query uses login terminology.
4. RRF ranks the candidate passages. Ranking only nominates evidence; it does not
   establish support.
5. A reviewer checks selected proposal text. Claude receives the requirement and
   approved candidate text with opaque evidence IDs, not proposal files or paths.
6. Claude proposes `supported`, `partial`, `gap`, or `conflict`. Local validators
   check the references/rules; a person checks the actual meaning.
7. Local code renders the draft and resolves citations for BID review. If the
   candidate only discusses invoice processing, the answer must be a gap, not
   authentication support invented from general model knowledge.

For a short explanation, show Section 3 and use steps 1-7. For a technical
discussion, show Section 7, the fusion formula, and the two payloads in Section 8.
Close with the privacy gate and the evaluation limitations rather than claiming
that citations make generated claims automatically true.

| Term | Meaning in this project |
| --- | --- |
| RAG | Retrieving local evidence and adding reviewed excerpts to model context |
| Corpus | Company-local collection of indexed eligible proposal passages |
| Passage / chunk | Current parser-defined retrieval unit with a source location |
| Embedding | Numeric representation computed locally for semantic comparison |
| FTS5 / BM25 | SQLite full-text search and its lexical ranking function |
| Cosine similarity | Directional similarity between normalized query/passage vectors |
| RRF | Fusion of rank positions from lexical and semantic retrieval |
| Top-k | Maximum candidate results returned per search, not proof of relevance |
| Evidence ID | Opaque proposal passage handle; resolves to local provenance |
| Source ID | Opaque tender excerpt handle used during requirement extraction |
| Gap | No accepted supporting proposal evidence for a requirement |
| Conflict | Contradictory proposal claims requiring human resolution |
| Privacy review | Human authorization of exact de-identified outbound text |
| Assessment review | Separate human confirmation that the assessment follows the evidence |
