# Progress and Handoff Checkpoint

Last verified: 2026-10-19.

## Purpose and Maintenance

Start here when continuing in a new session or handing the repository to another developer. This is a maintained checkpoint, not a transcript. Code and tests are the implementation source of truth; the implementation plan describes intended scope, not completed work.

Repository agent instructions in [../AGENTS.md](../AGENTS.md) require updating this checkpoint after each implemented or materially changed phase, including partial or blocked work. This is an instruction-based workflow for compatible agents, not an enforced scheduler, hook, or CI gate. Other tools and human contributors must follow the same convention explicitly.

## Product Decisions to Preserve

- Supervised prototype operated alongside the BID team: no custom UI, application login, corporate Word templates, or autonomous submission. Markdown is the planned proposal output.
- Claude Messages API is the chosen integration direction. A text-only API adapter is implemented, but live configuration is unverified. A future local Python runner will own API tool execution; that loop remains unimplemented and MCP is not required.
- Only previously delivered, internally validated proposals may support capability claims. Product specifications and design documents are deferred.
- Proposals have equal evidentiary weight. Relevance ranking is not authority; dates do not confer authority. Unsupported requirements must be gaps; conflicts need human review.
- Source documents, corpus, identity registry, and identity mappings remain company-local. Only minimized, reviewed, de-identified excerpts may reach Claude. Customer names, addresses, and indirect identifiers are prohibited.
- Do not request originals in chat. Representative-document assessment must occur through approved company-local procedures; external assistant tests use synthetic fixtures.

## Phase Status

| Phase | Current state | Remaining qualification |
| --- | --- | --- |
| 0: Runtime/contracts | Synthetic prompt-to-tool demo and boundary tests implemented | No actual Claude API client, API tool loop, or live API smoke test |
| 1: Intake/parsing | Local CLI and normalized artifacts implemented | No OCR or legacy DOC; actual corpus coverage not validated |
| 2: Privacy gate | Local rule-based redactor and attended excerpt-review CLI implemented | Not automatic anonymization; manual review required for every release; no comprehensive audit/review provenance or end-to-end integration |
| 3: Corpus/retrieval | SQLite FTS5 plus local multilingual embeddings, CLI, citations, model safeguards, and metadata filters implemented | Prototype-scale vector scan; lifecycle, context chunking, relevance calibration, and real-data evaluation remain open |
| 4: Claude requirement analysis | Review-gated service, Messages API adapter, response validation, and synthetic tests implemented | No interactive review CLI or integrated workflow; live provider configuration and approval remain unverified |
| 5: Matching/gaps/questions/risks | Evidence matrix, status/reference validation, review gates, and synthetic tests implemented | Caller supplies retrieval candidates and human review callbacks; no corpus orchestration or semantic quality evaluation |
| 6: Markdown proposal draft | Markdown renderer, citation resolution, warning/gap/conflict sections, and guarded writer implemented | Output is a local draft and still needs BID approval |
| 7: Supervised rehearsal | Synthetic local orchestration and replay implemented | Attended BID rehearsal, provider/security approvals, approved material, reviewer comparison, cost/latency observations, and go/no-go remain pending |

Phases 1 and 3–6 are connected by a bounded local orchestration service for synthetic replay. There is no interactive review CLI or approved live/customer-material workflow.

## Component Contracts and Reading Order

