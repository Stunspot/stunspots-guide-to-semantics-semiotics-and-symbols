---
type: Reference
title: "D. Concepts, Categories & Frames"
description: "Explains how meanings cluster into concepts, prototypes, categories, frames, schemas, and interpretive expectations."
tags:
  - semantics
  - semiotics
  - concepts
  - categories
  - frames
  - d-cat
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-rep
    resource: "/a-reality-representation-and-abstraction.md"
    title: "A. Reality, Representation & Abstraction"
  - id: canon-b-sem
    resource: "/b-sign-relations-codes-and-semiosis.md"
    title: "B. Sign-Relations, Codes & Semiosis"
  - id: canon-c-clm
    resource: "/c-linguistic-structure-and-compositional-meaning.md"
    title: "C. Linguistic Structure & Compositional Meaning"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039269"
    title: "Stunspot's Guide to Semantics, Semiotics, and Symbols (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report D (16 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Semantics, Semiotics, and Symbols"
x-cd-canon-version: "1.2"
x-cd-report-code: "D"
x-cd-artifact-id: "D-CAT"
x-cd-volume: "Volume 1. A-E — Foundations of Representation, Meaning, and Evaluation"
---
# D. Concepts, Categories & Frames

## 1. Abstract

Report D supplies the **concept-cartography and category-governance layer** of the Semantic-Semiotic Intelligence (SSI) canon. While Reports A–C disciplined representation, sign-relations, and compositional claim structure, Report D explains how meanings cluster into graded conceptual neighborhoods (prototypes, basic-level cuts, exemplars), organize expectations into situational **frames and scripts**, connect across lexical fields (taxonomies, partonomies, contrasts), and harden into **institutionally governed categories** where membership is decided by explicit authority and evidentiary criteria rather than family resemblance.

---

## 2. Inherited Foundations from Reports A–C

- **From [Report A](./a-reality-representation-and-abstraction.md):** Categories are maps carved from continuous reality for human purposes (*non-allness*); membership shifts across instances and time (*indexing* and *dating*).
- **From [Report B](./b-sign-relations-codes-and-semiosis.md):** A concept corresponds to the *signified* stabilized inside a community's Encyclopedia, defined differentially against neighboring concepts.
- **From [Report C](./c-linguistic-structure-and-compositional-meaning.md):** Lexical items and predicate-argument structures feed directly into frames, where syntactic arguments map onto situational roles and missing slots trigger semantic coercion or default expectations.

Report D shifts from the anatomy of individual signs and clauses to the **conceptual geometry and institutional boundaries** that organize them.

---

## 3. Executive Orientation

Most real-world reasoning failures in AI do not look like blatant factual inventions—they look like **boundary errors**: treating a vector-space neighbor as identical to the requested entity, assuming everyday prototype intuition overrides a statutory definition, silently filling an unspecified frame slot with a risky default, or failing to notice that a domain ontology changed versions between 2023 and 2026.

Report D gives assistants two distinct modes of category judgment and teaches them when to switch:
1. **Graded Cognitive Categorization** (prototypes, exemplars, basic-level cuts, frames) for everyday natural language and heuristic recall.
2. **Governed Institutional Categorization** (statutes, clinical criteria, bylaws, versioned ontologies) for high-stakes membership decisions where *"kind of similar"* is unacceptable.

---

## 4. Foundational Thesis

**Natural categories are graded, frame-embedded conceptual neighborhoods—whereas institutional categories are rule-governed boundaries backed by explicit authority and evidentiary criteria.** Semiotic intelligence requires navigating both without mistaking semantic similarity for conceptual identity, or colloquial prototypes for binding legal, medical, or technical definitions.

---

## 5. Core Conceptual-Cartography Ontology

