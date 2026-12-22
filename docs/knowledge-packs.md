---
title: "Knowledge Packs"
description: "Verified file sizes, upload recommendations, canonical source authority, and recovery steps for Stunspot's Guide to Semantics, Semiotics, and Symbols."
---

# Knowledge Packs — Stunspot's Guide to Semantics, Semiotics, and Symbols

The repository separates public navigation from model-ingestion material.

- `docs/` contains GitHub Pages navigation and usage guidance.
- `knowledge-packs/by-report/` contains the **14 canonical source reports** (`355 KB` total).
- `knowledge-packs/compiled-packs/` contains the **4 recommended upload packs** (`356 KB` total).
- `knowledge-packs/omnibus/` contains the **1 whole-canon bundle** (`357 KB`).

**Canonical Source Authority:** Reports in [`knowledge-packs/by-report/`](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/by-report) are the authoritative source units. Files in `compiled-packs/` and `omnibus/` are deterministically generated packaging copies. If a compiled pack or omnibus ever disagrees with a source report, **the source report wins**. Do not index multiple packaging tiers into the same retrieval store unless your pipeline deduplicates cleanly.

For browser download without Git, grab the complete archive from the [Latest Release page](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/releases/latest).

---

## Recommended Default

Use the **compiled packs** unless you have a specific reason not to. They preserve the canon's four-volume structure while keeping upload count low (`4` files, `47 KB`–`142 KB` each).

Before uploading, check your platform's current file-size, file-count, retention, privacy, and context limits. Upload only the volumes relevant to your live task when possible.

---

## Pack Types

| Pack | Files | Total Size | Per-File Range | Best Use | Access |
|---|---:|---:|---:|---|---|
| **Compiled packs** | 4 | 356 KB | 47 KB – 142 KB | Recommended default for AI Projects, custom assistants, NotebookLM-style workspaces, and moderate-limit RAG setups. | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/compiled-packs) |
| **Source reports** | 14 | 355 KB | 18 KB – 56 KB | Canonical units for precise retrieval, selective upload, citation, editing, and source inspection. | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/by-report) |
| **Omnibus** | 1 | 357 KB | 357 KB | One-file import, local archive, whole-corpus search, or strong long-context/RAG systems that preserve heading structure. | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/tree/main/knowledge-packs/omnibus) |

---

## Volume-to-Pack Map

| Compiled Pack | Reports Included | File Size | Conceptual Role |
|---|---|---:|---|
| [Volume 1. A-E — Foundations of Representation, Meaning, and Evaluation](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/compiled-packs/knowledge-semantics-semiotics-and-symbols-volume-1-a-e-foundations-of-representation-meaning-and-evaluation.md) | A, B, C, D, E | 119 KB | Core SSI primitives: representation, signs, linguistic structure, concepts, grounding, evidence, and warrant (`A-REP`–`E-CWR`). |
| [Volume 2. F-J — Operating Domains of Meaning Construction](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/compiled-packs/knowledge-semantics-semiotics-and-symbols-volume-2-f-j-operating-domains-of-meaning-construction.md) | F, G, H, I, J | 142 KB | Contextual and cultural meaning: pragmatics, metaphor, discourse, narrative, social reality, myth, ritual, memes, and multimodal signs (`F-PCR`–`J-MMW`). |
| [Volume 3. K-L — Constraint, Instability, and Translation Layers](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/compiled-packs/knowledge-semantics-semiotics-and-symbols-volume-3-k-l-constraint-instability-and-translation-layers.md) | K, L | 48 KB | Ambiguity, polysemy, semantic drift, translation, domain transfer, and cross-cultural variance (`K-SNS`–`L-RES`). |
| [Volume 4. M-N — Failure Diagnosis, Manipulation, and Implementation](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/compiled-packs/knowledge-semantics-semiotics-and-symbols-volume-4-m-n-failure-diagnosis-manipulation-and-implementation.md) | M, N | 47 KB | Semantic pathology, manipulation, interpretive failure, knowledge infrastructure, metadata, provenance, selective lens routing, and assistant governance (`M-SPR`, Report N). |