1. [prototype-implementation-plan.md](prototype-implementation-plan.md): phase goals and exit criteria.
2. [design-decisions.md](design-decisions.md): accepted constraints and open decisions.
3. [../src/tender_matic/phase0.py](../src/tender_matic/phase0.py): synthetic tool definitions, allowlist, path boundary checks, and demo. It never reads a real corpus or calls Claude.
4. [../src/tender_matic/ingestion.py](../src/tender_matic/ingestion.py) and [../src/tender_matic/ingest.py](../src/tender_matic/ingest.py): intake and CLI. `manifest.json` has schema version 1; normalized document JSON carries document ID, relative path, format, extraction status, passages, and warnings. Passages contain ID, text, and source location.
5. [../src/tender_matic/privacy.py](../src/tender_matic/privacy.py) and [../src/tender_matic/privacy_cli.py](../src/tender_matic/privacy_cli.py): `LocalDeidentifier.sanitize` returns sanitized text/findings requiring review; `authorize_for_outbound` requires reviewer confirmation. The CLI writes only `{"text": ...}` after exact `APPROVE`. The token map exists locally in memory and is not exported.
6. [../src/tender_matic/corpus.py](../src/tender_matic/corpus.py) and [../src/tender_matic/corpus_cli.py](../src/tender_matic/corpus_cli.py): index fully parsed normalized proposals. `EvidenceMatch` has an opaque evidence ID, raw local text, and retrieval score; `resolve_citation` separately returns local source path/location/date/language. CLI search prints both raw passages and local citations: it is not a model-safe tool response.
7. [../src/tender_matic/analysis.py](../src/tender_matic/analysis.py): `RequirementAnalyzer` accepts caller-selected tender excerpts, requires an explicit human reviewer callback for each exact excerpt, sends only approved text with opaque source IDs, and keeps locations in a local source-reference mapping. `ClaudeMessagesAdapter` calls the Messages API; returned JSON, confidence values, and source IDs are validated, and detected direct identifiers block the result.
8. [../src/tender_matic/matching.py](../src/tender_matic/matching.py): `EvidenceMatcher` validates requirement-specific evidence references, enforces gap/conflict rules, requires local privacy review of outbound excerpts and human acceptance of every assessment, and returns a matrix with local citations and warnings.
9. [../src/tender_matic/proposal.py](../src/tender_matic/proposal.py): `render_markdown` turns validated phase 4/5 output into a Markdown draft with stable local citation labels, visible gaps/conflicts/questions/risks/warnings, and escaped untrusted text. `write_markdown` confines output under the caller-selected root and refuses overwrite.
10. [phase-7-rehearsal.md](phase-7-rehearsal.md): current synthetic evidence, gated attended procedure, artifacts, and limitations.
11. [testing-strategy.md](testing-strategy.md), [privacy-and-security.md](privacy-and-security.md), and tests under [../tests/test_phase0.py](../tests/test_phase0.py), [../tests/test_ingestion.py](../tests/test_ingestion.py), [../tests/test_privacy.py](../tests/test_privacy.py), [../tests/test_corpus.py](../tests/test_corpus.py), [../tests/test_analysis.py](../tests/test_analysis.py), [../tests/test_live_analysis.py](../tests/test_live_analysis.py), [../tests/test_matching.py](../tests/test_matching.py), [../tests/test_proposal.py](../tests/test_proposal.py), and [../tests/test_rehearsal.py](../tests/test_rehearsal.py).
12. [RAG Software Design and Implementation](../docs/rag-software-design-and-implementation.md): standalone as-built RAG explanation, two Mermaid diagrams, retrieval math, API payloads, decisions/tradeoffs, improvements, and direct links to `RAG-01` through `RAG-13` Python comments.

## Setup and Commands

