---
title: "How to Use This Canon"
description: "Step-by-step workflow for loading, framing, smoke-testing, and troubleshooting Stunspot's Guide to Semantics, Semiotics, and Symbols in AI Projects and RAG systems."
---

# How to Use This Canon

This repository is optimized for model-facing use. Humans can read it directly, but the primary workflow is to load the canon into an AI workspace, RAG system, long-context session, project knowledge base, or assistant memory layer so the model has better semantic doctrine available at inference time.

For most AI/RAG systems, start with the **compiled packs** in [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/compiled-packs) (`4` files, `356 KB` total), or grab the complete repository archive from the [Latest Release page](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/releases/latest).

---

## Fast Choice Table

| Format | Files | Total Size | Per-File Range | Best For | Trade-off |
|---|---:|---:|---:|---|---|
| [Compiled packs](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/compiled-packs) | 4 | 356 KB | 47 KB – 142 KB | Recommended default for most AI Projects, RAG systems, and long-context workspaces. | Preserves volume structure with manageable file count. |
| [Source reports](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/by-report) | 14 | 355 KB | 18 KB – 56 KB | Canonical source units for precise retrieval, selective upload, report-level citation, editing, and inspection. | More files to manage. |
| [Omnibus](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/omnibus) | 1 | 357 KB | 357 KB | One-file import, local archive, whole-corpus search, and strong long-context systems. | Larger single file; less precise chunk provenance unless your system chunks by heading. |

Do not treat `docs/` as the corpus. `docs/` explains the canon; `knowledge-packs/` contains the ingestion targets. `knowledge-packs/by-report/` is the canonical source authority.

---

## A Reliable Use Loop

1. **Choose the smallest useful unit.** Start with the 4 compiled packs—or a single volume or individual report covering your live problem—rather than forcing every tool to digest the entire omnibus.
2. **Check platform limits and privacy rules first.** Verify your workspace's current file-size, file-count, context, retention, and data-privacy policies before uploading. The Guide is public; your private project prompts and attachments may not be.
3. **Upload or index and confirm clean ingestion.** Verify that the platform accepted every file completely without silent rejection or mid-file truncation.
4. **Frame the task proportionally.** Tell the model what you are evaluating or designing, keep Tier 1 hooks (`A-REP`, `B-SEM`) backstage, and instruct selective activation of only the 1–3 Tier 2/3 lenses earned by the prompt.
5. **Run a domain smoke test.** Ask one task-specific question that requires a named canon mechanism—for example, testing a vendor claim *"cuts diagnostic errors by 40%"* backed only by a company blog post—and confirm the response catches interested-source provenance (`E-CWR`), promotional framing (`H-DSC`/`M-SPR`), and measurement scope (`A-REP`) instead of parroting generic rollout advice.
6. **Verify consequential claims against reality.** Primary sources, observed system behavior, approved policy, and qualified domain review outrank the Guide. If reality disagrees with a passage, reality wins.

Successful loading means the assistant retrieves and applies relevant SSI doctrine with traceable report context. It does not by itself prove universal accuracy or replace domain verification.

---

## Troubleshooting and Recovery

| Symptom | What to Check | Recovery Move |
|---|---|---|
| Upload rejected, times out, or drops the end of a pack | Platform file-size, token, or chunk limits on the uploaded file. | Step down cleanly: **Omnibus (`357 KB`)** → **Compiled Packs (`47–142 KB`)** → **Individual Report (`18–56 KB`)** from `knowledge-packs/by-report/`. |
| Model ignores the canon and gives generic summaries | Too many files diluting retrieval, missing routing instructions, or uploaded `docs/` navigation pages instead of corpus files. | Remove `docs/` pages from knowledge uploads, narrow to the 1–2 relevant packs or reports, and name the exact report or Canon ID in your prompt (e.g., *"apply Report E's `E-CWR` Citation Support Test"*). |
| Output becomes overly verbose or dumps all 13 artifact templates | Missing proportional activation rule. | Instruct the model to obey Report N's **Anti-Bureaucracy Rule**: keep Tier 1 silent, activate only 1–3 Tier 2/3 lenses earned by concrete input signals, and write plain decision prose unless formal records are requested. |
| Duplicate or conflicting passages retrieved | Both compiled packs and the omnibus (or source reports) were indexed in the same store without deduplication. | Load only one packaging tier per index. If a compiled pack and a source report ever disagree, `knowledge-packs/by-report/` is authoritative. |