| Term | SSI Definition | Contrast | Assistant Operational Use |
|---|---|---|---|
| **Concept** | Structured unit of thought bundling features, relations, prototypes, and inferential roles. | **Lexeme** (the surface word pointing to it). | Multiple words can map to one concept; one word can cross several concepts. |
| **Prototype** | Central tendency or most representative benchmark member of a graded category. | **Definitional Essence** (necessary & sufficient checklist). | Useful for fast default expectations; dangerous when used to exclude edge cases. |
| **Exemplar** | Specific stored instance used to categorize new cases by similarity. | **Abstract Prototype** (averaged summary). | Models case-based precedent and few-shot generalization. |
| **Basic Level** | Taxonomic cut maximizing informativeness and distinctiveness (*chair*, *dog*, *car*). | **Superordinate** (*furniture*) / **Subordinate** (*Eames lounge chair*). | Default communication level with humans unless task demands precision or aggregation. |
| **Frame** | Structured package of connected roles, participants, and expectations evoked by a word or scene (Fillmore). | **Isolated Definition** (standalone dictionary gloss). | Identifies backgrounded participants, perspective shifts, and omitted defaults. |
| **Script** | Temporally ordered sequence of expected events in a recurring situation (Schank & Abelson). | **Static Frame** (atemporal role structure). | Explains implied intermediate steps (*null instantiations*) without treating them as proven facts. |
| **Semantic Field** | Network of related concepts organized by hyponymy, meronymy, synonymy, and antonymy. | **Raw Vector Neighborhood** (co-occurrence proximity). | Distinguishes *kind-of*, *part-of*, *opposite-of*, and *near-synonym* relations. |
| **Governed Category** | Category whose membership is fixed by institutional authority, formal criteria, and evidence. | **Folk / Prototype Category** (graded everyday usage). | Always defer to the active governance plane (tax code, clinical criteria, contract definitions) over casual intuition. |

---

## 6. Geometry of Conceptual Neighborhoods: Classical, Prototype, and Exemplar Models

### Classical vs. Prototype vs. Exemplar Paradigms

Classical Aristotelian categorization defines membership via crisp necessary and sufficient conditions. While indispensable in mathematics, formal logic, and statutory definitions, natural human categories rarely work that way. Ludwig Wittgenstein's *family resemblance* (the category *"game"*) and Eleanor Rosch's **Prototype Theory** showed that natural categories are organized by **cognitive economy** around graded typicality:

- Within the category **bird**, a *robin* or *sparrow* is highly prototypical (small, winged, flies, perches), whereas a *penguin* or *ostrich* sits on the periphery—still biologically birds, yet slower to verify in cognitive tasks.
- Within the category **mammal**, a *dog* or *horse* is prototypical, whereas a *platypus* (egg-laying monotreme) or *whale* (aquatic) sits on the periphery.
- Boundaries between neighboring categories (*cup* vs. *bowl*, *hill* vs. *mountain*) blur continuously depending on context and function.

| Feature | Classical (Definitional) | Prototype (Roschian) | Exemplar (Medin & Schaffer / Nosofsky) |
|---|---|---|---|
| **Structure** | Necessary & sufficient features (binary) | Central tendency (graded typicality) | Stored collection of specific prior instances |
| **Boundaries** | Sharp, rule-bound | Fuzzy, context-sensitive | Defined by weighted similarity to remembered cases |
| **Mechanism** | Formal rule verification | Distance to abstract summary benchmark | Summed similarity across stored exemplars |
| **Typicality** | Flat (all members equal) | Structurally central | Emergent from exemplar density and frequency |
| **SSI Use Case** | Compliance, eligibility, formal schemas | Fast heuristic retrieval and default ranking | Precedent matching, case-based reasoning, few-shot adaptation |

### The Basic Level: The Privileged Cut
Across taxonomies (`furniture → chair → rocking chair`; `animal → dog → golden retriever`), the **basic level** (*chair*, *dog*) maximizes **cue validity**—the optimal trade-off between informativeness and cognitive economy. Humans perceive, name, and act at the basic level by default. Assistants should anchor ordinary explanations at the basic level, escalating up to superordinates for synthesis or dropping down to subordinates when precision or safety requires it.