---

## Use and Recovery

1. **Start with the smallest pack that covers your task** (for example, Volume 1 + Volume 4 for RAG citation governance, or all 4 compiled packs for full SSI coverage).
2. **Confirm complete upload** so no volume is rejected or silently truncated by your platform.
3. **Run a targeted retrieval probe** asking for a named report mechanism (such as Report E's 4-Prong Citation Support Test or Report M's Layer-of-Failure Map).
4. **Inspect the cited passage** before relying on a high-stakes conclusion.

If an upload fails or retrieval gets fuzzy, step down cleanly: **Omnibus (`357 KB`)** → **Compiled Packs (`47–142 KB`)** → **Source Reports (`18–56 KB`)**. If outputs turn overly bureaucratic, remind the model to obey Report N's Anti-Bureaucracy Rule and activate only 1–3 earned lenses.

For the complete loading loop, starter instruction, and troubleshooting guide, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Source Reports (`knowledge-packs/by-report/`)

These are the 14 canonical individual units (`18 KB`–`56 KB` each; `355 KB` total):

- [A. Reality, Representation & Abstraction](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/a-reality-representation-and-abstraction.md) (`18 KB`)
- [B. Sign-Relations, Codes & Semiosis](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/b-sign-relations-codes-and-semiosis.md) (`26 KB`)
- [C. Linguistic Structure & Compositional Meaning](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/c-linguistic-structure-and-compositional-meaning.md) (`27 KB`)
- [D. Concepts, Categories & Frames](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/d-concepts-categories-and-frames.md) (`26 KB`)
- [E. Reference, Grounding & Epistemic Validity — The Architecture of Warranted Semantic Action](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/e-reference-grounding-and-epistemic-validity.md) (`22 KB`)
- [F. Context, Intention & Pragmatic Inference](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/f-context-intention-and-pragmatic-inference.md) (`24 KB`)
- [G. Metaphor, Embodiment & Cognitive Models](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/g-metaphor-embodiment-and-cognitive-models.md) (`22 KB`)
- [H. Discourse, Narrative & Social Reality](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/h-discourse-narrative-and-social-reality.md) (`20 KB`)
- [I. Symbolic Culture, Myth, Ritual & Memetics](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/i-symbolic-culture-myth-ritual-and-memetics.md) (`56 KB`)
- [J. Multimodal Signs & Interface Symbolics](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/j-multimodal-signs-and-interface-symbolics.md) (`20 KB`)
- [K. Ambiguity, Polysemy & Semantic Drift](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/k-ambiguity-polysemy-and-semantic-drift.md) (`25 KB`)
- [L. Translation, Domain Transfer & Cross-Cultural Variance](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/l-translation-domain-transfer-and-cross-cultural-variance.md) (`22 KB`)
- [M. Semantic Pathologies, Manipulation & Interpretive Failure](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/m-semantic-pathologies-manipulation-and-interpretive-failure.md) (`22 KB`)
- [N. Knowledge Infrastructure, Artifacts & Assistant Governance — The Execution Layer of the Semantic-Semiotic Intelligence Canon](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/by-report/n-knowledge-infrastructure-artifacts-and-assistant-governance.md) (`24 KB`)

---

## Omnibus

- [Semantics, Semiotics, and Symbols Omnibus](https://github.com/Stunspot/stunspots-guide-to-semantics-semiotics-and-symbols/blob/main/knowledge-packs/omnibus/knowledge-semantics-semiotics-and-symbols-omnibus.md) (`357 KB`, 1 file)

---

## Loading Notes

- Preserve filenames and paths when possible; they encode report order and provenance.
- If your system supports metadata, store report code, title, volume, source path, and pack type.
- Prefer heading-aware chunking. The reports are structured so headings carry semantic scope.
- Use source reports for citation-sensitive work, compiled packs for general assistant improvement, and the omnibus for archival, local search, or high-capacity contexts.