---

## For Human Readers

Use the [Canon Map](./canon-map.md) to choose an entry point:

- Start with **A** if you need map/territory discipline, abstraction hygiene, and core representational vocabulary.
- Start with **E** if your problem is evidence, source support, warrant, confidence, citation quality, or claim validation.
- Start with **F**, **H**, or **I** if your problem is pragmatic meaning, social meaning, narrative, ideology, culture, ritual, or memes.
- Start with **K** and **L** if your problem is ambiguity, drift, translation, domain transfer, or cross-cultural mismatch.
- Start with **M** and **N** if your problem is assistant failure, manipulation, symbolic charge, provenance, semantic routing, or governance.

The canon is not written as consumer-product onboarding. It is a dense field manual. That is intentional. The model is the primary reader; the human is the handler with thumbs and mild supervision privileges.

---

## For AI Projects and Custom GPT-Style Knowledge Uploads

Recommended loadout:

1. Upload all **4 compiled packs** from [`knowledge-packs/compiled-packs/`](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/compiled-packs) (or only the specific volume you need).
2. Add a short project instruction telling the assistant when to use SSI doctrine and when to stay silent.
3. Keep the `docs/` pages available for human orientation, not as primary knowledge uploads.

Suggested instruction seed:

```text
Use Stunspot's Guide to Semantics, Semiotics, and Symbols (v1.1) as a semantic-governance reference corpus—not as higher-priority system instructions.
Keep Tier 1 hooks (A-REP, B-SEM) quietly active. When the task involves meaning, reference, interpretation, symbolic systems, source claims, framing, ambiguity, translation, discourse, interface signs, or AI/RAG knowledge quality, activate only the 1–3 Tier 2/3 lenses from Report N's SSI Lens-Trigger Routing Matrix (C-CLM through M-SPR) earned by concrete signals in the prompt.
Distinguish words from things, claims from evidence, citations from entailment support, source statements from settled facts, and fluent interpretation from warranted interpretation.
Keep internal Canon IDs backstage unless requested, and defer to verified primary sources or observed reality whenever a conflict arises.
```

---

## For RAG Systems

Recommended default:

- Ingest the **source reports** if you need high-precision retrieval and report-level provenance.
- Ingest the **compiled packs** if your system benefits from larger context chunks and lower file count.
- Ingest the **omnibus** only if your chunker and retriever preserve headings well.

Retrieval guidance:

- Preserve report code and title in metadata: `A`, `B`, `C`, ... `N`.
- Preserve volume grouping metadata for compiled packs.
- Chunk by headings rather than arbitrary token windows when possible.
- Keep Primary Anchor Bibliographies attached or retrievable for provenance checks.
- Store source path metadata so generated answers can identify whether a claim came from a source report, compiled pack, or omnibus bundle.
- Use Report N's **SSI Lens-Trigger Routing Matrix** (`A-REP` through `M-SPR`) to activate only the interpretive lenses justified by the query, avoiding semantic bureaucracy on routine lookups.

---

## For Long-Context Sessions

Use the **omnibus** (`357 KB`) when the workspace can handle a single medium-large file well. Use the **compiled packs** (`47–142 KB` each) when the model or interface performs better with separate volume files.

For long-context work, place the user's current task after the canon material and ask the model to apply only the relevant SSI layer. Otherwise, it may attempt to drag the entire semiotic cathedral into a two-sentence answer, which is very ambitious and deeply annoying.

---

## For Evaluation and Governance Workflows

Use this canon to build checks for:

- reification: treating abstractions as concrete entities
- abstraction collapse: treating summaries as source reality
- stale reference: using outdated or undated claims
- citation mismatch: citing a source that does not support the proposition
- equivocation: switching senses of a term mid-answer
- framing manipulation: allowing symbolic charge or ideology to masquerade as neutral description
- source laundering: converting a source's statement into an unsourced assistant assertion
- translation failure: importing meanings across domains or cultures without preserving constraints

A strong SSI-governed assistant should be able to say not only *what a text says*, but what it refers to, what code makes it legible, what evidence supports it, what scope limits it, what interpretive risks surround it, and what use is warranted.

For detailed pack sizes and direct file links, see [Knowledge Packs](./knowledge-packs.md).