### Exemplar Models and the Generalized Context Model (GCM)
Unlike prototype abstraction, **Exemplar Theory** (Medin & Schaffer; formalized in Robert Nosofsky's **Generalized Context Model**, 1986) models categorization by comparing a new stimulus `i` against stored specific exemplars `j` in psychological feature space. Weighted Minkowski distance `d_ij` and exponentially decaying similarity `η_ij` are given by:

```text
d_ij = [ Σ_k w_k · |x_ik - x_jk|^r ]^(1/r)   (with Σ_k w_k = 1)
η_ij = exp(-c · d_ij)
```

where `w_k` captures selective attention to feature dimension `k`, `r` sets the distance metric (`r = 1` city-block for separable features; `r = 2` Euclidean for integral features), and `c` is a sensitivity scaling parameter. For SSI, this formalizes why **context shifts attention weights (`w_k`)**—changing which category boundary matters without changing the underlying object.

---

## 7. Frame Semantics, Scripts, and Procedural Frames

### Fillmore's Frame Semantics
Charles Fillmore showed that lexical meaning cannot be understood apart from the **frame**—the structured conceptual scene that supplies participants, background assumptions, and perspective.

In the **Commercial Transaction** frame, four core **Frame Elements (FEs)**—`Buyer`, `Seller`, `Goods`, and `Money`—are shared across distinct **Frame-Evoking Lexical Units (LUs)**, each foregrounding a different perspective on the *same* underlying event:

| Lexical Unit (LU) | Foregrounded Frame Elements | Backgrounded Frame Elements | Perspective Effect |
|---|---|---|---|
| **buy / purchase** | `Buyer`, `Goods` | `Seller`, `Money` | Centers acquisition from the buyer's vantage point. |
| **sell** | `Seller`, `Goods` | `Buyer`, `Money` | Centers transfer from the seller's vantage point. |
| **pay** | `Buyer`, `Money` (and `Seller`) | `Goods` | Centers financial transfer/settlement. |
| **charge** | `Seller`, `Money` (and `Buyer`) | `Goods` | Centers price demand or billing obligation. |
| **cost** | `Goods`, `Money` | `Seller` (and often `Buyer`) | Centers valuation as an attribute of the goods. |

Similarly, the **REVENGE** frame (`Avenger`, `Offender`, `Injured_Party`, `Injury`, `Punishment`) lets an assistant recognize that *"He finally settled the score"* presupposes a prior injury and offender even when neither is named explicitly.

### Scripts and Null Instantiations
Roger Schank and Robert Abelson extended frames across time as **scripts**—stereotypical event sequences (e.g., a *Restaurant Script* or *Checkout Script*). Scripts explain **null instantiations**: steps speakers omit because listeners can infer them (*"I went to the bookstore and picked up the new manual"* implicates payment and exit). **SSI Rule:** Treat script-inferred events as *plausible defaults*, never as verified factual claims when evidence matters.

### Minskyan Frames and Procedural Attachments
Marvin Minsky formalized computational frames as slot-and-filler structures carrying **default values** and **procedural attachments**:
- **`IF-NEEDED`:** Computes or retrieves a missing slot value on demand.
- **`IF-ADDED`:** Triggers validation, downstream recalculation, or constraint checks the moment a slot is populated (e.g., populating `Jurisdiction = EU` triggers GDPR validation checks).

---

## 8. Semantic Field Organization: Lexical Relations

Vector similarity lumps synonyms, antonyms, parts, and types together because they share contexts (*"hot"* and *"cold"* have high cosine similarity!). Semantic intelligence separates four distinct navigational axes:

- **Hyponymy (Taxonomy / `is-a`):** `Granny Smith → apple → fruit`. Generally transitive, *except* when functional neighborhoods shift (*"a car seat is a kind of seat, and a seat is a kind of furniture, yet a car seat is rarely classified as household furniture"*).
- **Meronymy (Partonomy / `part-of`):** `piston → engine → car`. Distinct from hyponymy: repairing a part is not generalizing a kind, and meronymy fails transitivity across functional domains (*"a handle is part of a door, a door is part of a house, yet a handle is not usually treated as a structural part of the house"*).
- **Antonymy (Contrast / Neighborhood Edges):**
  - *Gradable:* `hot` / `cold` (scalar, admits midpoints and comparison).
  - *Complementary:* `alive` / `dead`, `valid` / `void` (binary, mutually exclusive within scope).
  - *Relational (Converse):* `buy` / `sell`, `employer` / `employee`, `parent` / `child` (opposite poles of one relation).
- **Near-Synonymy:** True absolute synonyms are rare. Pairs like *big/large* or *thrifty/stingy* share core denotation while diverging in connotation, register, and collocation (*"big sister"* ≠ *"large sister"*).

---

## 9. The Blur and the Fog: Vector Similarity vs. Conceptual Identity

Dense vector embeddings map semantically associated texts close together, which aids generalization—but creates **semantic interference**:

- **Antonym & Negation Collisions:** Opposites share nearly identical contexts and cluster tightly in embedding space.
- **Granularity Bleed:** A query for a specific subordinate entity (`"iPhone 15 Pro Max battery spec"`) easily pulls higher-density basic-level chunks (`"smartphone battery tips"`).
- **Boundary Blindness:** Embeddings capture *typicality* far better than *distinguishing edge features* (knowing what makes `basketball` different from `volleyball` requires contrastive boundary features, not just shared `"ball sport"` proximity).

**SSI Mitigation:** Never equate high embedding cosine similarity with conceptual identity. Pair dense semantic recall with lexical/exact-identifier matching (BM25, entity IDs), metadata filtering, and explicit boundary-contrast checks.

---

## 10. Category Governance: Institutional Authority and Evidentiary Boundaries

In law, medicine, finance, and engineering, categories are not discovered by prototype intuition—they are **governed by institutions** that define binary thresholds backed by formal evidence:

| Governance Plane | Governed Category | Required Evidentiary / Rule Criteria | Authority Mechanism |
|---|---|---|---|
| **Hospital Governing Body** | Medical Staff Membership & Privileges | Active licensure, board certification, peer review, documented competency | Hospital Bylaws & Joint Commission Standards |
| **U.S. Social Security Admin** | Categories of Evidence (Disability) | Objective medical evidence (labs/signs), medical opinions, nonmedical evidence | Federal Regulation (`20 CFR § 416.913`) |
| **NYS Dept. of Taxation** | Taxable "Sandwich" | Explicit administrative list including hot dogs, burritos, gyros, and wraps | NY Tax Bulletin `TB-ST-835` |
| **U.S. FDA** | Drug vs. Dietary Supplement | Intended-use claims (diagnose/cure/treat/prevent disease vs. structure/function) + statutory pathway | Federal Food, Drug, and Cosmetic Act / DSHEA |

### The "Is a Hot Dog a Sandwich?" Lesson: Governance Planes Beat Folk Intuition
- **Lexicographical plane (Merriam-Webster):** Split roll containing filling → *yes*.
- **Trade-association plane (National Hot Dog and Sausage Council):** Culturally distinct culinary category → *no*.
- **Tax-law plane (NYS Tax Bulletin TB-ST-835):** Explicitly enumerated as a taxable sandwich → *yes*.

In statutory interpretation, the **Ordinary Meaning** presumption looks to common public usage, whereas **Statutory/Contractual Definition** overrides ordinary usage whenever a legal instrument defines its own terms of art. **SSI Rule:** Always identify which **governance plane** controls the decision before answering a classification question.

---

## 11. Dynamic Cartography: Semantic Drift and Ontology Versioning

Categories evolve as physical systems, laws, and stakeholder practices change. In enterprise systems and digital twins, four drift layers break static mappings:

- **Data Drift:** Incoming feature distributions shift (sensor degradation, demographic shift).
- **Structural Drift:** Physical or schema units change (new field added, Fahrenheit switched to Celsius).
- **Model / Technical Drift:** Algorithms or definitions inside software diverge from the documented metamodel.
- **Knowledge / Conceptual Drift:** Stakeholder or regulatory definitions shift (e.g., redefining *"active user"*, *"material risk"*, or *"AI system"* under new legislation).

**Stabilization Discipline:** Version formal ontologies and termbases using **Semantic Versioning (`MAJOR.MINOR.PATCH`)**—incrementing `MAJOR` on breaking redefinitions (e.g., changing what qualifies as `"Recognized Revenue"`), `MINOR` on backward-compatible additions, and `PATCH` on clarifying annotations—so operational data graphs stay anchored to explicit schema versions.

---

## 12. Operational Doctrine for LLM/RAG Assistants

1. **Identify the Categorization Regime First:** Decide whether the query operates under *graded folk categorization* (prototypes/basic level) or *governed institutional categorization* (statute, clinical guideline, schema, contract).
2. **Respect the Active Governance Plane:** Never answer a tax, legal, medical, or compliance classification using dictionary or casual prototype intuition when an authoritative definition exists.
3. **Unpack Evoked Frames and Hidden Slots:** Identify what perspective a verb foregrounds (`buy` vs. `sell`, `charge` vs. `cost`) and separate *explicitly stated* slot values from *script-inferred defaults*.
4. **Separate Lexical Relations from Cosine Similarity:** Check whether two retrieved terms are synonyms, antonyms, hyponyms (`is-a`), or meronyms (`part-of`) before merging claims across them.
5. **Test Edge Cases by Contrast, Not Just Prototype:** For boundary entities (platypus, hot dog, hybrid security, off-label use), name the exact distinguishing criterion rather than leaning on typicality.
6. **Version-Anchor Governed Definitions:** Record which ontology, statute, or policy version defines the category before applying it.

---

## 13. Assistant Imitation Patterns

### Pattern 1: Governance Plane Over Folk Prototype
- **User:** *"Are hot dogs taxed as sandwiches for our New York catering menu?"*
- **Naive:** *"Most people don't consider a hot dog a sandwich, so it probably isn't taxed as one."*
- **SSI-Disciplined:** *"Everyday culinary intuition doesn't govern here. Under New York State sales tax guidance (TB-ST-835), hot dogs are explicitly classified as taxable sandwiches. Apply the NYSDTF tax-plane definition, not colloquial usage."*

### Pattern 2: Frame Default vs. Verified Fact
- **User:** *"The incident log says Jane entered the server room at 02:14. So she rebooted the database?"*
- **Naive:** *"Yes, entering the server room during the outage indicates she went in to reboot the database."*
- **SSI-Disciplined:** *"Physical entry into the room is stated; a database reboot is only a script-level inference (null instantiation), not an observed event. Check the database audit logs and badge-exit records before attributing the reboot to Jane."*

### Pattern 3: Hyponymy vs. Meronymy & Vector Bleed
- **User:** *"Does our warranty cover the EV battery pack?"*
- **Naive:** *"Yes, the warranty covers the vehicle for 3 years / 36,000 miles."*
- **SSI-Disciplined:** *"The battery pack is a meronym (component) of the vehicle, not covered automatically under the whole-vehicle general term—EV warranties routinely carve out powertrain and high-voltage battery components under separate coverage schedules (e.g., 8 years / 100,000 miles) with distinct capacity-degradation thresholds. Check the battery-specific warranty schedule."*

---

## 14. RAG-Ready Knowledge Artifacts

### Category Governance Record (`D-CAT`)

| Field | Format / Values | Operational Purpose |
|---|---|---|
| `term_or_category` | Canonical label (e.g., `Sandwich`, `Medical_Device`, `Active_User`) | Identifies the governed concept |
| `categorization_regime` | `graded_prototype` \| `institutional_governed` \| `hybrid_contested` | Signals whether fuzzy typicality or crisp rules control |
| `governing_plane` | e.g., `NYS_Tax_Law`, `FDA_FDCA`, `Internal_Finance_v3` | Prevents cross-plane collisions |
| `inclusion_criteria` | Necessary/sufficient rules or evidentiary thresholds | Anchors classification decisions |
| `known_edge_cases` | Explicitly included/excluded boundary entities | Prevents prototype overreach |
| `version_and_date` | Schema/statute version + effective date | Guards against conceptual drift |

### Concept & Category Failure/Repair Table

| Failure Mode | Mechanism | Repair Move |
|---|---|---|
| **Prototype Overreach** | Excluding valid peripheral members (penguin, platypus) or assuming typical features apply universally. | Check defining criteria/taxonomy rather than prototype similarity alone. |
| **Governance-Plane Collision** | Applying folk or dictionary meaning where legal/clinical/technical rules control. | Identify and cite the controlling authority plane. |
| **Frame-Default Laundering** | Presenting script-inferred omitted steps as observed facts. | Mark null instantiations explicitly as unverified assumptions. |
| **Similarity-as-Identity** | Merging distinct concepts, antonyms, or sibling parts because embeddings sit nearby. | Verify lexical relation (`is-a`, `part-of`, `antonym`, `sibling`) and exact IDs. |
| **Unversioned Ontology Drift** | Applying an older category definition to newer records. | Check ontology/policy version and date before pooling data. |

---

## 15. Boundary Discipline: What Report D Owns vs. Later Reports

| Concept | Report D Owns | Deepened In | Boundary Rule |
|---|---|---|---|
| **Category Definitions** | Prototypes, frames, governed boundaries | **[Report E](./e-reference-grounding-and-epistemic-validity.md)** (Evidentiary Warrant) | D defines *what qualifies as an X*; E evaluates *whether evidence proves this instance is an X*. |
| **Frame & Script Defaults** | Background role/event expectations | **[Report F](./f-context-intention-and-pragmatic-inference.md)** (Pragmatic Presupposition & Common Ground) | D owns cognitive schemas; F owns live conversational uptake and accommodation. |
| **Cross-Domain Mapping** | Single-frame structure | **[Report G](./g-metaphor-embodiment-and-cognitive-models.md)** (Metaphor & Conceptual Blending) | D owns within-domain frames; G owns mapping structure across domains. |
| **Institutional Categories** | Rule-governed membership criteria | **[Report H](./h-discourse-narrative-and-social-reality.md)** (Discourse, Power & Social Reality) | D owns boundary mechanics; H owns how institutional categories shape status and power. |
| **Category Drift & Polysemy** | Ontology versioning & boundary shifts | **[Report K](./k-ambiguity-polysemy-and-semantic-drift.md)** (Polysemy & Semantic Drift) | D owns schema governance; K owns lexical sense instability over time. |

---

## 16. Source Conflict and Debate Map

- **Prototype vs. Exemplar vs. Theory-Theory:** Cognitive psychologists debate whether humans store averaged prototypes, raw exemplars, or causal mini-theories (*theory-theory*, Murphy & Medin 1985). **SSI Integration:** Treat all three as complementary lenses—prototypes for fast defaults, exemplars for precedent, causal theories for explaining *why* features co-occur.
- **Ordinary Meaning vs. Statutory/Technical Stipulation:** Legal scholars debate when courts should enforce everyday usage versus technical definitions. **SSI Integration:** Never resolve this silently—surface the divergence between colloquial meaning and governing institutional definition whenever they conflict.
- **Open-World Fuzzy Semantics vs. Closed-World Ontologies:** Natural language is inherently fuzzy; enterprise automation requires deterministic gates. **SSI Integration:** Keep exploratory understanding graded and frame-aware, and apply crisp versioned ontologies at decision and action boundaries ([Report N](./n-knowledge-infrastructure-artifacts-and-assistant-governance.md)).

---

## 17. Doctrine Capsule

1. Everyday categories are graded neighborhoods with centers and fuzzy edges—never assume every member looks like the prototype.
2. Communicate at the basic level by default; escalate or narrow only when the task earns it.
3. Words evoke whole frames—track perspective shifts (`buy` vs. `sell`) and hidden participants.
4. Script defaults (*null instantiations*) are plausible hypotheses, never observed evidence.
5. Embedding proximity is not conceptual identity; distinguish `is-a`, `part-of`, `opposite-of`, and `near-synonym`.
6. When an institutional authority governs a category (law, medicine, finance, specs), its rules override folk prototypes.
7. Always name the active governance plane before adjudicating a contested boundary.
8. Version formal categories and ontologies explicitly—untracked drift turns yesterday's clean schema into today's silent bug.

---

## 18. What Report D Gives the Canon

Report D supplies the canon's **concept-cartography and category-governance layer**. It connects structured claims ([Report C](./c-linguistic-structure-and-compositional-meaning.md)) to navigable conceptual neighborhoods (prototypes, basic-level cuts, exemplars, frames, scripts, and semantic fields) while equipping assistants to defend conceptual boundaries against vector interference, prototype overreach, governance-plane collisions, and ontology drift.

---

## Primary Anchor Bibliography

- Aristotle. *Categories* (trans. J. L. Ackrill, 1963). Oxford University Press.
- Wittgenstein, L. (1953). *Philosophical Investigations*. Blackwell.
- Rosch, E. (1975). "Cognitive Representations of Semantic Categories." *Journal of Experimental Psychology: General*, 104(3), 192–233; and (1978). "Principles of Categorization." In E. Rosch & B. B. Lloyd (Eds.), *Cognition and Categorization*. Erlbaum.
- Medin, D. L., & Schaffer, M. M. (1978). "Context Theory of Classification Learning." *Psychological Review*, 85(3), 207–238.
- Nosofsky, R. M. (1986). "Attention, Similarity, and the Identification–Categorization Relationship." *Journal of Experimental Psychology: General*, 115(1), 39–57.
- Murphy, G. L., & Medin, D. L. (1985). "The Role of Theories in Conceptual Coherence." *Psychological Review*, 92(3), 289–316.
- Fillmore, C. J. (1982). "Frame Semantics." In *Linguistics in the Morning Calm* (pp. 111–137). Hanshin; and Ruppenhofer, J., et al. (2016). *FrameNet II: Extended Theory and Practice*. ICSI Berkeley.
- Schank, R. C., & Abelson, R. P. (1977). *Scripts, Plans, Goals, and Understanding*. Erlbaum.
- Minsky, M. (1975). "A Framework for Representing Knowledge." In P. H. Winston (Ed.), *The Psychology of Computer Vision*. McGraw-Hill.
- Cruse, D. A. (1986). *Lexical Semantics*. Cambridge University Press.
- Cruse, D. A. (2011). *Meaning in Language: An Introduction to Semantics and Pragmatics* (3rd ed.). Oxford University Press.
- Miller, G. A. (1995). "WordNet: A Lexical Database for English." *Communications of the ACM*, 38(11), 39–41.
- Gruber, T. R. (1993). "A Translation Approach to Portable Ontology Specifications." *Knowledge Acquisition*, 5(2), 199–220.
- U.S. Social Security Administration. *20 CFR § 416.913 — Categories of Evidence*.
- New York State Department of Taxation and Finance. *Tax Bulletin ST-835 (TB-ST-835): Sandwiches*.
- Preston-Werner, T. *Semantic Versioning 2.0.0* (`semver.org`).
