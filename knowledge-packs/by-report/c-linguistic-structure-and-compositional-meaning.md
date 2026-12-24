---
type: Reference
title: "C. Linguistic Structure & Compositional Meaning"
description: "Moves from signs to language structure: syntax, compositionality, lexical meaning, reference-bearing expressions, and how structure constrains interpretation."
tags:
  - semantics
  - semiotics
  - linguistic
  - structure
  - compositional
  - meaning
  - c-clm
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039269"
    title: "Stunspot's Guide to Semantics, Semiotics, and Symbols (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report C (15 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Semantics, Semiotics, and Symbols"
x-cd-canon-version: "1.2"
x-cd-report-code: "C"
x-cd-artifact-id: "C-CLM"
x-cd-volume: "Volume 1. A-E — Foundations of Representation, Meaning, and Evaluation"
---
# C. Linguistic Structure & Compositional Meaning

## 1. Abstract

Report C supplies the mechanical bridge between the semiotic sign-vehicle ([Report B](./b-sign-relations-codes-and-semiosis.md)) and the truth-evaluable reasoning object ([Report E](./e-reference-grounding-and-epistemic-validity.md)). Its central thesis is that **linguistic structure is the generative constraint system by which sign-vehicles compose into structured claims**: morphemes compose into words, words into hierarchical phrases and clauses, clauses into truth-evaluable propositions, and situated propositions into attributed claims. For an AI assistant, linguistic-structural intelligence means preserving polarity, modality, quantifier scope, thematic roles, conditionals, and attribution throughout retrieval, summarization, and inference—preventing structured commitments from decaying into a flat *"bag of keywords."*

---

## 2. Inherited Foundations from Reports A and B

- **From [Report A](./a-reality-representation-and-abstraction.md):** Every linguistic expression is a partial, lossy map of reality; logical form is a disciplined representation for inference, not an exhaustive mirror of the world; referents remain indexed and dated.
- **From [Report B](./b-sign-relations-codes-and-semiosis.md):** Morphemes, words, and clauses are sign-vehicles governed by community codes across syntactics, semantics, and pragmatics; retrieved text chunks and generated replies form links in a recursive semiosis chain.

Where [Report A](./a-reality-representation-and-abstraction.md) disciplined representation and [Report B](./b-sign-relations-codes-and-semiosis.md) mapped sign-relations, Report C governs the internal structural rules that determine **who did what to whom, under what conditions, with what polarity, and with what modal force**.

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
| **Morpheme** | Smallest meaning-bearing unit (*un-*, *break*, *-able*, *-ed*). | **Lexeme** (abstract dictionary word). | Inspect negative/tense affixes (*un-helmeted*, *non-binding*) before trusting root-token hits. | [Report D](./d-concepts-categories-and-frames.md) |
| **Lexeme** | Abstract lexical entry (*RUN*). | **Wordform** (inflected realization: *ran*, *running*). | Normalize inflections when tracking entities/events while preserving tense/aspect. | [Report K](./k-ambiguity-polysemy-and-semantic-drift.md) |
| **Phrase** | Syntactically cohesive constituent (*"the expired annual license"*). | **Clause** (full predicate + arguments). | Preserve modifier attachment boundaries; never split modifiers across chunks blindly. | [Report K](./k-ambiguity-polysemy-and-semantic-drift.md) |
| **Predicate** | Core relation, state, or event (*delete*, *prohibit*, *associated with*). | **Argument** (participating entities). | Anchor claim extraction on the predicate first, not surrounding topic nouns. | [Report E](./e-reference-grounding-and-epistemic-validity.md) |
| **Thematic Role** | Semantic participation role (*Agent, Patient, Experiencer, Instrument, Goal*). | **Syntactic Role** (*Subject, Object*). | Extract *"who did what to whom"* via thematic roles so passive voice never swaps actor and target. | [Report E](./e-reference-grounding-and-epistemic-validity.md) |
| **Proposition** | Truth-evaluable logical content abstracted from surface phrasing. | **Claim** (a proposition asserted with attribution/modality). | Active and passive paraphrases can express the same proposition. | [Report E](./e-reference-grounding-and-epistemic-validity.md) |
| **Polarity** | Affirmative vs. negative truth commitment (`affirmed` / `negated`). | **Topic Relevance** (both mention the same subject). | Never average or collapse opposite polarities during synthesis. | [Report E](./e-reference-grounding-and-epistemic-validity.md) |
| **Modality** | Linguistic encoding of necessity, obligation, permission, or possibility (*must, shall, should, may, might*). | **Factuality** (assertion of actual occurrence). | Preserve exact modal category (epistemic vs. deontic) and strength; never upgrade *"may"* to *"will."* | [Report F](./f-context-intention-and-pragmatic-inference.md) |
| **Scope** | Structural domain over which an operator (*not, every, only, unless*) applies. | **Surface Linear Order** (left-to-right token position). | Resolve or flag operator scope before drawing universal or negative inferences. | [Report K](./k-ambiguity-polysemy-and-semantic-drift.md) |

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
- **Type Coercion:** In *"I finished the book"*, the verb *finished* expects an event, coercing the physical/informational object *book* into *reading* or *writing* the book—requiring Frame Semantics ([Report D](./d-concepts-categories-and-frames.md)) and pragmatic context ([Report F](./f-context-intention-and-pragmatic-inference.md)).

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
- **Grammatical Evidentiality:** In languages with obligatory evidential morphology (e.g., Quechua, Turkish, Tariana), verb suffixes directly encode whether the speaker witnessed, inferred, or heard a claim—high-value epistemic signals that should never be dropped in translation ([Report L](./l-translation-domain-transfer-and-cross-cultural-variance.md)).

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
| **Lexical Units** | Morphological & syntactic form | **[Report D](./d-concepts-categories-and-frames.md)** (Concepts & Categories) | C owns grammatical form; D owns conceptual boundaries. |
| **Propositions** | Logical form & truth conditions | **[Report E](./e-reference-grounding-and-epistemic-validity.md)** (Evidence & Warrant) | C owns what *would* make it true; E owns whether evidence warrants it. |
| **Literal Claims** | Surface-to-logical extraction | **[Report F](./f-context-intention-and-pragmatic-inference.md)** (Pragmatics & Intent) | C owns encoded structure; F owns implicature and illocutionary force. |
| **Structural Ambiguity** | Syntactic & scope ambiguity | **[Report K](./k-ambiguity-polysemy-and-semantic-drift.md)** (Polysemy & Drift) | C owns competing parses; K owns lexical sense shifts. |
| **Morphosyntactic Diversity** | Case, word order, evidentiality | **[Report L](./l-translation-domain-transfer-and-cross-cultural-variance.md)** (Translation & Domain Transfer) | C owns grammatical contrast; L owns cross-lingual equivalence and residue. |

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

Report C supplies the canon's **linguistic-structural ontology, form-to-claim pipeline, logical-form discipline, and structural failure diagnostics**. It ensures that every claim handed to [Report D](./d-concepts-categories-and-frames.md) (conceptual framing) and [Report E](./e-reference-grounding-and-epistemic-validity.md) (epistemic warrant) retains its exact polarity, modality, scope, conditionality, and source attribution.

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
