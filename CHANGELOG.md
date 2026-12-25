# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 12 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `M, N`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 91 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 14 source reports.
  - Converted 191 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`368 KB`), and the omnibus (`367 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive epistemic-hygiene, technical-accuracy, packaging, and architectural reconciliation pass across all 14 reports, compiled packs, omnibus, and repository metadata.

- **Repository & Packaging Hygiene:**
  - Removed duplicate `README - Copy.md` carrying obsolete `CC BY-NC-SA 4.0` license terms and removed internal non-public `COPY_CONTEXT.md`.
  - Fixed broken scheme-less `stunspot.com/#guides` link in `README.md`.
  - Restored complete file index and source-to-output mapping in `MANIFEST.md` and synchronized `manifest.json`, `CITATION.cff`, `STATUS.md`, and `docs/`.
  - Fixed copy-paste out-of-scope domain wording in `SECURITY.md` and corrected v1.0 changelog reference to removed `zenodo.json`.
  - Standardized compiled-pack and omnibus headings and deterministically regenerated all 4 compiled packs and the omnibus from the 14 canonical source reports with LF line endings.
- **Substantive Factual, Logical & Continuity Repairs (Reports A–N):**
  - Repaired factual, semiotic, linguistic, and legal errors across reports (including Report A's `W = 0.318` metric misuse; Report B's connotation/denotation slip, Eco s-code/Model Q distinctions, and citation-validity rule alignment; Report C's truncated `exists e` Davidsonian formula and factivity/projectivity/modality schema bugs; Report D's platypus-as-bird slip, FrameNet LU/FE conflation, and Nosofsky GCM formalization; Report E's French `chaque` leak, mangled Claim-Warrant Record template, WEP expansion, and evidence-level consistency; Report F's hallucinated `Dec 14` deixis date, wh-question presupposition classification, and liability-disclaimer speech-act type; Report G's typo and ungrounded Reddit/RSA artifacts; Report H's Volume II/III handoff contradiction and balanced anti-suspicion-theater calibration; Report I's prompt-spec wording polish and bibliography addition; Report J's inverted van Leeuwen auditory proxemics, stale June 2025 future tense, and assistant-operable vs. system-level MLLM controls; Report K's unannounced Uzbek `bosh` example, semantic-change table errors, and bifurcated drift tracking; Report L's obsolete pre-2016 French `cause` advice and modal-strengthening clinical example; Report M's `Interface Signics` typo, mislabeled Scenario 3 trap, and added Scenario 4 suspicion-theater contrast).
- **Citation Hygiene & Source Reconciliation:**
  - Purged unvetted Reddit, Scribd, AnswerOverflow esoteric manifold PDFs, hijacked government-mirror PDF links, duplicate arXiv entries, vendor-blog statistics, broken local-filename footnotes, and Google Docs export scars across the corpus.
  - Replaced noisy link dumps with curated, verifiable **Primary Anchor Bibliographies** across all 14 reports.
- **Execution-Layer Unification (Report N):**
  - Rebuilt Report N to explicitly unify all 13 preceding reports' artifacts (`A-REP` through `M-SPR`) into one three-tier runtime architecture, added the SSI Lens-Trigger Routing Matrix, and formally defined the Behavior Change Test.

## v1.0 — 2026-06-27

Initial public release of *Stunspot's Guide to Semantics, Semiotics, and Symbols*.

- Added 14 canonical source reports in `knowledge-packs/by-report/`.
- Added 4 compiled upload packs in `knowledge-packs/compiled-packs/`.
- Added 1 omnibus bundle in `knowledge-packs/omnibus/`.
- Added GitHub Pages navigation and usage guidance in `docs/`.
- Added citation and archival metadata via `CITATION.cff` and Zenodo DOI (`10.5281/zenodo.21039269`).
