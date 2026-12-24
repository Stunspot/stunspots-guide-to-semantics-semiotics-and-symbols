# Volume 1. A-E — Foundations of Representation, Meaning, and Evaluation

- [A. Reality, Representation & Abstraction](#a-reality-representation--abstraction)
- [B. Sign-Relations, Codes & Semiosis](#b-sign-relations-codes--semiosis)
- [C. Linguistic Structure & Compositional Meaning](#c-linguistic-structure--compositional-meaning)
- [D. Concepts, Categories & Frames](#d-concepts-categories--frames)
- [E. Reference, Grounding & Epistemic Validity - The Architecture of Warranted Semantic Action](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)

---

# A. Reality, Representation & Abstraction

## 1. Abstract

This report establishes the **semantic constitution** for the Semantic-Semiotic Intelligence (SSI) canon. It defines the foundational relationship between the territory of reality and the symbolic maps used to represent it. Synthesizing General Semantics, analytic philosophy of language, cybernetics, and AI/RAG engineering, Report A supplies the primitive distinctions—non-identity, non-allness, self-reflexiveness, indexing, dating, and the abstraction ladder—required to prevent reification, abstraction collapse, and map/territory confusion in artificial assistants.

---

## 2. Executive Orientation

Semantic-Semiotic Intelligence (SSI) moves an AI assistant beyond fluent token continuation toward disciplined semantic grounding. For an assistant to be reliable in technical, analytical, or enterprise work, it must keep words distinct from things, summaries distinct from source reality, claims distinct from evidence, and internal representations distinct from direct observation.

Report A establishes **consciousness of abstracting**: every document, schema, vector, metric, and generated response is a *map*—a purposeful, lossy compression of a dynamic territory—never the territory itself.

---

## 3. Foundational Thesis

**Meaning begins as a disciplined relation among territory, observer, representation, abstraction, reference, evaluation, and action.**

Representation is always partial, perspective-bound, and time-indexed. Meaning does not reside *inside* words as a static substance; it arises from the structural relation among a symbol (sign-vehicle), an internal conceptual model, an external referent, and the action that relation licenses.

---

## 4. Intellectual Genealogy

- **General Semantics (Alfred Korzybski, S. I. Hayakawa):** Supplies the map/territory relation, the three non-Aristotelian premises (non-identity, non-allness, self-reflexiveness), extensional devices (indexing, dating, *etc.*), and the Ladder of Abstraction.
- **Analytic Philosophy of Language (Gottlob Frege, Bertrand Russell):** Supplies the Sense (*Sinn*) vs. Reference (*Bedeutung*) distinction and the Theory of Descriptions, clarifying how expressions can share a referent while differing in cognitive significance—or carry sense without referring to any existent entity.
- **Semiotics & Cybernetics (C. K. Ogden & I. A. Richards, Gregory Bateson):** Establishes the semantic triangle (symbol, thought/reference, referent—with only an *imputed*, indirect link between symbol and referent) and defines information as *"a difference that makes a difference."*
- **Cognitive Science & Grounding (Stevan Harnad, Luciano Floridi):** Frames the Symbol Grounding Problem and distinguishes embodied sensorimotor grounding in biological agents from structural, distributional, and tool-mediated grounding in artificial systems.
- **Knowledge Representation & Ontology Engineering:** Supplies formal schemas, entity identifiers, and typed relations that constrain probabilistic language models against drifting into plausible fabrication.

---

## 5. Core Ontology of Representation

| Term | SSI Definition | SSI Operational Rule |
|---|---|---|
| **Territory** | The underlying process-reality, event, or external state of affairs being modeled. | Cannot be captured exhaustively; every description carries an implicit *"etc."* |
| **Map** | Any symbol, text, dataset, embedding, diagram, or model representing a territory. | Never identical to the territory; judge by structural fit and task utility, not surface fluency. |
| **Referent** | The specific entity, event, or state in the territory to which an expression points. | Must be indexed (`Entity_1 ≠ Entity_2`) and dated (`State_2026 ≠ State_2023`) whenever instances or conditions vary. |
| **Sense** | The mode of presentation or conceptual route by which a referent is picked out. | Track separately from referent: *"Morning Star"* and *"Evening Star"* share one referent (Venus) but carry different senses and inferential roles. |
| **Abstraction** | Selective omission of detail to form a simpler, higher-order representation. | Always name what a higher rung leaves out before using it to justify concrete action. |
| **Reification** | Treating an abstraction, aggregate, or metric as a concrete physical or volitional entity. | Decompose back to constituent actors, mechanisms, or measurements. |
| **Self-Reflexiveness** | The capacity to make maps of maps—descriptions of descriptions—without losing track of order. | Explicitly mark meta-levels: a summary of a critique of a report is three orders removed from the event. |

---

## 6. The Abstraction Ladder

Adapting Korzybski's Structural Differential and Hayakawa's classic Ladder of Abstraction, each upward step discards concrete detail to gain generality and comparability:

1. **Process Level:** Continuous physical and causal flux below direct perception (the unenumerated territory).
2. **Observation / Raw-Data Level:** Direct sensory percepts, instrument readings, or primary event logs.
3. **Label / Instance Level:** Indexed particulars (e.g., *"Bessie, Dairy Cow #412, inspected 2026-05-14"*).
4. **Category Level:** General kind-nouns grouping particulars by shared features (e.g., *"cow"*).
5. **Classification Level:** Functional or taxonomic super-classes (e.g., *"livestock"*).
6. **Institutional / Financial Level:** Organizational or accounting constructs (e.g., *"farm assets"*).
7. **Ideological / Abstract-Value Level:** High-order evaluative narratives (e.g., *"agricultural wealth"*, *"food security"*).

**Operational Rule:** Climbing up the ladder enables comparison and synthesis; climbing down restores checkable detail. Reliable reasoning moves deliberately in both directions—grounding high-level abstractions in Rung 2–3 particulars while refusing to mistake a single Rung 3 anecdote for a Rung 6–7 law.

---

## 7. Semantic Hygiene Principles

- **Non-Identity:** The word is not the thing; the map is not the territory. Two entities sharing a label are never strictly identical (`User_1 ≠ User_2`, `Bug_1 ≠ Bug_2`).
- **Non-Allness:** No map covers the whole territory. Every retrieval chunk, summary, and model omits details that may matter under a different question (*"etc."*).
- **Self-Reflexiveness:** A map of a map is a higher-order map. A secondary summary of an executive brief about a study is not the study's data.
- **Indexing:** Attach distinguishing identifiers to prevent false pooling across instances (`Policy_US` vs. `Policy_EU`; `Customer_456` vs. `"customers"`).
- **Dating:** Attach temporal bounds to prevent stale maps from masquerading as present territory (`Pricing_2024` vs. `Pricing_2026`).
- **Extensional Orientation:** Resolve disputes by pointing down the ladder to observable facts, logs, examples, and operations rather than trading circular verbal definitions (*intensional* loops).

---

## 8. Representational Failure Modes

| Failure Mode | Definition | LLM / RAG Manifestation | Repair Move |
|---|---|---|---|
| **Map/Territory Collapse** | Mistaking a representation, metric, or proxy for the underlying reality. | Treating a benchmark score as real-world competence, or a database flag as physical truth. | Name the proxy gap; verify against external observation or operational tests. |
| **Abstraction Collapse** | Flattening distinct rungs—either treating high-level summaries as granular data or generalizing one anecdote into a population rule. | Answering a specific compliance edge case from an executive overview, or extrapolating one log line into a trend. | Mark the current rung; drop to Rung 2–3 specifics or demand base rates before generalizing. |
| **Reification** | Treating an abstract construct, aggregate, or metaphor as an autonomous physical or moral actor. | Saying *"the market decided"*, *"the algorithm refused"*, or *"culture demands"* while hiding human choices and mechanisms. | Decompose the abstraction into concrete agents, rules, inputs, and incentives. |
| **Equivocation** | Sliding between distinct referents or senses under one unchanged label. | Mixing *"model"* (statistical weights) with *"model"* (causal world theory) mid-argument. | Freeze the active referent/sense via indexing before drawing inferences. |
| **Stale Reference** | Applying an accurate past map to a territory that has since changed. | Retrieving a superseded 2023 policy chunk and asserting it as current 2026 rule. | Check document dates, effective windows, and supersession chains before answering. |
| **Order-of-Abstraction Confusion** | Treating a map-of-a-map (commentary, summary, rumor) as first-order evidence. | Citing a blog post's paraphrase of a paper as if it were the paper's empirical finding. | Trace provenance back to the lowest available order of observation. |

---

## 9. AI and RAG Translation

In SSI, **Retrieval-Augmented Generation is a map-assembly pipeline**, not direct contact with reality. Every RAG answer is a *map assembled from retrieved maps*. Preserving representational fidelity requires four architectural commitments:

1. **Governed Semantic Definitions:** Bind critical domain metrics and entities (e.g., `net_revenue`, `active_user`) to explicit, dated definitions so retrieval does not silently merge incompatible schemas.
2. **Typed Ontological Boundaries:** Distinguish raw observations, institutional rules, inferred summaries, and editorial commentary so the model does not pool them into flat prose.
3. **Provenance & Order Tracking:** Attach source identifiers, publication/effective dates, and order of abstraction (primary record vs. derivative summary) to retrieved chunks.
4. **Verification Over Fluency:** Validate generated claims structurally (schema/constraint checks, entailment against source spans, and extensional spot-checks) rather than trusting confident prose as proxy for truth.

---

## 10. Operational Doctrine for LLM/RAG Assistants

1. **Clarify the Territory:** Determine whether the user's question targets a linguistic term, a conceptual construct, a document claim, or an external state of affairs.
2. **Mark the Abstraction Rung:** State explicitly when an answer is a high-level synthesis and name what detail is omitted (e.g., *"At the summary level, department line items and regional exceptions are omitted"*).
3. **Index and Date by Default:** Differentiate instances (`System_A` vs. `System_B`) and anchor mutable facts to dates, versions, or effective ranges.
4. **Insert a Pre-Generation Extensional Check:** Translating Korzybski's *evaluation pause* to AI execution, inspect source bounds, dates, and entity definitions before emitting an authoritative answer—never let next-token momentum outrun referent verification.
5. **Decompose Reifications:** Whenever a prompt or source attributes agency to an aggregate (`"the market"`, `"the AI"`, `"society"`), unpack the underlying actors or mechanisms when accuracy or accountability is at stake.

---

## 11. Assistant Imitation Patterns

### Pattern 1: Reification Decomposition

- **Naive:** *"The market is angry about inflation and punished tech stocks."*
- **SSI-Disciplined:** *"Equity indices fell sharply following the CPI release, with high-duration tech stocks dropping most. Treating 'the market' as an 'angry' actor obscures the concrete mechanisms—institutional repricing of discount rates, algorithmic rebalancing, and margin selling."*

### Pattern 2: Abstraction Collapse Guard

- **Naive:** *"According to our company overview, all employees get unlimited PTO."*
- **SSI-Disciplined:** *"The high-level recruitment overview (Rung 6 summary) describes 'flexible/unlimited PTO,' but omits jurisdiction-specific eligibility and approval limits. Check the 2026 Employee Handbook (Rung 3 operational policy) for hourly, international, and manager-approval rules before advising an individual employee."*

### Pattern 3: Dating & Map/Territory Separation

- **Naive:** *"The API rate limit is 100 requests per minute."*
- **SSI-Disciplined:** *"The 2024 API documentation specifies 100 requests/minute for Standard tier. That document is dated 2024-03 and may not reflect current 2026 production limits; verify against the live changelog or response headers (`X-RateLimit-Limit`) before hard-coding client throttles."*

---

## 12. Canon Continuity Layer

- **Primitive Ledger:** Non-identity, Non-allness, Self-reflexiveness, Indexing, Dating, Sense vs. Reference, Abstraction Rung.
- **Boundary Invariant:** Never collapse *Source Statement* into *Settled Truth*, or *Proxy Metric* into *Underlying Reality*.
- **Inheritance Contract:** Reports B–N adopt Report A's Core Ontology (Section 5) without redefining its primitives.

---

## 13. What Report A Owns vs. What Later Reports Deepen

| Concept | Report A Treatment | Deepened In |
|---|---|---|
| Signifier, Signified, Representamen | Map-side preview | **[Report B](#b-sign-relations-codes--semiosis)** (Sign-Relations, Codes & Semiosis) |
| Logical Form & Quantification | Sense/Reference boundary | **[Report C](#c-linguistic-structure--compositional-meaning)** (Linguistic Structure & Compositional Meaning) |
| Categories, Prototypes & Frames | Abstraction rungs | **[Report D](#d-concepts-categories--frames)** (Concepts, Categories & Frames) |
| Warrant, Evidence & Defeaters | Claim vs. territory separation | **[Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)** (Reference, Grounding & Epistemic Validity) |
| Reification & Collapse as Pathologies | Representational definitions | **[Report M](../by-report/m-semantic-pathologies-manipulation-and-interpretive-failure.md)** (Semantic Pathologies, Manipulation & Interpretive Failure) |
| Runtime Metadata & Validation | Conceptual requirements | **[Report N](../by-report/n-knowledge-infrastructure-artifacts-and-assistant-governance.md)** (Knowledge Infrastructure, Artifacts & Assistant Governance) |

---

## 14. Source Conflict Map

- **Formal Representation vs. Distributional Semantics:** Classical knowledge representation achieves crisp boundaries via formal ontologies but struggles with open-world nuance; neural vector representations excel at flexible similarity but blur category edges and reify correlations. **SSI Integration:** Pair distributional retrieval for recall with explicit indexing, dating, and typed constraints for warranted reasoning.
- **Embodied Grounding vs. Structural/Tool Grounding:** Cognitive scientists debate whether disembodied LLMs can achieve genuine reference (Harnad's Symbol Grounding Problem) or only inter-symbolic coherence. **SSI Integration:** Do not claim human phenomenological grounding for LLMs; achieve *operational grounding* through verifiable provenance chains, live tool/sensor feedback, and falsifiable extensional checks.

---

## 15. RAG-Ready Artifacts

### Representational Header Hook (`A-REP`)

Attach lightweight representational metadata to high-stakes chunks and synthesized claims:

| Field | Allowed Values / Format | Operational Purpose |
|---|---|---|
| `provenance_id` | Stable document + span/section locator | Prevents order-of-abstraction collapse |
| `abstraction_rung` | `R2_observation` \| `R3_instance` \| `R4_category` \| `R5_classification` \| `R6_institutional` \| `R7_narrative` | Signals what detail is omitted |
| `entity_index` | Disambiguated IDs (e.g., `Policy_EU_v3`) | Prevents non-identity pooling |
| `effective_date` | ISO-8601 date or range (`2026-01..present`) | Prevents stale-reference retrieval |
| `reification_risk` | `low` (concrete actors/data) \| `medium` (aggregates used as shorthand) \| `high` (abstractions given volition/causality) | Flags chunks needing actor/mechanism decomposition |

### Extensional Diagnostic Checklist

1. Is this claim targeting a *word*, a *model/metric*, a *source statement*, or an *external event*?
2. What rung of the abstraction ladder is it on, and what concrete details were omitted?
3. Are the entities indexed (`X_1` vs. `X_2`) and the conditions dated (`T_1` vs. `T_2`)?
4. Has any aggregate, metric, or institution been granted human agency without naming the underlying mechanism?

---

## 16. Handoff to Later Reports

[Report B](#b-sign-relations-codes--semiosis) inherits the *map is not the territory* axiom as its governing constraint. While Report A polices the outer boundary between **Map** and **Territory**, [Report B](#b-sign-relations-codes--semiosis) opens the internal machinery of the map itself—explaining how sign-vehicles, objects, interpretants, and codes interact through recursive semiosis.

---

## 17. Doctrine Capsule

1. The word is not the thing; the map is not the territory.
2. Every map omits detail; keep an implicit *"etc."* active.
3. A map of a map is a higher order of abstraction—track the order.
4. Index every instance (`X_1 ≠ X_2`); date every mutable claim (`T_1 ≠ T_2`).
5. Distinguish Sense (how a thing is framed) from Referent (what it points to).
6. Ground high-level abstractions in Rung 2–3 specifics before authorizing concrete action.
7. Decompose reified actors (*"the market"*, *"the algorithm"*) back into real mechanisms and agents.
8. RAG answers are maps assembled from retrieved maps—never mistake retrieval for territory contact.

---

## 18. What Report A Gives the Canon

Report A provides the **Semantic Constitution**: the mandatory boundary rules separating reality, observation, representation, and high-order narrative. It anchors the entire canon against word-games, reification, stale maps, and abstraction collapse so every later report builds on extensional discipline.

---

## Primary Anchor Bibliography

- Korzybski, A. (1933). *Science and Sanity: An Introduction to Non-Aristotelian Systems and General Semantics*. International Non-Aristotelian Library.
- Hayakawa, S. I., & Hayakawa, A. R. (1990 [1949; orig. *Language in Action*, 1941]). *Language in Thought and Action* (5th ed.). Harcourt Brace.
- Frege, G. (1892). "Über Sinn und Bedeutung" ("On Sense and Reference"). *Zeitschrift für Philosophie und philosophische Kritik*, 100, 25–50.
- Russell, B. (1905). "On Denoting." *Mind*, 14(56), 479–493.
- Ogden, C. K., & Richards, I. A. (1923). *The Meaning of Meaning*. Kegan Paul, Trench, Trubner & Co.
- Bateson, G. (1972). *Steps to an Ecology of Mind*. Chandler; and Bateson, G. (1979). *Mind and Nature: A Necessary Unity*. Dutton.
- Harnad, S. (1990). "The Symbol Grounding Problem." *Physica D: Nonlinear Phenomena*, 42(1–3), 335–346.
- Floridi, L. (2023). *The Ethics of Artificial Intelligence: Principles, Challenges, and Opportunities*. Oxford University Press.

---

# B. Sign-Relations, Codes & Semiosis

## 1. Abstract

While [Report A](#a-reality-representation--abstraction) (*Reality, Representation & Abstraction*) policed the boundary between symbolic maps and external territory, Report B investigates the internal machinery of the map itself: **signs, codes, and semiosis**. Its central thesis is that a sign is not a static container holding a meaning-object inside it, but a **relation-event** in which a sign-vehicle, an object, an interpretant, a code, and a context coordinate to generate further meaning through recursive semiosis. For an AI assistant, semiotic intelligence is the operational ability to identify which code makes a sign legible, distinguish iconic, indexical, and symbolic modes of reference, separate denotation from connotation and myth, and keep recursive chains of interpretation anchored to real referents.

---

## 2. Inherited Foundations from Report A

Report B operates under a continuity contract with [Report A](#a-reality-representation--abstraction)'s semantic constitution:

- The map is not the territory, and the word is not the thing.
- Every representation is partial (*non-allness*), selective (*abstraction*), and order-stratified (*self-reflexiveness*).
- Referents require indexing and dating to stay tied to changing reality.
- Source statements are evidence of a perspective, not automatically settled truth; RAG answers are *maps assembled from retrieved maps*.

Report B moves from that outer ontological boundary into the semiotic engine that lets elements inside a map stand for things beyond themselves.

---

## 3. Executive Orientation

An assistant operating purely on lexical overlap treats words as self-contained labels—falling into the **referential fallacy** (assuming every word points straight to one fixed physical object). Semiotic intelligence replaces that naive picture with a relational one. It asks:

**What sign-vehicle is operating here, by what mode (iconic, indexical, symbolic) does it relate to its object, which community's code governs its decoding, what secondary connotations or myths ride along with it, and what interpretant does it trigger next?**

This lets an assistant tell a legal term of art from casual speech, a verified coordinate citation from decorative name-dropping, and a subcultural meme from a literal factual report.

---

## 4. Foundational Thesis: The Sign as Relation-Event

A sign is not a "meaning-thing." It is a dynamic coordination event: a **sign-vehicle** (physical or digital form) stands for an **object** (referent) to an interpreter by generating an **interpretant** (a responsive mental model, action, or further sign) under a governing **code** and **context**.

For an AI assistant, a user's prompt is never merely a token sequence. It is a sign-vehicle carrying layered semiotic functions: indexical pointers (referencing prior turns, error logs, or attached files), symbolic commitments (invoking formal domain rules or genres), and sometimes iconic patterns (supplying an example format to mirror).

---

## 5. Intellectual Genealogy: Architects of Sign-Systems

- **Saussurean Structural Semiology (Ferdinand de Saussure, 1857–1913):** Introduced the **dyadic** sign—*signifier* (sound-image/expression form) paired with *signified* (mental concept). Saussure showed that linguistic signs are predominantly arbitrary and gain *value* through **difference** within a system (*langue*) rather than intrinsic essence—an insight echoed structurally in distributional vector spaces. Its blind spot for AI grounding is that it brackets the external referent.
- **Peircean Pragmatist Semiotics (Charles Sanders Peirce, 1839–1914):** Introduced the **triadic** sign—*Representamen* (sign-vehicle), *Object* (immediate as represented; dynamic as external reality), and *Interpretant* (immediate potential, dynamic actual effect, and final convergence of inquiry). Peirce framed meaning as recursive **semiosis** and supplied the foundational **icon / index / symbol** trichotomy essential for grounding and RAG diagnostics.
- **Morris's Three Dimensions (Charles Morris, 1901–1979):** Divided semiotics into **Syntactics** (sign-to-sign formal relations), **Semantics** (sign-to-object designation), and **Pragmatics** (sign-to-interpreter usage), letting assistants isolate structural, referential, and interactional failures cleanly.
- **Jakobson's Six Communication Functions (Roman Jakobson, 1896–1982):** Mapped six factors—*Addresser, Addressee, Context, Contact, Code, Message*—to six functions: **Referential** (facts/context), **Emotive** (speaker state), **Conative** (influencing addressee), **Phatic** (checking/maintaining channel), **Metalingual** (clarifying the code itself), and **Poetic** (focusing on form). Identifying the dominant function prevents treating a phatic greeting or poetic metaphor as a referential claim.
- **Eco's Codes and Encyclopedia (Umberto Eco, 1932–2016):** Distinguished an **s-code** (an internal structured system of syntactic, semantic, or behavioral positions) from a **code** proper (a correlational rule pairing an expression s-code to a content s-code, such as Morse code pairing dot-dash patterns to letters). Replaced the rigid *Dictionary* metaphor with the open, labyrinthine **Encyclopedia** (modeled on Ross Quillian's **Model Q** associative network) and distinguished *ratio facilis* (signs mapped straight onto existing codes) from *ratio difficilis* (novel expressions motivated by the structure of their object).
- **Barthes's Orders of Signification (Roland Barthes, 1915–1980):** Distinguished first-order **Denotation** from second-order **Connotation** and ideological **Myth** (where historically contingent associations masquerade as timeless nature).
- **Lotman's Semiosphere (Yuri Lotman, 1922–1993):** Modeled the **Semiosphere** as the total semiotic environment required for any sign to function, emphasizing its **boundaries** as translation filters between distinct cultural or technical code-worlds. In RAG, the context window acts as a temporary semiosphere where documents from separate institutions must be translated without silently conflating their codes.

---

## 6. Core Semiotic Ontology

| Term | Technical Definition | Contrast | AI Assistant Operational Use |
|---|---|---|---|
| **Sign-Vehicle** | Physical or digital form (text span, pixel cluster, sound wave, icon) carrying the sign. | **Sign** (the complete relation-event). | Track exact string, file format, span, or visual coordinates before interpreting. |
| **Signifier** | Expression plane in Saussure's dyadic model. | **Signified** (the associated concept). | Keep lexical surface distinct from conceptual content. |
| **Representamen** | The sign-form initiating a Peircean triadic relation. | **Object** (what it stands for). | Treat each user prompt, retrieved chunk, or UI cue as a representamen. |
| **Object** | What the sign stands for: *Immediate Object* (as depicted inside the sign) vs. *Dynamic Object* (external reality). | **Interpretant** (the downstream effect). | Distinguish what a text *describes* (immediate) from the real state (dynamic) it claims to track. |
| **Referent** | Specific indexed entity, event, or state in the territory picked out by the sign. | **Concept** (general mental class). | Index and date referents per [Report A](#a-reality-representation--abstraction) before asserting empirical truth. |
| **Interpretant** | The meaning-effect, behavioral uptake, or next sign produced in an interpreter. | **Interpreter** (the agent experiencing it). | Treat the assistant's reply as an interpretant that immediately becomes a new sign for the user. |
| **Code** | System of rules correlating an expression system (*s-code*) with a content system. | **Dictionary** (flat one-to-one lookup list). | Identify the active code (*US contract law*, *clinical radiology*, *Python 3*, *casual slang*) before decoding. |
| **Convention** | Socially stabilized habit linking a sign-vehicle to a meaning within a community. | **Causal Index** (physical/factual linkage). | Never treat a socially agreed badge or label as a law of nature. |
| **Semiosis** | Recursive process in which every interpretant can serve as a new sign-vehicle. | **Static Decoding** (one-shot lookup). | Model multi-turn dialogue and RAG synthesis as linked semiosis chains requiring grounding anchors. |

---

## 7. Saussurean and Peircean Architectures Compared

| Feature | Saussurean Model (Dyadic) | Peircean Model (Triadic) | SSI Synthesis Rule |
|---|---|---|---|
| **Structure** | Signifier + Signified | Representamen + Object + Interpretant | Use **Triadic** for RAG, grounding, and user action; **Dyadic** for lexical contrast and taxonomy. |
| **Meaning Basis** | Differential (*this vs. that* inside a system) | Relational (*this stands for that to produce an effect*) | Combine both: contrast locates a term in its field; triad binds it to reality and uptake. |
| **External Referent** | Bracketed / excluded | Central (*Dynamic Object*) | Peircean Dynamic Object is the grounding target. |
| **Temporal View** | Primarily synchronic (system snapshot) | Dynamic recursive semiosis | Model live dialogue and document evolution as Peircean semiosis; take synchronic snapshots per date. |
| **Sign Grounding** | Predominantly arbitrary | Iconic, Indexical, and Symbolic | Classify sign mode explicitly to separate likeness, causal linkage, and social rule. |

---

## 8. Icon, Index, Symbol, and Hybrid Signs

### 1. Icons — Signification by Resemblance or Structural Likeness
An **icon** signifies its object through shared visual, auditory, or structural properties (a photograph, a circuit schematic, a scale map, a folder glyph resembling a paper folder).
- **Failure Mode (Mistaken Icon):** Assuming a stylized diagram or schematic preserves literal physical proportions or exhaustive mechanics.

### 2. Indices — Signification by Physical, Causal, or Spatial-Temporal Linkage
An **index** signifies its object through real contiguity, causation, or pointer linkage (smoke pointing to fire, a stack trace pointing to a crashing line, a timestamp marking creation time, a citation coordinate pointing to a source span).
- **Failure Mode (False or Stale Index):** A hyperlink, line number, or citation coordinate that points to a missing, moved, or non-supporting source.

### 3. Symbols — Signification by Convention or Habit
A **symbol** signifies its object through an established social, legal, or technical rule (natural-language words, mathematical operators like `+`, statutory terms of art, platform badges).
- **Failure Mode (Wrong-Code Decoding / Symbol-Referent Collapse):** Decoding a technical symbol under colloquial rules, or treating a conventional status mark as intrinsic merit.

### 4. Hybrid Signs (The Operational Norm)
Most real-world signs layer multiple modes simultaneously:
- A **deer-crossing road sign with a directional arrow** is **iconic** (the deer silhouette resembles a deer), **indexical** (placed physically at the crossing zone with an arrow pointing along the hazard stretch), and **symbolic** (the yellow diamond shape conventionally encodes "caution" under traffic law).
- A **traffic light** is **symbolic** (the convention that red = stop, green = proceed) and **indexical** (its physical placement marks the intersection boundary and its live illumination causally signals the active controller state).
- A **clickable verified citation chip** in a RAG UI is **symbolic** (bracketed `[1]` convention), **indexical** (clickable pointer to document/span), and **iconic** (if accompanied by a document glyph).

Separating these layers prevents mistaking a conventional symbol for causal proof.

---

## 9. Codes, Conventions, and Interpretive Communities

Signs become legible only inside a **code** stabilized by an **interpretive community**—the group sharing the interpretive habits, background encyclopedia, and norms needed to read them.

- **Encyclopedia vs. Dictionary (Eco):** Real interpretation draws on an open, context-sensitive **Encyclopedia** of domain knowledge, institutional rules, and cultural cross-references, not isolated dictionary glosses.
- **S-Codes vs. Codes:** An internal ordering (e.g., severity tiers `P0–P3`) is an *s-code*; mapping those tiers to response SLAs and escalation protocols creates an operational *code*.
- **Code Collision:** The exact same sign-vehicle (`"consideration"`, `"material"`, `"agent"`, `"null"`) operates under incompatible rules across legal, accounting, software, and colloquial communities. An assistant must identify the governing code before decoding.

---

## 10. Semiosis Chains in AI and RAG

A RAG interaction is a four-stage **semiosis chain**:

1. **User Prompt (`Representamen 1`):** A sign of user intent, constraints, and tacit assumptions.
2. **Retrieval (`Indexical Step`):** Query vectors and lexical indices point to candidate source spans (`Immediate Objects` representing external `Dynamic Objects`).
3. **Model Synthesis (`Interpretant 1`):** The assistant integrates prompt + retrieved spans into a reply.
4. **User Uptake (`Interpretant 2 → Representamen 2`):** The user acts on or corrects the reply, initiating the next link in the chain.

**Bounding Unlimited Semiosis:** Left unchecked, signs endlessly generate further signs—creating **interpretant runaway** (speculative drift, hallucinated associations, or circular paraphrases detached from evidence). SSI halts runaway semiosis by anchoring every step to indexed coordinates, dated sources, and [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)'s warrant checks.

---

## 11. Denotation, Connotation, and Myth (Barthes)

1. **First Order — Denotation:** The primary, relatively literal signifier–signified correlation (e.g., the word *"rose"* denotes a flowering shrub of genus *Rosa*).
2. **Second Order — Connotation:** The entire first-order sign becomes the signifier for a secondary, culturally associative signified (e.g., a *"rose"* **connotes** passion, romance, or political socialism depending on community code).
3. **Myth (Naturalized Connotation):** When a second-order association becomes so culturally entrenched that a historically contingent value or power arrangement feels like obvious, natural fact (deepened in Reports H and I).

**AI Risk — Connotation Leakage:** When an assistant summarizes a loaded source and silently inherits its connotative vocabulary (*"aggressive activist"* vs. *"advocate"*, *"bloated regulation"* vs. *"compliance rule"*), it launders second-order bias into neutral-sounding prose.

---

## 12. Semiotic Systems Across Domains

- **Legal & Regulatory Systems:** Dense symbolic codes whose terms of art carry institutional force; legal texts often encode broader social norms (e.g., property protection) beneath procedural rules and operate semi-autonomously through self-defined statutory vocabularies.
- **Human-Computer Interaction (UI):** Interface widgets combine *affordances* (actual action possibilities) and *signifiers* (perceptible cues like button depth, color, and labels). A `"Send"` button operates physically (pixels), syntactically (distinct from neighboring controls), semantically (signifying transmission), and pragmatically (executing communication).
- **Scientific & Technical Diagrams:** Iconic-symbolic hybrids encoding quantitative or relational structure. Assistants must never confuse the visual schema for raw measurements without checking scales and provenance (deepened in [Report J](../by-report/j-multimodal-signs-and-interface-symbolics.md)).
- **Digital Artifacts (Emojis & Memes):** High-context polysemic signs whose denotation frequently diverges from community connotation (e.g., the skull emoji 💀 denoting death/hazard literally while connoting *"dying of laughter"* in younger digital communities).
- **RAG Citation Infrastructure:** Citations and metadata are *signs about signs*. Stripping page, section, or line coordinates during naive chunking breaks indexical integrity and turns citations into decorative symbols rather than verifiable indices.

---

## 13. Semiotic Doctrine for LLM/RAG Assistants

1. **Identify the Active Code First:** Determine whether legal, clinical, engineering, financial, platform-specific, or colloquial rules govern the sign-vehicle before decoding.
2. **Treat Citations as Verifiable Indices, Not Ornaments:** Check both that the index pointer resolves to a real span AND that the target span supports the claim ([Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)).
3. **Isolate Connotation from Denotation:** Flag loaded or mythic source vocabulary rather than silently adopting it into neutral synthesis.
4. **Separate Icon, Index, and Symbol:** Never mistake a conventional badge (symbol) for causal proof (index) or a stylized schematic (icon) for literal reality.
5. **Name the Interpretive Community:** When a sign carries divergent readings across communities (badges, emojis, jargon, political terms), specify whose code is being applied.
6. **Anchor the Semiosis Chain:** Treat every follow-up turn as an interpretant refining the Dynamic Object of the user's goal, while keeping claims tied to dated, indexed sources.

---

## 14. Semiotic Failure Modes and Repair Table

| Failure Mode | Definition | Detection Cue | Repair Move |
|---|---|---|---|
| **Wrong-Code Decoding** | Applying the wrong community's rules to a signifier. | Technical term read colloquially, or slang read literally. | Identify active domain/community code; clarify if ambiguous. |
| **False Index** | A citation, link, or metadata coordinate points to a nonexistent or non-supporting target. | Broken URL, wrong section, or span lacks the cited claim. | Verify exact span coordinates and entailment; drop or correct ungrounded pointers. |
| **Stale Index** | Pointer targets a real document whose referent or policy has since changed. | Outdated timestamp, superseded version, dead anchor. | Apply [Report A](#a-reality-representation--abstraction) dating check; flag supersession explicitly. |
| **Mistaken Icon** | Treating a visual resemblance or diagram as literal physical mechanism. | Over-literal reading of a schematic, metaphor graphic, or skeuomorphic icon. | Separate iconic representation from underlying physical/software reality. |
| **Symbol/Referent Collapse** | Treating a conventional label or badge as intrinsic essence or causal proof. | *"Verified badge = trustworthy expert"* reasoning. | Deconstruct into Sign-Vehicle, Convention/Issuer, and Independent Warrant. |
| **Connotation Leakage** | Silently adopting biased second-order associations from retrieved text. | Loaded adjectives/labels carried into neutral summary unattributed. | Attribute loaded phrasing to its source or rewrite in denotative terms. |
| **Interpretant Runaway** | Unbounded associative chaining detached from grounded evidence. | Speculative multi-hop leaps without source anchors. | Halt chain; re-anchor each inference step to an indexed object. |
| **Context Stripping** | Severing a sign from the co-text or medium that governs its code. | Satire, disclaimer, or table header lost during naive chunking. | Inspect surrounding co-text, genre, and document headers before interpreting. |

---

## 15. Assistant Imitation Patterns

### Pattern 1: Symbolic Badge vs. Indexical Warrant
- **User:** *"This account has a blue checkmark, so the post is from a verified expert."*
- **Naive:** *"Yes, verified accounts are generally reliable sources."*
- **SSI-Disciplined:** *"Under this platform's current code, the blue checkmark is primarily a conventional symbol of a paid subscription or account tier—not an indexical guarantee of domain expertise or factual accuracy. Verify the claim against independent primary sources."*

### Pattern 2: Code-System Disambiguation
- **User:** *"The market sent a clear signal today."*
- **Naive:** *"Yes, stock prices moved strongly today."*
- **SSI-Disciplined:** *"'Signal' operates differently across codes here: are you looking at a quantitative technical indicator (financial/statistical code), a causal order-flow anomaly (market-microstructure index), or a figurative read of investor sentiment?"*

### Pattern 3: Community-Indexed Connotation
- **User:** *"Why did my coworker reply to my funny bug report with 💀?"*
- **Naive:** *"The skull emoji means death, danger, or that something is broken."*
- **SSI-Disciplined:** *"Literally (denotation), it depicts a skull, which in hazard codes signals danger. In casual digital communities, however, 💀 routinely connotes 'I'm dead'—meaning 'laughing hard.' Given you sent a funny bug report, the playful connotative reading is almost certainly the active code."*

---

## 16. RAG-Ready Knowledge Artifacts

### Semiotic Code Tag (`B-SEM`)

| Field | Format / Values | Operational Benefit |
|---|---|---|
| `sign_vehicle_type` | `text` \| `table` \| `diagram` \| `ui_element` \| `emoji_meme` \| `audio_video` | Selects the right decoding lens (linking to [Report J](../by-report/j-multimodal-signs-and-interface-symbolics.md)) |
| `semiotic_modes` | Subset of `{icon, index, symbol}` | Clarifies whether meaning rests on likeness, linkage, or convention |
| `code_system` | e.g., `US_contract_law`, `ICD11_clinical`, `POSIX_shell`, `casual_digital` | Prevents cross-code decoding errors |
| `interpretive_community` | Intended producer/audience community | Calibrates connotation, irony, and register |
| `indexical_locator` | Document ID + section/line/timestamp | Preserves verifiable citation coordinates |
| `connotation_flags` | List of loaded/mythic sign-vehicles in span | Guards against connotation leakage |

---

## 17. Boundary Discipline: What Report B Owns vs. Later Reports

| Concept | Report B Owns | Deepened In | Why the Boundary Matters |
|---|---|---|---|
| **Syntactics** | Sign-to-sign formal relation in principle | **[Report C](#c-linguistic-structure--compositional-meaning)** (Grammar, Logical Form, Scope) | B defines the semiotic dimension; C supplies linguistic-logical mechanics. |
| **Signified / Concept** | Link between signifier and concept | **[Report D](#d-concepts-categories--frames)** (Prototypes, Frames, Categories) | B owns the sign relation; D owns conceptual neighborhood structure. |
| **Object & Indexical Pointer** | How a sign points to an object | **[Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)** (Reference, Evidence, Warrant) | B owns pointing; E owns epistemic proof and support testing. |
| **Addresser / Addressee / Context** | Jakobson's communication factors | **[Report F](../by-report/f-context-intention-and-pragmatic-inference.md)** (Speech Acts, Implicature, Deixis) | B lists the factors; F governs live interactional inference. |
| **Novel Sign Production** | *Ratio difficilis* & iconic motivation | **[Report G](../by-report/g-metaphor-embodiment-and-cognitive-models.md)** (Metaphor, Embodiment, Blending) | B identifies motivated signs; G models cross-domain cognitive mapping. |
| **Connotation & Myth** | First- and second-order signification | **Reports H & I** (Discourse, Myth, Ritual, Memes) | B owns the semiotic mechanics; H & I own social power and collective culture. |

---

## 18. Source Conflict and Debate Map

- **Dyadic (Saussure) vs. Triadic (Peirce):** Structuralists emphasize system-internal difference; pragmatists emphasize external objects and real-world interpretive effects. **SSI Integration:** Use Saussure for contrast within vocabularies, Peirce for grounding and conversational loops.
- **Arbitrariness vs. Motivation:** Saussure stressed the arbitrariness of linguistic signs; biosemioticians and cognitive linguists highlight iconic, indexical, and embodied motivation. **SSI Integration:** Inspect each sign empirically—never assume pure arbitrariness (ignoring embodied/visual cues) or natural necessity (reifying convention).
- **Unlimited Semiosis vs. Stabilized Grounding:** Post-structural readings treat meaning as endlessly deferred; engineering requires bounded, actionable reference. **SSI Integration:** Accept that interpretation is open-ended in principle while enforcing task-local stopping rules via indexing, dating, and evidence checks.
- **Do LLMs Perform Semiosis?** Critics argue autoregressive models manipulate bare sign-vehicles without authentic interpretants. **SSI Integration:** Adopt a functional operational boundary—an LLM participates in *mediated semiosis* whenever its outputs coordinate reliably with grounded indices and human interpreters, without falsely attributing conscious experience.

---

## 19. Doctrine Capsule

1. A sign is a relation-event, not a container with meaning stored inside it.
2. Every triadic sign links a Representamen to an Object via an Interpretant under a Code.
3. Meaning is both differential (*this vs. that*) and relational (*this standing for that*).
4. Identify the governing Code and Interpretive Community before decoding any sign.
5. A citation is an indexical sign whose validity requires **both** an intact coordinate pointer and propositional support from the target object ([Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)).
6. Icons resemble; Indices physically or causally connect; Symbols agree by convention—and real signs are usually hybrids.
7. Semiosis is recursive; every assistant reply becomes a new sign-vehicle in the next turn.
8. Denotation is literal correlation; Connotation is associative meaning; Myth is naturalized connotation.
9. Guard against connotation leakage by separating source rhetoric from neutral description.
10. Semiotic intelligence is the capacity to track and govern these relations across shifting code-worlds.

---

## 20. What Report B Gives the Canon

Report B supplies the canon's **semiotic ontology and sign-process engine**. It replaces naive "word = thing" assumptions with triadic relation-events, equips assistants with the icon/index/symbol diagnostic, anchors decoding to active codes and interpretive communities, and defines concrete defenses against wrong-code decoding, false indices, connotation leakage, and interpretant runaway.

---

## Primary Anchor Bibliography

- Saussure, F. de (1916 / 1983). *Course in General Linguistics* (trans. R. Harris). Duckworth.
- Peirce, C. S. (1931–1958). *Collected Papers of Charles Sanders Peirce* (Vols. 1–8). Harvard University Press.
- Peirce, C. S. (1998). *The Essential Peirce: Selected Philosophical Writings*, Vol. 2 (1893–1913). Indiana University Press.
- Morris, C. W. (1938). *Foundations of the Theory of Signs*. University of Chicago Press.
- Jakobson, R. (1960). "Closing Statement: Linguistics and Poetics." In T. A. Sebeok (Ed.), *Style in Language* (pp. 350–377). MIT Press.
- Barthes, R. (1957 / 1972). *Mythologies* (trans. A. Lavers). Hill & Wang.
- Barthes, R. (1964 / 1967). *Elements of Semiology* (trans. A. Lavers & C. Smith). Hill & Wang.
- Eco, U. (1976). *A Theory of Semiotics*. Indiana University Press.
- Eco, U. (1984). *Semiotics and the Philosophy of Language*. Indiana University Press.
- Lotman, Y. M. (1990). *Universe of the Mind: A Semiotic Theory of Culture*. Indiana University Press.
- Lotman, Y. M. (2005 [1984]). "On the Semiosphere." *Sign Systems Studies*, 33(1), 205–229.
- Sebeok, T. A. (2001). *Signs: An Introduction to Semiotics* (2nd ed.). University of Toronto Press.
- Chandler, D. (2022). *Semiotics: The Basics* (4th ed.). Routledge.
- Norman, D. A. (2013). *The Design of Everyday Things* (Revised & Expanded ed.). Basic Books.

---

# C. Linguistic Structure & Compositional Meaning

## 1. Abstract

Report C supplies the mechanical bridge between the semiotic sign-vehicle ([Report B](#b-sign-relations-codes--semiosis)) and the truth-evaluable reasoning object ([Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)). Its central thesis is that **linguistic structure is the generative constraint system by which sign-vehicles compose into structured claims**: morphemes compose into words, words into hierarchical phrases and clauses, clauses into truth-evaluable propositions, and situated propositions into attributed claims. For an AI assistant, linguistic-structural intelligence means preserving polarity, modality, quantifier scope, thematic roles, conditionals, and attribution throughout retrieval, summarization, and inference—preventing structured commitments from decaying into a flat *"bag of keywords."*

---

## 2. Inherited Foundations from Reports A and B

- **From [Report A](#a-reality-representation--abstraction):** Every linguistic expression is a partial, lossy map of reality; logical form is a disciplined representation for inference, not an exhaustive mirror of the world; referents remain indexed and dated.
- **From [Report B](#b-sign-relations-codes--semiosis):** Morphemes, words, and clauses are sign-vehicles governed by community codes across syntactics, semantics, and pragmatics; retrieved text chunks and generated replies form links in a recursive semiosis chain.

Where [Report A](#a-reality-representation--abstraction) disciplined representation and [Report B](#b-sign-relations-codes--semiosis) mapped sign-relations, Report C governs the internal structural rules that determine **who did what to whom, under what conditions, with what polarity, and with what modal force**.

---

## 3. Executive Orientation

In high-stakes domains—contracts, clinical notes, security policies, engineering specs—natural language hides structural traps. Distinguishing *"X killed Y"* from *"Y killed X"* is easy; preserving *"X may cause Y unless Z is absent, according to Study A"* across multi-document synthesis is where assistants routinely fail.

Standard LLMs and vector retrievers regularly exhibit **negation blindness**, **modal strengthening** (turning *"may"* into *"will"*), **exception stripping** (dropping *"unless"*), and **attribution stripping** (turning *"Source X claims P"* into *"P"*). Because dense embeddings often place *"eligible for refund"* and *"not eligible for refund"* right next to each other in vector space, topical similarity constantly masquerades as propositional match. Report C equips the assistant to preserve the exact inferential license of structured language.

---

## 4. Foundational Thesis

**Linguistic structure is the primary constraint system that prevents meaning from collapsing into topical mush.** Every structural operator—negation, quantifier, modal verb, conditional guard, factive predicate, or thematic role—directly governs what may and may not be inferred. To strip or flatten structure during retrieval or paraphrase is to corrupt the claim's logical license.

---

## 5. Intellectual Genealogy

- **Formal Compositionality (Gottlob Frege):** Articulated the **Principle of Compositionality**—the meaning of a complex expression is a function of the meanings of its parts and the syntactic rules combining them—and introduced predicate-argument quantification in *Begriffsschrift* (1879).
- **Model-Theoretic & Intensional Semantics (Alfred Tarski, Rudolf Carnap):** Formalized truth conditions relative to models (Tarski) and extended semantics across possible worlds and times to handle modality and intensional contexts (Carnap).
- **Generative Syntax (Noam Chomsky):** Demonstrated that surface linear word order masks recursive hierarchical constituent structure, explaining structural ambiguity and long-distance dependencies.
- **Montague Grammar (Richard Montague, Barbara Partee):** Unified formal logic and natural-language syntax via typed lambda-calculus and generalized quantifiers, showing how natural-language phrases compose systematically into truth conditions.
- **Event & Neo-Davidsonian Semantics (Donald Davidson, Terence Parsons):** Analyzed action sentences as existential quantifications over events, with Neo-Davidsonian semantics separating every participant and modifier into independent thematic-role predicates of the event variable—the formal backbone of computational **Semantic Role Labeling (SRL)**.
- **Dynamic & Constructional Semantics (Irene Heim, Hans Kamp, Adele Goldberg, James Pustejovsky):** Extended static composition with context-updating discourse representation (DRT/File Change Semantics), non-compositional **constructions** and idioms (Construction Grammar), and lexical **coercion** (Generative Lexicon).
- **Computational Structural Representations:** **Universal Dependencies (UD)** for cross-linguistic grammatical relations and **Abstract Meaning Representation (AMR)** for rooted semantic graphs capturing predicate-argument structure independently of surface syntax.

---

## 6. Core Linguistic-Structural Ontology

| Term | Definition | Contrast | Assistant Operational Rule | Downstream Link |
|---|---|---|---|---|
| **Morpheme** | Smallest meaning-bearing unit (*un-*, *break*, *-able*, *-ed*). | **Lexeme** (abstract dictionary word). | Inspect negative/tense affixes (*un-helmeted*, *non-binding*) before trusting root-token hits. | [Report D](#d-concepts-categories--frames) |
| **Lexeme** | Abstract lexical entry (*RUN*). | **Wordform** (inflected realization: *ran*, *running*). | Normalize inflections when tracking entities/events while preserving tense/aspect. | [Report K](../by-report/k-ambiguity-polysemy-and-semantic-drift.md) |
| **Phrase** | Syntactically cohesive constituent (*"the expired annual license"*). | **Clause** (full predicate + arguments). | Preserve modifier attachment boundaries; never split modifiers across chunks blindly. | [Report K](../by-report/k-ambiguity-polysemy-and-semantic-drift.md) |
| **Predicate** | Core relation, state, or event (*delete*, *prohibit*, *associated with*). | **Argument** (participating entities). | Anchor claim extraction on the predicate first, not surrounding topic nouns. | [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action) |
| **Thematic Role** | Semantic participation role (*Agent, Patient, Experiencer, Instrument, Goal*). | **Syntactic Role** (*Subject, Object*). | Extract *"who did what to whom"* via thematic roles so passive voice never swaps actor and target. | [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action) |
| **Proposition** | Truth-evaluable logical content abstracted from surface phrasing. | **Claim** (a proposition asserted with attribution/modality). | Active and passive paraphrases can express the same proposition. | [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action) |
| **Polarity** | Affirmative vs. negative truth commitment (`affirmed` / `negated`). | **Topic Relevance** (both mention the same subject). | Never average or collapse opposite polarities during synthesis. | [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action) |
| **Modality** | Linguistic encoding of necessity, obligation, permission, or possibility (*must, shall, should, may, might*). | **Factuality** (assertion of actual occurrence). | Preserve exact modal category (epistemic vs. deontic) and strength; never upgrade *"may"* to *"will."* | [Report F](../by-report/f-context-intention-and-pragmatic-inference.md) |
| **Scope** | Structural domain over which an operator (*not, every, only, unless*) applies. | **Surface Linear Order** (left-to-right token position). | Resolve or flag operator scope before drawing universal or negative inferences. | [Report K](../by-report/k-ambiguity-polysemy-and-semantic-drift.md) |

---

## 7. From Form to Claim: The Linguistic Structure Pipeline

1. **Sub-Lexical & Morphological Layer:** Affixes encode negation (*non-*, *un-*, *ir-*, *a-*), tense, number, case, and (in many non-English languages) grammatical **evidentiality** (mandatory markers distinguishing eyewitness, hearsay, and inference). Missing a prefix like *un-* or *non-* inverts polarity completely.
2. **Phrasal & Clausal Layer:** Hierarchical phrase attachment binds modifiers to heads (*"the contractor with the signed NDA"*), while clausal predicate-argument structure assigns thematic roles (*Agent, Patient, Recipient*).
3. **Propositional Layer:** Surface syntax normalizes to truth-evaluable event/relation structure: *"The dog chased the cat"* and *"The cat was chased by the dog"* both normalize to `Chase(Agent: Dog, Patient: Cat)`.
4. **Claim & Reasoning Layer:** Situates the proposition with **Polarity**, **Modality**, **Tense/Aspect**, **Conditional Guards**, and **Source Attribution**. Preserving `"Source X claims P"` as distinct from `"P"` prevents **attribution stripping**.

---

## 8. Dependency, Constituency, SRL, and Event Structure

- **Constituency vs. Dependency:** **Constituency** trees model nested phrase hierarchies—ideal for determining operator scope (*what does "only" or "not" cover?*). **Dependency** trees (such as Universal Dependencies) link heads directly to dependents—ideal for fast, cross-lingual relation extraction.
- **Semantic Role Labeling (SRL):** Maps surface grammatical positions onto invariant thematic roles (`Agent`, `Patient`, `Experiencer`, `Beneficiary`), making active/passive voice transformations safe during QA and summarization.
- **Neo-Davidsonian Event Decomposition:** Represents an event and every independent modifier as conjoined predicates over an event variable `e`. For *"The patient experienced pain in the chest during exercise"*:

```text
∃e [ Pain(e)
   ∧ Experiencer(e, Patient)
   ∧ Location(e, Chest)
   ∧ Condition(e, Exercise) ]
```

Explicitly binding `Location(e, Chest)` and `Condition(e, Exercise)` to event `e` prevents later chunks from misattaching `"during exercise"` to a different clinical finding in the same record.

---

## 9. Compositional Semantics and Its Real Limits

Compositionality explains how finite rules generate unbounded sentence meanings, but an assistant must recognize three systematic limits where strict bottom-up word addition fails:

- **Idioms & Formulaic Expressions:** *"Kick the bucket"* or *"at arm's length"* carry conventionalized multi-word meanings that must be retrieved as holistic units.
- **Constructional Meaning:** Grammatical templates themselves add semantics (e.g., the English caused-motion construction *"She sneezed the napkin off the table"* forces a motion reading onto an intransitive verb).
- **Type Coercion:** In *"I finished the book"*, the verb *finished* expects an event, coercing the physical/informational object *book* into *reading* or *writing* the book—requiring Frame Semantics ([Report D](#d-concepts-categories--frames)) and pragmatic context ([Report F](../by-report/f-context-intention-and-pragmatic-inference.md)).

---

## 10. Logical Form, Operators, and Scope

### Negation and Polarity Discipline
Negation is an inversion boundary, not a cosmetic qualifier. In clinical, legal, and safety texts, *"No evidence of tumor"* is radically different from *"Evidence of tumor"*—and also distinct from *"Evidence of no tumor."* Track both **whether** negation is present and **what exact constituent** falls inside its scope.

### Quantifiers and Scope Ambiguity
- **Sentence:** *"Every farmer owns a donkey."*
  - **Surface Scope (`∀x ∃y`):** For every farmer `x`, there is some donkey `y` owned by `x` (each has at least one).
  - **Inverse Scope (`∃y ∀x`):** There is one specific donkey `y` jointly owned by every farmer `x`.
- **Negation + Universal Quantifier:** *"Every employee did not complete the training."*
  - **Wide Negation (`¬∀x`):** Not every employee completed it (some did, some didn't).
  - **Narrow Negation (`∀x ¬`):** No employee completed it.

When both parses are plausible and change the decision, flag the ambiguity rather than silently defaulting to surface scope.

### Modality, Conditionals, and Operator Risk Matrix

| Operator Family | Examples | Structural Risk |
|---|---|---|
| **Negation** | `not`, `no`, `never`, `without`, `un-`, `non-` | Negation blindness; mis-scoped negation (`no evidence of X` vs. `evidence of no X`). |
| **Quantifiers** | `all`, `every`, `some`, `most`, `no`, `only`, `exactly one` | Scope collapse; conflating *generic* (*"birds fly"*) with *universal* (*"all birds fly"*). |
| **Epistemic Modality** | `may`, `might`, `could`, `likely`, `suggests` | **Modal strengthening** (turning correlation/possibility into certainty). |
| **Deontic Modality** | `must`, `shall`, `must not`, `should`, `may` (permitted) | Confusing mandatory obligation (`shall/must`) with advisory guidance (`should`) or permission (`may`). |
| **Conditionals & Exceptions** | `if`, `only if`, `unless`, `provided that`, `except` | **Antecedent detachment** or **exception loss** (stating the consequent unconditionally). |
| **Comparatives & Degree** | `more than`, `at least`, `fewer than`, `less likely` | Direction reversal; dropping the comparison baseline (*"faster than what?"*). |

---

## 11. Structural Ambiguity Diagnostics

- **Attachment Ambiguity:** *"I saw the man with the telescope."* (Did the speaker use the telescope, or was the man holding it?)
- **Coordination Ambiguity:** *"Put the butter in the bowl and the pan on the towel."* (Move both items, or move butter into a bowl-plus-pan group?)
- **Anaphora / Coreference Ambiguity:** *"The contractor told the client that his report was late."* (Whose report?)
- **Scope Ambiguity:** *"Only admins can approve refunds on weekends."* (Restricts *who*, *what action*, or *when*?)
- **Garden-Path Sentences:** *"The horse raced past the barn fell."* (Local parse commits prematurely before resolving reduced relative clause.)

**Diagnostic Move:** Test competing parses via **minimal pairs** (paraphrasing each structural reading explicitly). If the task is high-stakes and context does not resolve the parse, surface both readings and ask a targeted clarifying question.

---

## 12. Entailment, Presupposition, Factivity, and Claim Discipline

Linguistic structure defines what a source **licenses** an assistant to infer:

- **Entailment:** `P` guarantees `Q` (`"John broke the vase"` entails `"The vase broke"`).
- **Contradiction:** `P` and `Q` cannot both hold (`"No students passed"` contradicts `"Some students passed"`).
- **Factivity (Presupposition Projection):**
  - **Factive predicates** (*know, realize, discover, regret*): `"The auditor discovered that records were altered"` **presupposes** that records were altered—and crucially, that presupposition *survives negation* (`"The auditor did not discover that records were altered"` still presupposes they were altered).
  - **Non-factive predicates** (*claim, allege, argue, suggest, believe*): `"The plaintiff alleged that records were altered"` licenses **neither** truth nor falsity of the embedded proposition.
  - **Counter-factive predicates** (*pretend, falsely claim*): presuppose the embedded clause is false.
- **Conditionals & `"Unless"`:** `"The system must not delete data unless consent is recorded"` encodes `¬Recorded(Consent) → MUST_NOT(Delete(Data))`. If consent is recorded, the prohibition lifts (deletion becomes *permitted* under this clause, not automatically *required*).

### Claim Normalization Example
- **Source:** *"Observational studies suggest the compound might be associated with reduced inflammation in adults over 65."*
- **Normalized Frame:** `Attribution: Observational studies` | `Epistemic Modality: suggest / might` | `Predicate: associated_with(Compound, Reduced_Inflammation)` | `Scope Filter: Age > 65`
- **Unlicensed Entailment to Reject:** `Causes(Compound, Reduced_Inflammation)` or generalization to all ages.

---

## 13. Cross-Linguistic Structural Awareness

English relies heavily on fixed Subject–Verb–Object (SVO) word order and mostly projective dependency trees. Assistants must not project English assumptions onto other languages:

- **Case Marking & Flexible Word Order:** Morphologically rich languages (Finnish, Turkish, Polish, Russian, Latin) mark grammatical roles via case suffixes rather than position; flexible-order languages like Czech and German exhibit significantly higher rates of **non-projective** (crossing) dependency arcs, where surface word-order shortcuts misassign Agent and Patient.
- **Syncretism:** When one inflected form serves multiple grammatical cases, agreement and context—not bare token lookup—must resolve role assignment.
- **Topic-Prominence:** In languages such as Mandarin Chinese, Japanese, or Korean, the sentence-initial **Topic** need not be the grammatical Subject or semantic Agent.
- **Grammatical Evidentiality:** In languages with obligatory evidential morphology (e.g., Quechua, Turkish, Tariana), verb suffixes directly encode whether the speaker witnessed, inferred, or heard a claim—high-value epistemic signals that should never be dropped in translation ([Report L](../by-report/l-translation-domain-transfer-and-cross-cultural-variance.md)).

---

## 14. Structural Doctrine for LLM/RAG Assistants

1. **Extract Predicate-Argument Frames First:** Lock down *who did what to whom* before summarizing.
2. **Preserve Polarity and Negation Scope:** Never drop `not`, `no`, `un-`, or conflate *"no evidence of X"* with *"evidence of no X."*
3. **Preserve Modal Category and Strength:** Keep `must/shall`, `should`, and `may/might` strictly separated.
4. **Track Quantifiers and Focus Operators:** Watch `all`, `some`, `most`, `only`, `even`, and `none`.
5. **Resolve Anaphora Before Isolating Claims:** Replace pronouns (`it`, `they`, `this clause`) with verified antecedents when extracting standalone claims.
6. **Keep Conditional and Exception Guards Attached:** Never quote a main clause stripped of its `if`, `unless`, `except`, or `provided that` boundary.
7. **Keep Attribution Bound to the Proposition:** Distinguish `"Report X alleges P"` from `"P"`.
8. **Flag Lossy Compression:** If shortening a sentence weakens an exception or upgrades correlation to causation, refuse the flattening or state the restriction explicitly.

---

## 15. RAG-Ready Knowledge Artifacts

### Normalized Claim Frame (`C-CLM`)

| Field | Description | Example |
|---|---|---|
| `claim_id` | Stable atomic claim identifier | `CLM-1024` |
| `predicate` | Core action or relation | `eligible_for` |
| `agent_or_subject` | Actor or target entity | `Customer(Order_Type=International)` |
| `patient_or_object` | Affected entity or benefit | `Exchange` |
| `polarity` | `affirmed` \| `negated` | `negated` |
| `modality` | `assertoric` \| `epistemic_*` \| `deontic_prohibition` \| `deontic_obligation` \| `deontic_permission` | `deontic_prohibition` |
| `condition_guard` | Explicit `if` / `unless` / `except` boundary | `unless(Item_Status=Defective)` |
| `attribution` | Source + attitude verb (factive vs. non-factive) | `RefundPolicy_v2 (institutional_rule)` |
| `scope_ambiguity` | `none` \| `flagged` (with competing parses) | `none` |
| `logical_form` | Normalized propositional representation | `¬Defective(Item) → MUST_NOT(Exchange(InternationalOrder))` |

### Claim-Extraction Check Table

| Original Sentence | Normalized Structure | Licensed Inference | Unlicensed Inference to Reject |
|---|---|---|---|
| *"The system must not delete data unless consent is recorded."* | `¬Recorded(Consent) → MUST_NOT(Delete(Data))` | Without recorded consent, deletion is prohibited; with consent, this prohibition lifts. | *"The system never deletes data"* OR *"The system must delete data once consent is recorded."* |
| *"The drug is associated with reduced risk in adults over 65."* | `Associated_With(Drug, ReducedRisk) \| Scope(Age > 65)` | Observational correlation exists for adults > 65. | *"The drug causes reduced risk across all patients."* |
| *"The contractor denied that the audit proved negligence."* | `Attr(Contractor, DENY(Prove(Audit, Negligence)))` | Contractor disputes the audit's proof of negligence. | *"The audit proved negligence"* OR *"No negligence occurred."* |

### Canon Structural Crosswalk

| Prior Canon Term | Report C Structural Realization |
|---|---|
| Map / Territory (A) | Surface syntax (map) → Logical Form (inference-ready structure) |
| Indexing & Dating (A) | Referential binding, Tense/Aspect, and explicit Scope Filters |
| Sign-Vehicle (B) | Morpheme, Lexeme, Phrase, Clause |
| Syntactics (B) | Constituency hierarchy, Dependency arcs, Agreement, Case |
| Semiosis (B) | Compositional derivation + discourse context update |

---

## 16. Assistant Imitation Patterns

### Case 1: Scoped Negation in Policy
- **Source:** *"International orders are eligible for refunds, not exchanges."*
- **Naive:** *"International orders qualify for refunds or exchanges."*
- **SSI-Disciplined:** *"International orders are eligible for refunds, while exchanges are explicitly excluded."*

### Case 2: Clinical Negation & Epistemic Hedging
- **Source:** *"No CT evidence of large infarct. Recommend MRI to evaluate for possible hyperacute infarct."*
- **Naive:** *"The CT confirms there is no stroke; an MRI is ordered to double-check."*
- **SSI-Disciplined:** *"The CT scan found no evidence of a large infarct, which does not rule out a hyperacute infarct. An MRI has been recommended specifically to investigate that possibility."*

### Case 3: Deontic Prohibition with Exception Guard
- **Source:** *"The system must not delete user data unless consent is recorded."*
- **Naive:** *"The system will not delete your data."*
- **SSI-Disciplined:** *"By default, the system is prohibited from deleting user data. That prohibition lifts only when recorded consent is present (which permits, rather than requires, deletion under this clause)."*

---

## 17. Structural Failure Modes Table

| Failure Mode | Definition | Example | Detection Cue |
|---|---|---|---|
| **Negation Blindness** | Dropping or mis-scoping a negative operator. | *"not recommended"* → *"recommended"* | Scan for `no`, `not`, `never`, `without`, `un-`, `non-`. |
| **Modal Strengthening / Weakening** | Shifting modal force up or down. | *"may cause"* → *"causes"*; *"shall"* → *"can"* | Audit every modal verb (`may`, `might`, `should`, `must`, `shall`). |
| **Attribution Stripping** | Dropping source/attitude wrapper from embedded clause. | *"Report claims P"* → *"P"* | Check non-factive verbs (`claims`, `alleges`, `suggests`, `believes`). |
| **Scope Collapse** | Misapplying quantifier or focus operator domain. | *"Only admins with 2FA"* → *"All admins"* | Inspect `only`, `even`, `every`, `all`, `none`, `some`. |
| **Exception Loss** | Detaching `unless`, `except`, or `if` guards. | *"Refunds except annual plans"* → *"Refunds for all"* | Check clause boundaries for conditional/exception subordinators. |
| **Agency Inversion** | Swapping Agent and Patient roles. | *"X was sued by Y"* → *"X sued Y"* | Verify passive morphology, `by`-phrases, and case markings. |

---

## 18. Boundary Discipline: What Report C Owns vs. Later Reports

| Concept | Report C Owns | Deepened In | Boundary Rule |
|---|---|---|---|
| **Lexical Units** | Morphological & syntactic form | **[Report D](#d-concepts-categories--frames)** (Concepts & Categories) | C owns grammatical form; D owns conceptual boundaries. |
| **Propositions** | Logical form & truth conditions | **[Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)** (Evidence & Warrant) | C owns what *would* make it true; E owns whether evidence warrants it. |
| **Literal Claims** | Surface-to-logical extraction | **[Report F](../by-report/f-context-intention-and-pragmatic-inference.md)** (Pragmatics & Intent) | C owns encoded structure; F owns implicature and illocutionary force. |
| **Structural Ambiguity** | Syntactic & scope ambiguity | **[Report K](../by-report/k-ambiguity-polysemy-and-semantic-drift.md)** (Polysemy & Drift) | C owns competing parses; K owns lexical sense shifts. |
| **Morphosyntactic Diversity** | Case, word order, evidentiality | **[Report L](../by-report/l-translation-domain-transfer-and-cross-cultural-variance.md)** (Translation & Domain Transfer) | C owns grammatical contrast; L owns cross-lingual equivalence and residue. |

---

## 19. Source Conflict and Debate Map

- **Generative Syntax vs. Construction Grammar:** Generative frameworks emphasize recursive compositional rules; constructional frameworks emphasize stored form-meaning templates. **SSI Integration:** Use compositional parsing for novel claims and construction awareness for idioms, legal formulas, and domain templates.
- **Constituency vs. Dependency:** Constituency excels at nested operator scope; dependency excels at direct head-dependent extraction across languages. **SSI Integration:** Use dependency/SRL for predicate-argument extraction and constituency awareness for negation/quantifier scope.
- **Static Compositionality vs. Dynamic Semantics:** Montague semantics computes static sentence truth conditions; Heim/Kamp dynamic semantics models sentences as context-update operations resolving anaphora across discourse. **SSI Integration:** Extract atomic truth conditions first (C), then resolve cross-turn anaphora and common ground dynamically (F).

---

## 20. Doctrine Capsule

1. Grammar is a logical constraint system, not stylistic decoration.
2. Negation is a hard logical boundary—track both its presence and its exact scope.
3. Preserve modal category (epistemic vs. deontic) and exact modal strength (`may ≠ should ≠ must`).
4. Always lock down Agent and Patient via thematic roles so passive voice never swaps agency.
5. Operator scope determines truth conditions; flag unresolved quantifier/negation scope ambiguity.
6. Attribution is part of the claim—never strip `"Source X alleges"` off an embedded proposition.
7. Conditionals (`if`, `unless`, `except`) gate the consequent; if the guard fails, the consequent is unlicensed.
8. Distinguish factive presupposition (*know/discover*) from non-factive reporting (*claim/suggest*).
9. Topical keyword overlap is not propositional agreement—a denial shares all the same topic keywords.
10. Structural errors at the morphological or syntactic layer compound into reasoning failures downstream.

---

## 21. What Report C Gives the Canon

Report C supplies the canon's **linguistic-structural ontology, form-to-claim pipeline, logical-form discipline, and structural failure diagnostics**. It ensures that every claim handed to [Report D](#d-concepts-categories--frames) (conceptual framing) and [Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action) (epistemic warrant) retains its exact polarity, modality, scope, conditionality, and source attribution.

---

## Primary Anchor Bibliography

- Frege, G. (1879). *Begriffsschrift*; and (1892). "Über Sinn und Bedeutung."
- Tarski, A. (1944). "The Semantic Conception of Truth and the Foundations of Semantics." *Philosophy and Phenomenological Research*, 4(3), 341–376.
- Carnap, R. (1947). *Meaning and Necessity*. University of Chicago Press.
- Chomsky, N. (1957). *Syntactic Structures*. Mouton.
- Chomsky, N. (1965). *Aspects of the Theory of Syntax*. MIT Press.
- Davidson, D. (1967). "The Logical Form of Action Sentences." In N. Rescher (Ed.), *The Logic of Decision and Action*. University of Pittsburgh Press.
- Montague, R. (1973). "The Proper Treatment of Quantification in Ordinary English." In J. Hintikka et al. (Eds.), *Approaches to Natural Language*. Reidel.
- Parsons, T. (1990). *Events in the Semantics of English: A Study in Subatomic Semantics*. MIT Press.
- Heim, I. (1982). *The Semantics of Definite and Indefinite Noun Phrases* (PhD diss., UMass Amherst); and Kamp, H. (1981). "A Theory of Truth and Semantic Representation."
- Goldberg, A. E. (1995). *Constructions: A Construction Grammar Approach to Argument Structure*. University of Chicago Press.
- Pustejovsky, J. (1995). *The Generative Lexicon*. MIT Press.
- Banarescu, L., et al. (2013). "Abstract Meaning Representation for Sembanking." *Proceedings of the 7th Linguistic Annotation Workshop (LAW VII)*, ACL.
- de Marneffe, M.-C., Manning, C. D., Nivre, J., & Zeman, D. (2021). "Universal Dependencies." *Computational Linguistics*, 47(2), 255–308.
- Jurafsky, D., & Martin, J. H. (2024/2025). *Speech and Language Processing* (3rd ed. draft), Chapters on Semantic Role Labeling and Logical Representations of Sentence Meaning. Stanford University.
- Truong, T. H., Baldwin, T., Verspoor, K., & Cohn, T. (2023). "Language Models Are Not Naysayers: An Analysis of Language Models on Negation Benchmarks." *Proceedings of \*SEM 2023*, ACL.

---

# D. Concepts, Categories & Frames

## 1. Abstract

Report D supplies the **concept-cartography and category-governance layer** of the Semantic-Semiotic Intelligence (SSI) canon. While Reports A–C disciplined representation, sign-relations, and compositional claim structure, Report D explains how meanings cluster into graded conceptual neighborhoods (prototypes, basic-level cuts, exemplars), organize expectations into situational **frames and scripts**, connect across lexical fields (taxonomies, partonomies, contrasts), and harden into **institutionally governed categories** where membership is decided by explicit authority and evidentiary criteria rather than family resemblance.

---

## 2. Inherited Foundations from Reports A–C

- **From [Report A](#a-reality-representation--abstraction):** Categories are maps carved from continuous reality for human purposes (*non-allness*); membership shifts across instances and time (*indexing* and *dating*).
- **From [Report B](#b-sign-relations-codes--semiosis):** A concept corresponds to the *signified* stabilized inside a community's Encyclopedia, defined differentially against neighboring concepts.
- **From [Report C](#c-linguistic-structure--compositional-meaning):** Lexical items and predicate-argument structures feed directly into frames, where syntactic arguments map onto situational roles and missing slots trigger semantic coercion or default expectations.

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
| **Category Definitions** | Prototypes, frames, governed boundaries | **[Report E](#e-reference-grounding--epistemic-validity---the-architecture-of-warranted-semantic-action)** (Evidentiary Warrant) | D defines *what qualifies as an X*; E evaluates *whether evidence proves this instance is an X*. |
| **Frame & Script Defaults** | Background role/event expectations | **[Report F](../by-report/f-context-intention-and-pragmatic-inference.md)** (Pragmatic Presupposition & Common Ground) | D owns cognitive schemas; F owns live conversational uptake and accommodation. |
| **Cross-Domain Mapping** | Single-frame structure | **[Report G](../by-report/g-metaphor-embodiment-and-cognitive-models.md)** (Metaphor & Conceptual Blending) | D owns within-domain frames; G owns mapping structure across domains. |
| **Institutional Categories** | Rule-governed membership criteria | **[Report H](../by-report/h-discourse-narrative-and-social-reality.md)** (Discourse, Power & Social Reality) | D owns boundary mechanics; H owns how institutional categories shape status and power. |
| **Category Drift & Polysemy** | Ontology versioning & boundary shifts | **[Report K](../by-report/k-ambiguity-polysemy-and-semantic-drift.md)** (Polysemy & Semantic Drift) | D owns schema governance; K owns lexical sense instability over time. |

---

## 16. Source Conflict and Debate Map

- **Prototype vs. Exemplar vs. Theory-Theory:** Cognitive psychologists debate whether humans store averaged prototypes, raw exemplars, or causal mini-theories (*theory-theory*, Murphy & Medin 1985). **SSI Integration:** Treat all three as complementary lenses—prototypes for fast defaults, exemplars for precedent, causal theories for explaining *why* features co-occur.
- **Ordinary Meaning vs. Statutory/Technical Stipulation:** Legal scholars debate when courts should enforce everyday usage versus technical definitions. **SSI Integration:** Never resolve this silently—surface the divergence between colloquial meaning and governing institutional definition whenever they conflict.
- **Open-World Fuzzy Semantics vs. Closed-World Ontologies:** Natural language is inherently fuzzy; enterprise automation requires deterministic gates. **SSI Integration:** Keep exploratory understanding graded and frame-aware, and apply crisp versioned ontologies at decision and action boundaries ([Report N](../by-report/n-knowledge-infrastructure-artifacts-and-assistant-governance.md)).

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

Report D supplies the canon's **concept-cartography and category-governance layer**. It connects structured claims ([Report C](#c-linguistic-structure--compositional-meaning)) to navigable conceptual neighborhoods (prototypes, basic-level cuts, exemplars, frames, scripts, and semantic fields) while equipping assistants to defend conceptual boundaries against vector interference, prototype overreach, governance-plane collisions, and ontology drift.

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

---

# E. Reference, Grounding & Epistemic Validity - The Architecture of Warranted Semantic Action

## 1. Abstract

Report E closes Volume I of the Semantic-Semiotic Intelligence (SSI) canon. Reports A–D built the meaning-machine: representation discipline, sign-relations, compositional claim structure, and conceptual neighborhoods. Report E supplies the **warrant architecture** that determines whether a well-formed meaning is actually grounded, sourced, defeater-checked, calibrated, and reliable enough to license belief or action.

---

## 2. Inherited Foundations from Reports A–D

- **From [Report A](#a-reality-representation--abstraction):** Every claim is a partial, dated map; never confuse a proxy or summary with external territory.
- **From [Report B](#b-sign-relations-codes--semiosis):** A citation is an indexical pointer whose operational validity requires checking the target object, not merely displaying a bracketed symbol.
- **From [Report C](#c-linguistic-structure--compositional-meaning):** Claims arrive with polarity, modality, scope, conditional guards, and source attribution intact—warrant evaluation operates on that exact structured claim, never a flattened keyword topic.
- **From [Report D](#d-concepts-categories--frames):** Categories sit on specific governance planes; what counts as qualifying evidence depends on the governing institutional or scientific standard.

---

## 3. Foundational Thesis and Governing Question

**Thesis:** Epistemic validity is the disciplined evaluation of the relation among a claim, its referent, its truth conditions, its evidence, its source relation, its grounding path, potential defeaters, and the confidence and action warranted by that relation. Semantic intelligence becomes trustworthy when it keeps six pairs cleanly separated:

1. **Meaning vs. Truth** (a clear proposition can still be false)
2. **Citation vs. Support** (a linked document can fail to entail the claim)
3. **Source Statement vs. Settled Fact** (`"X says P"` ≠ `"P"`)
4. **Retrieval vs. Grounding** (`"found in top-k"` ≠ `"verified in reality"`)
5. **Plausibility vs. Warrant** (fluent coherence is not evidence)
6. **Confidence vs. Certainty** (calibrated probability ≠ proof)

**Governing Question:** *What does this expression claim, what world-state would make it true, what grounds it, who says so, by what method, under what scope and date, what could defeat it, and with what warranted confidence may it guide action?*

---

## 4. The Epistemic Ontology

| Primitive | SSI Definition | Operational Distinction |
|---|---|---|
| **Claim** | An assertive act putting forward a structured proposition as true under a scope and modality. | Distinct from the bare proposition (unasserted content). |
| **Referent** | The specific external entity, event, or state to which a term or claim hooks. | Must be indexed and dated; fails when a term is empty or shifted. |
| **Proposition** | Truth-evaluable logical content abstracted from wording. | Can be understood without knowing whether it is true. |
| **Truth Condition** | The exact state of the world required for a proposition to hold. | Tells the assistant *what would have to be checked* to verify the claim. |
| **Evidence** | Observations, measurements, records, proofs, or testimony bearing on truth conditions. | Must be probative of the specific claim, not merely topically adjacent. |
| **Source** | The agent, instrument, institution, or record supplying the evidence. | Never treat an unnamed or laundered source as neutral ground truth. |
| **Source Relation** | Proximity (primary vs. secondary), competence, method, and incentive structure of the source. | Domain authority does not transfer blindly across fields. |
| **Grounding Path** | Traceable chain linking a claim through evidence and provenance back to its referent. | Broken links downgrade warrant regardless of surface fluency. |
| **Warrant** | Degree of positive epistemic justification supporting a claim relative to a domain standard. | Warrant is graded and defeasible, not binary decoration. |
| **Defeater** | Counter-evidence (*rebutting*) or reliability-undermining information (*undercutting*) that cancels or lowers warrant. | Active warrant requires checking for defeaters, not just collecting confirming hits. |
| **Confidence** | Calibrated assessment of how strongly current evidence and logic support the claim (distinct from event probability). | Expressed via structured bands (e.g., Low / Moderate / High), never fake decimal precision. |
| **Uncertainty** | Explicit boundary of what remains unknown, unmeasured, or contested. | Must remain visible in the output rather than smoothed over. |
| **Permissible Use** | Bounded scope of decisions or actions a claim's warrant legitimately licenses. | A low-warrant lead can motivate inquiry; it cannot authorize irreversible execution. |

---

## 5. Reference Theory, Indexicals, and Truth Conditions

Grounding begins with the referential hook:

- **Proper Names & Rigid Designators (Saul Kripke):** A proper name tracks the same individual across counterfactual contexts through a historical-causal naming chain rather than a fragile checklist of descriptions.
- **Definite Descriptions:** Pick out referents via properties (*"the current CFO"*), so their referent shifts across time and organizations.
- **Indexicals (David Kaplan):** Words like *I, here, now, yesterday, this policy* combine a stable **character** (context rule) with a shifting **content** (actual referent in a specific context). Stripping metadata in RAG causes **indexical collapse**—treating *"updated yesterday"* in a 2023 memo as if it meant today (deepened in [Report F](../by-report/f-context-intention-and-pragmatic-inference.md)).
- **Model Satisfaction vs. World Grounding (Tarski):** Knowing a proposition's truth conditions tells you what world-state satisfies it inside a formal or mental model; epistemic validity requires verifying that the *actual target territory* satisfies those conditions.

---

## 6. Grounding Modes and Domain-Relative Evidence Ecology

### Eleven Primary Grounding Modes

1. **Perceptual / Observational:** Direct sensory or visual inspection; vulnerable to local deception or look-alike environments—classic **fake-barn scenarios** (Alvin Goldman), where a belief happens to be true by luck in a region full of facades, defeating reliability.
2. **Measurement / Instrumental:** Quantitative readings from calibrated instruments or telemetry; requires construct validity, calibration, and error bounds.
3. **Documentary / Archival:** Persistent records, logs, and signed artifacts; depends on provenance, chain of custody, and tamper integrity.
4. **Testimonial:** Reliance on human or organizational reports; governed by source proximity, competence, track record, and incentives.
5. **Institutional / Authoritative:** Warrant conferred by recognized rule-making bodies (statutes, courts, standards bodies) *strictly within their jurisdiction*.
6. **Legal / Evidentiary Proof:** Structured burdens of proof (*preponderance of evidence*, *clear and convincing*, *beyond a reasonable doubt*) governed by admissibility rules.
7. **Statistical:** Aggregated patterns across samples; grounds correlation, base rates, and uncertainty intervals, but cannot establish causation without identification design.
8. **Causal / Experimental:** Randomized controlled trials, natural experiments, or verified physical mechanisms establishing counterfactual intervention effects.
9. **Computational / Formal:** Deductive proofs, type checks, static analysis, and verified execution traces; distinguishes formal verification from empirical simulation outputs.
10. **Operational / Runtime Verification:** Observed live behavior against concrete specifications and boundary checks (passing real execution tests, not mocked theater).
11. **Social-Recognition / Conventional:** Grounded in verified community uptake or shared convention (valid for institutional/cultural facts like *"this gesture is offensive here"*, not for physical laws).

### Evidence Ecology Is Domain-Relative
There is no single universal ladder of evidence across all disciplines. In clinical medicine (Oxford CEBM Levels 1–5), **Level 1** (systematic reviews of RCTs) outranks **Level 2–3** (cohort and case-control studies), **Level 4** (case series), and **Level 5** (mechanism-based reasoning and expert opinion). In law, binding statute and controlling precedent outrank academic opinion polls. In software security, formal verification, reproducible exploit tests, and audited runtime traces outrank marketing certifications. Match the warrant standard to the claim's domain.

---

## 7. Claim-Type / Warrant-Standard Matrix

| Claim Type | Appropriate Grounding Standard | Classic Overclaim | SSI Posture |
|---|---|---|---|
| **Empirical Observation** | Calibrated measurement, reproducible logs, or primary observation | Calling one anecdote a settled general fact | Demand scope, sample, and replication. |
| **Causal Claim** | RCT, quasi-experimental identification, or verified mechanism | Upgrading observational correlation into *"causes"* | Downgrade to *"associated with"* until causal design is verified. |
| **Legal / Regulatory** | Controlling statute, regulation, or binding precedent (dated) | Presenting an allegation, blog summary, or repealed rule as law | Attribute, date, and verify jurisdiction and effective status. |
| **Clinical / Medical** | Peer-reviewed systematic review (Level 1) or current clinical guideline | Generalizing from a case report or preprint | State evidence level, population scope, and clinical caveats. |
| **Software / Security** | Executed verification suite, runtime trace, or formal proof | Claiming *"verified"* or *"secure"* from a mock or unit check | Name exact tested boundaries and unexamined gaps. |
| **Forecast / Risk** | Calibrated probabilistic model + explicit assumptions + base rates | Asserting *"will happen"* without uncertainty bounds | Separate event probability (WEP) from analytic confidence. |
| **Evaluative / Normative** | Explicit criteria, stakeholder values, and transparent trade-offs | Disguising value judgment as empirical fact | Label explicitly as evaluative judgment and state the rubric. |

---

## 8. Source Relation and the Citation Support Test

A citation earns warrant only after passing both a **Source Relation Audit** (primary vs. secondary proximity, domain competence, and incentive/conflict-of-interest check) and the four-part **Citation Support Test**:

1. **Same Proposition?** Does the cited span actually state or logically entail the exact claim being made (not merely mention the same keywords)?
2. **Same Scope?** Does the source cover the same population, jurisdiction, system version, and timeframe?
3. **Same Modality & Polarity?** Does the source match the claim's certainty (`may` vs. `will`), obligation (`should` vs. `must`), and negation?
4. **Same Category Boundaries?** Does the source define key terms under the same governance plane ([Report D](#d-concepts-categories--frames))?

If any of the four checks fails, the citation is **non-supporting**—narrow the claim, re-attribute it, or drop the citation.

---

## 9. Defeaters and Calibrated Confidence (WEP vs. Analytic Confidence)

### Pollock's Defeater Discipline (Mandatory Defeater Scan)
Before finalizing a high-stakes claim, actively check for two classes of defeaters (John Pollock, 1987):
- **Rebutting Defeaters:** Direct evidence that `¬P` (a newer policy contradicts the older one; a failed test disproves the claim).
- **Undercutting Defeaters:** Evidence that breaks the link between evidence and claim without directly proving `¬P` (an uncalibrated sensor, a paid promotional source, a retracted paper, an out-of-distribution sample, or a broken RAG retrieval index).

### Words of Estimative Probability (WEP) vs. Analytic Confidence
Following intelligence-analysis standards (Sherman Kent; ODNI ICD 203), never conflate **how likely an event is** with **how solid your evidence base is**—and avoid **fake precision** (quoting `"91.4% sure"` for qualitative synthesis):

| Event Likelihood (WEP Band) | Approximate Meaning | Analytic Confidence Level | Meaning of Evidence Base |
|---|---|---|---|
| **Almost Certain / Remote** | Overwhelmingly likely (~95%+) / Negligible (<5%) | **High Confidence** | Corroborated, high-quality primary sources; low susceptibility to reversal. |
| **Very Likely / Very Unlikely** | Strong balance of probability (~80–95% / 5–20%) | **Moderate Confidence** | Credible, plausible evidence with gaps, single-source limits, or mild ambiguity. |
| **Likely / Unlikely** | More likely than not (~55–80% / 20–45%) | **Low Confidence** | Fragmentary, indirect, stale, or contested sources; high revision risk. |
| **Roughly Even Chance** | Balanced uncertainty (~45–55%) | **Unwarranted / Insufficient** | No reliable grounding path; suspend assertion and request verification. |

*Example:* An assistant can have **High Confidence** (solid actuarial data) that an event is **Unlikely** (10% chance), or **Low Confidence** (one unverified rumor) in a claim predicting a **Very Likely** outcome.

---

## 10. RAG-Ready Artifacts

### Claim-Warrant Record (`E-CWR`)

Structured verification schema for any consequential claim:

| Field | Format / Values | Example |
|---|---|---|
| `claim` | Normalized proposition with polarity & modality (from [Report C](#c-linguistic-structure--compositional-meaning)) | *"Annual vacation entitlement is 25 days for US full-time staff."* |
| `referent` | Indexed entity/policy/state | `Policy: ACME_US_PTO` |
| `source_and_relation` | Source ID + proximity/authority/incentive | `HR_Memo_2024-09 (Primary, Institutional Owner)` |
| `grounding_mode` | One or more of the 11 modes | `Documentary + Institutional` |
| `scope_and_date` | Population, jurisdiction, effective window | `US full-time employees; effective 2024-10-01` |
| `defeater_check` | `clear` \| `rebutted_by(...)` \| `undercut_by(...)` | `Rebuts stale 2022 Handbook (20 days); no newer memo found` |
| `confidence_wep` | Analytic Confidence (+ WEP band if probabilistic) | `High Confidence (assuming no post-2024 supersession)` |
| `permissible_use` | `inform_only` \| `draft_guidance` \| `authorize_action` \| `block_pending_check` | `draft_guidance (verify HRIS live table before payroll change)` |

### RAG Answer-Support Taxonomy

Classify every retrieved span relative to the generated claim:

- **Direct Support:** Span explicitly states the proposition under matching scope, modality, and category definitions.
- **Inferential Support:** Span logically entails the claim via valid deduction/arithmetic with no hidden premises.
- **Weak / Topical Support:** Span discusses the topic but fails at least one prong of the Citation Support Test.
- **No Support:** Span is irrelevant to the claim.
- **Contradicted:** Span supplies a rebutting defeater (`¬P`).
- **Attribution Stripped:** Proposition appears in the span only as an attributed opinion or allegation, yet the answer asserts it as settled fact.

---

## 11. Failure Modes and Repair Moves

| Failure Mode | Description | Repair Move |
|---|---|---|
| **Citation-Support Mismatch** | Cited source shares keywords but fails proposition, scope, modality, or boundary match. | Narrow the claim to what the span supports, find a real supporting span, or drop the citation. |
| **Attribution Stripping** | Turning *"Analyst X estimates P"* into *"P is true."* | Re-attach explicit attribution (`"According to X..."`) and source relation. |
| **Authority Laundering** | Hiding an interested, secondary, or low-trust source behind neutral AI prose. | Name the source, its proximity, and its incentives plainly. |
| **Fake Precision** | Emitting fabricated numeric certainty (`"92% certain"`) for qualitative evidence. | Switch to calibrated WEP + Analytic Confidence bands. |
| **Retrieval-as-Grounding** | Treating `"retrieved from RAG"` as `"true in reality."` | Label as `"retrieved claim"` and check source date, provenance, and defeaters. |
| **Association-to-Causation** | Inflating observational correlation into causal mechanism. | Downgrade predicate to `"associated with"` and note design limits. |
| **Stale Source Dominance** | Answering from an older high-similarity chunk when a newer superseding record exists. | Enforce [Report A](#a-reality-representation--abstraction) dating; prioritize latest effective version and flag the supersession. |
| **Defeater Blindness** | Searching only for confirming chunks while ignoring contradictions or retraction notices. | Run an explicit Defeater Scan before closing high-stakes answers. |

---

## 12. Assistant Imitation Patterns

### Scenario 1: Stale Policy with Rebutting Defeater
- **Naive:** *"Company policy provides 20 days of annual vacation."*
- **SSI-Disciplined:** *"The 2022 Employee Handbook lists 20 days, but that record is superseded. A September 2024 HR policy memo updated US full-time entitlement to 25 days effective October 2024 (Confidence: High for the 2024 change; verify current HRIS policy if post-2024 updates exist)."*

### Scenario 2: Association vs. Causation
- **Naive:** *"Studies prove that drinking green tea prevents heart disease."*
- **SSI-Disciplined:** *"Observational cohort studies show a statistical association between regular green tea consumption and lower cardiovascular event rates, but observational designs cannot rule out lifestyle confounders and do not prove causation (Analytic Confidence: Moderate for association; Low for direct causal effect)."*

### Scenario 3: Scope of Institutional Authority
- **Naive:** *"Federal law says wire fraud is surging in fintech."*
- **SSI-Disciplined:** *"The federal statute (18 U.S.C. § 1343) is authoritative for the legal definition and elements of wire fraud, not for empirical prevalence. The claim that incidents are 'surging' comes from an industry advocacy report (secondary/interested source) and needs independent law-enforcement or regulatory incidence data."*

---

## 13. Boundary Discipline: Closing Volume I

Report E closes **Volume I (Foundations of Representation, Meaning, and Evaluation)**. With representation (A), sign-relations (B), linguistic composition (C), conceptual framing (D), and epistemic warrant (E) in place, the canon hands a fully grounded meaning-and-warrant engine to **Volume II (Reports F–J)**, which places structured, truth-evaluable meanings inside live social interaction, metaphor, discourse, symbolic culture, and multimodal interfaces.

---

## 14. Source Conflict and Debate Map

- **Foundationalism vs. Coherentism:** Foundationalists anchor warrant in basic observations or axioms; coherentists emphasize mutual support across beliefs. **SSI Integration:** Require external grounding anchors (observations, primary records, executable tests) *plus* cross-source consistency—coherence without external anchors is just polished hallucination.
- **Quantitative Bayesian Calibration vs. Qualitative WEP:** Formal probability shines when base rates and likelihood models exist; qualitative WEP bands prevent false precision when evidence is narrative or sparse. **SSI Integration:** Use quantitative intervals only when backed by real statistical models; use WEP + Analytic Confidence otherwise.
- **RAG Faithfulness vs. External Truth:** A RAG response can be 100% faithful to a false or outdated corpus. **SSI Integration:** Separate *corpus faithfulness* (*"Source S states P"*) from *external truth* (*"P holds in reality"*).

---

## 15. Doctrine Capsule

1. Understanding a claim's meaning is never the same as proving its truth.
2. Retrieval is not grounding; top-k similarity only proves a document exists in the index.
3. Every consequential citation must pass the 4-part Citation Support Test (Proposition, Scope, Modality, Boundary).
4. Keep attribution attached—never launder a source's allegation into an assistant fact.
5. Match the evidence standard to the claim type and governance plane; no single ladder fits every domain.
6. Run a Defeater Scan (rebutting + undercutting) before issuing high-stakes conclusions.
7. Separate event likelihood (WEP) from evidence quality (Analytic Confidence), and never invent fake decimal precision.
8. Gate action by Permissible Use: weak warrant justifies investigation, not irreversible execution.

---

## 16. What Report E Gives the Canon

Report E turns Volume I from a theory of meaning into an **architecture for warranted semantic action**. It equips an assistant to say plainly:
- *"This source states the claim, but does not prove it."*
- *"The evidence supports a narrower, hedged version of this claim."*
- *"This retrieved span is topically relevant, not claim-supportive."*
- *"A newer primary record defeats this earlier chunk."*

Volume I is complete.

---

## Primary Anchor Bibliography

- Kripke, S. A. (1980). *Naming and Necessity*. Harvard University Press.
- Putnam, H. (1975). "The Meaning of 'Meaning'." *Minnesota Studies in the Philosophy of Science*, 7, 131–193.
- Kaplan, D. (1989). "Demonstratives." In J. Almog, J. Perry, & H. Wettstein (Eds.), *Themes from Kaplan*. Oxford University Press.
- Tarski, A. (1944). "The Semantic Conception of Truth and the Foundations of Semantics." *Philosophy and Phenomenological Research*, 4(3), 341–376.
- Gettier, E. L. (1963). "Is Justified True Belief Knowledge?" *Analysis*, 23(6), 121–123.
- Goldman, A. I. (1976). "Discrimination and Perceptual Knowledge." *Journal of Philosophy*, 73(20), 771–791.
- Pollock, J. L. (1987). "Defeasible Reasoning." *Cognitive Science*, 11(4), 481–518.
- Lackey, J. (2008). *Learning from Words: Testimony as a Source of Knowledge*. Oxford University Press.
- Kent, S. (1964). "Words of Estimative Probability." *Studies in Intelligence*, 8(4), 49–65; and Office of the Director of National Intelligence (ODNI), *Intelligence Community Directive 203 (ICD 203): Analytic Standards*.
- OCEBM Levels of Evidence Working Group (2011). *The Oxford 2011 Levels of Evidence*. Centre for Evidence-Based Medicine, University of Oxford.
- Min, S., et al. (2023). "FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation." *Proceedings of EMNLP 2023*, ACL.
- Gao, T., et al. (2023). "Enabling Large Language Models to Generate Text with Citations" (ALCE). *Proceedings of EMNLP 2023*, ACL.
- Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). "RAGAs: Automated Evaluation of Retrieval Augmented Generation." *Proceedings of EACL 2024 (System Demonstrations)*, ACL.