Create a fresh environment when cloning; `.venv`, the embedding model cache, and company-local datasets are not transferred by Git.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -e '.[retrieval,test]'
.venv/bin/python -m tender_matic.phase0 "Inspect workspace demo"
.venv/bin/python -m tender_matic.ingest --input /company-local/tender/input --output /company-local/tender/parsed
.venv/bin/tender-matic-deidentify --input /company-local/excerpt.txt --identifiers /company-local/identifiers.json --output /company-local/reviewed.json
.venv/bin/tender-matic-corpus index --documents /company-local/proposals/parsed/documents --database /company-local/corpus.sqlite3
.venv/bin/tender-matic-corpus search --database /company-local/corpus.sqlite3 --query "user authentication" --limit 5
.venv/bin/python -B -m unittest discover -s tests -p 'test_rehearsal.py' -v
```

The identifier registry maps local sensitive values to category labels, for example `{"Synthetic Customer":"CUSTOMER_NAME"}`. Real values stay company-local. Optional corpus metadata is keyed by normalized document ID with `language` and ISO `proposal_date`; see [ingestion-and-retrieval.md](ingestion-and-retrieval.md).

Phase 4 callers must select the minimum necessary excerpts locally, provide an attended review callback, and map ingestion warnings into local analysis warnings. For an explicitly approved synthetic live test only, set `ANTHROPIC_API_KEY` and `TENDER_MATIC_CLAUDE_MODEL` locally and opt in with `TENDER_MATIC_RUN_LIVE_CLAUDE_TEST=1`; never use customer tender text in this test.

## Verification Evidence

Fresh verification on 2026-10-14:

```bash
PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -B -m unittest discover -s tests -q
```

Result: 45 tests passed in 1.108 seconds (12 phase 0, 11 ingestion, 10 privacy, 12 corpus). No live Claude calls or real company documents were used. Re-run rather than assuming the count remains current after future changes.

Phase 4 verification on 2026-10-14:

```bash
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -p 'test_analysis.py' -v
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -v
git diff --check
```

Results: focused phase 4 suite passed (13 tests); full suite passed (59 tests, 1 opt-in live test skipped); `git diff --check` reported no whitespace errors. Editor diagnostics reported no errors in the changed Python files. The live Claude test was not run, no live API request was made, and no real tender material was used.

Phase 5 verification on 2026-10-17:

```bash
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -p 'test_matching.py' -v
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -v
/home/pablo/tender-matic/.venv/bin/python -m pip check
git diff --check
```

Results: focused phase 5 suite passed (14 tests); full suite passed (73 tests, 1 opt-in live Claude test skipped); `pip check` reported no broken requirements; `git diff --check` was clean. Pylance reported no diagnostics in `matching.py`; the test file had only unused-parameter informational diagnostics. No Claude/API key, live provider call, or real company document was used.

Phase 6 verification on 2026-10-17:

```bash
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -p 'test_proposal.py' -v
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -v
/home/pablo/tender-matic/.venv/bin/python -m pip check
git diff --check
```

Results: focused phase 6 suite passed (8 tests); full suite passed (81 tests, 1 opt-in live Claude test skipped); `pip check` reported no broken requirements; `git diff --check` was clean. Pylance reported no diagnostics in `proposal.py` or `test_proposal.py`. No Claude/API key, live request, or real customer material was used.

Phase 7 synthetic replay verification on 2026-10-17:

```bash
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -p 'test_rehearsal.py' -v
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -v
/home/pablo/tender-matic/.venv/bin/python -m pip check
git diff --check
```

Results: focused replay suite passed (5 tests); full suite passed (86 tests, 1 opt-in live Claude test skipped); `pip check` reported no broken requirements; `git diff --check` was clean. The new untracked Python and runbook files were separately checked with `git diff --no-index --check` and produced no whitespace diagnostics (the command returns 1 because each file differs from `/dev/null`). Pylance reported no diagnostics in `rehearsal.py`; `test_rehearsal.py` had only informational unused-variable/unused-parameter notices. No Claude/API key, live request, or real customer material was used. The skipped live test and missing provider/BID/security approvals mean Phase 7 is not qualified as a supervised rehearsal.

Earlier phase 3 verification on 2026-10-13: `pip check` reported no broken requirements; the real local fastembed adapter produced finite 384-dimensional vectors and ranked a synthetic authentication passage above payments for a login query. Model weights were downloaded to this machine's cache; that cache is not repository content. Those earlier checks were not repeated when writing this checkpoint.

Local retrieval uses `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` via optional `fastembed`. Its installed model description reports 128 input tokens: long phase 1 passages need an explicit chunking/truncation strategy before claiming full semantic coverage. Unit tests use a deterministic fake embedder and do not measure model relevance quality.

### RAG Documentation and Comment Verification (2026-10-19)

Added [RAG Software Design and Implementation](../docs/rag-software-design-and-implementation.md)
in the new `docs` directory. It covers the implemented local RAG path, technology
stack, indexing/storage, weighted RRF, privacy boundaries, both Claude request
payloads, evidence validation, two Mermaid diagrams, existing decisions,
tradeoffs, and prioritized improvements. Added `RAG-01` through `RAG-13` comments
across `ingestion.py`, `corpus.py`, `analysis.py`, `matching.py`, `rehearsal.py`, and
`proposal.py`, with direct documentation links. Corrected the embedding adapter's
stale E5 docstring to the actual default MiniLM model. No executable behavior,
public contract, or phase completion status changed.

Updated the documentation index, ingestion/retrieval overview, target architecture,
and decision-log implementation qualifications to distinguish the existing
text-only Messages adapter and explicit Python orchestration from the unimplemented
live API tool loop. No new design decision or live-processing authorization was
introduced.

Exact terminal validation commands:

```bash
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -p 'test_corpus.py' -v
/home/pablo/tender-matic/.venv/bin/python -B -m unittest discover -s tests -v
git diff --check
```

Results: 12 focused retrieval tests passed in 1.011 seconds; full regression ran
86 tests in 2.165 seconds (85 passed, 1 opt-in live Claude test skipped);
`git diff --check` produced no whitespace diagnostics. The editor test runner
initially reported no discovered tests for the selected paths, so validation
used the repository's standard `unittest` commands instead.

The new untracked document was also checked with
`git diff --no-index --check /dev/null docs/rag-software-design-and-implementation.md`;
two Markdown hard-break trailing spaces were found and removed, then the check
was repeated without whitespace diagnostics.

A one-off Pylance `pylanceRunCodeSnippet` structural check using the project
Python 3.12.3 environment verified 78 local document links/headings, all 13 exact
comment-line anchors, and the expected flowchart/sequence Mermaid source blocks.
It compared all six changed Python ASTs with `git show HEAD:<path>` and confirmed
equality after excluding the intentionally corrected embedding class docstring.
No executable code was changed. Mermaid rendering was not exercised; no workspace
Mermaid parser was installed, and no diagram tooling dependency was added.

The generic editor problems tool returned no errors, but direct Pylance
`textDocument/diagnostic` calls reported four errors in unchanged executable
code: `reportArgumentType` for `next(query_embed(...))` and normalized-passage
tuple narrowing, plus `reportGeneralTypeIssues` for the inferred query vector
in `corpus.py`; and `reportArgumentType` for `Document(Path)` in `ingestion.py`.
The other four edited Python modules had no error diagnostics (the analyzer had
an informational unreachable-code notice). These existing type issues were not
fixed as part of this documentation/comment-only task; a clean project-wide type
check is not claimed.

No dependencies were installed. No live Claude call, new live embedding check,
security review, or real customer-material processing was performed.

## Known Limitations and Risks

- Privacy rules cover configured values and selected patterns, not all names, addresses, languages, OCR errors, or indirect clues. Review is a caller-supplied boolean/CLI confirmation, not an authenticated or immutable approval. Future callers must not bypass it or confuse a plain JSON text file with verifiable privacy approval.
- Phase 2 currently reviews standalone UTF-8 excerpts; it is not yet wired to phase 1 JSON passage selection or corpus retrieval. Phases 4 and 5 require explicit caller-provided local review callbacks and are not attended interactive workflows.
- Phase 4 is a Python service contract connected by the synthetic rehearsal service, not an interactive CLI or prompt/tool runner. Callers must deliberately select/minimize tender excerpts, implement an attended callback that shows original and sanitized text with local provenance, and pass through all relevant extraction warnings. The replay currently selects all extracted tender passages, including partial documents with warnings; it is not a production context-budget policy. Configured-pattern output checks are not complete re-identification detection.
- Phase 5 accepts candidate evidence grouped by requirement; it does not call `CorpusIndex.search` or manage retrieval thresholds. The mandatory assessment-review callback is the semantic evidence check; no automated entailment method or labeled evaluation set exists. A rejected or unsupported assessment is not returned as an accepted evidence matrix.
- Phase 6 renders validated objects supplied by the caller; it does not run phases 4/5, certify the privacy of indirect identifiers, or submit/approve a proposal. The caller must keep the output under company controls because resolved local source paths appear in citations. Markdown escaping protects formatting contexts, not confidential content.
- The Claude adapter and synthetic live-test harness are implemented, but provider terms, approved model selection, local API-key setup, and a live request have not been verified. No real content may be used before those approvals.
- Phase 7 currently provides a Python orchestration service and a synthetic fake-model replay, not a user-facing or attended review workflow. A failed run may leave parsed source artifacts but does not write a failure report; those partial artifacts remain sensitive and must be handled locally. Live-provider cost/latency, reference-output comparison, reviewer feedback, and BID go/no-go remain unrecorded.
- The normalized corpus has paths and unredacted text. SQLite, logs, CLI output, and local data files must not be sent wholesale to Claude or committed. File exclusion rules are not a complete data-loss prevention system.
- Re-indexing an identical document ID skips it; this is not full revision replacement, deletion, or metadata-update support. Approval of delivered proposals is an operator responsibility, not inferred from extraction status `parsed`.
- Vector retrieval currently ranks available candidates without a calibrated relevance cutoff. A returned neighbor is not proof of support or compliance; irrelevant/no-support cases still need evidence assessment.
- Raw SQL metadata-filter construction and the CLI error paths require integration coverage beyond existing tests; unit success is not an end-to-end guarantee. Improve touched paths when extending them, rather than treating the current baseline as production-certified.
- No approved representative corpus, reviewer-labeled real query set, security sign-off, API configuration, or live-provider validation has been recorded.

## Next Task: Complete the Phase 7 Approval Gate

Review the synthetic replay, then obtain documented provider/security/privacy and BID approval before arranging an attended rehearsal on specifically cleared material. Record reviewer feedback, comparison results, timing/cost evidence, and a go/no-go decision in company-approved records. Keep live provider execution and all customer material blocked until those prerequisites are satisfied. No later implementation phase is started by this checkpoint.

## Checkpoint History

- 2026-10-14: Established this handoff checkpoint after phases 0-3; re-ran 45 tests successfully. Added persistent repository instructions to update progress after subsequent phase work and corrected stale MCP guidance in the documentation index.
- 2026-10-14: Implemented Phase 4 review-gated requirement analysis, local source mapping, Claude Messages API adapter, strict structured-response checks, and an opt-in synthetic-only live test. Focused suite passed (13 tests); full suite passed (59 tests, 1 live test skipped). No live API request or real document use.
- 2026-10-17: Implemented Phase 5 evidence matching, strict citation/schema checks, gap/conflict rules, local privacy review, mandatory human assessment confirmation, and synthetic tests. Focused suite passed (14 tests); full suite passed (73 tests, 1 live test skipped). No API key or live request was needed.
- 2026-10-17: Implemented Phase 6 Markdown rendering, local citation labels, explicit review sections, Markdown/HTML text escaping, consistency validation, and a path-confined no-overwrite writer. Focused suite passed (8 tests); full suite passed (81 tests, 1 live test skipped). No API key, live request, or real customer material was used.
- 2026-10-17: Implemented Phase 7 local synthetic orchestration across ingestion, review-gated analysis, local retrieval/citation resolution, evidence matching, and Markdown drafting. Added versioned local analysis, evidence-matrix, and rehearsal-report artifacts plus a gated rehearsal runbook. Synthetic replay passed 5 focused tests; full-suite and final validation results are recorded below after completion. Attended BID/provider/security review and live processing remain blocked; no API key or `.env` placeholder was needed.
- 2026-10-19: Documented the as-built RAG design in `docs`, added 13 linked Python comments, and clarified target versus implemented API orchestration in related design documents. Focused retrieval and full offline regression passed with the live test skipped; verified documentation links and unchanged executable ASTs. Direct Pylance diagnostics exposed existing type errors, recorded above without unrelated fixes. Phase status and the next Phase 7 approval task remain unchanged.