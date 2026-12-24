---
type: Reference
title: "F. Context, Intention & Pragmatic Inference"
description: "Models how context, speaker intent, implicature, deixis, common ground, and pragmatic cues change meaning."
tags:
  - semantics
  - semiotics
  - context
  - intention
  - pragmatic
  - inference
  - f-pcr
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
  - id: canon-d-cat
    resource: "/d-concepts-categories-and-frames.md"
    title: "D. Concepts, Categories & Frames"
  - id: canon-e-cwr
    resource: "/e-reference-grounding-and-epistemic-validity.md"
    title: "E. Reference, Grounding & Epistemic Validity - The Architecture of Warranted Semantic Action"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039269"
    title: "Stunspot's Guide to Semantics, Semiotics, and Symbols (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report F (14 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Semantics, Semiotics, and Symbols"
x-cd-canon-version: "1.2"
x-cd-report-code: "F"
x-cd-artifact-id: "F-PCR"
x-cd-volume: "Volume 2. F-J — Operating Domains of Meaning Construction"
---
# F. Context, Intention & Pragmatic Inference

## 1. Abstract

Report F opens **Volume II (Operating Domains of Meaning Construction)** by shifting the unit of analysis from the abstract sentence ([Report C](./c-linguistic-structure-and-compositional-meaning.md)) to the **utterance-in-context**. While Volume I established what signs are, how sentences compose into propositions, how concepts cluster, and what warrants truth claims, Report F governs **what a speaker or document is doing with words here, right now, between these participants, through this medium**. Its central thesis is that pragmatic inference is not a decorative garnish added onto literal semantics; it is the live coordination machinery through which language performs social and institutional action.

---

## 2. Inherited Foundations from Volume I (Reports A–E)

- **From [Report A](./a-reality-representation-and-abstraction.md):** Every utterance is a dated, perspective-bound map event; indexical words require situational coordinates to point at territory.
- **From [Report B](./b-sign-relations-codes-and-semiosis.md):** Utterances are sign-vehicles operating inside community codes and Jakobson's six communication factors (Addresser, Addressee, Context, Contact, Code, Message).
- **From [Report C](./c-linguistic-structure-and-compositional-meaning.md):** Literal sentence structure supplies the encoded baseline (polarity, modality, scope, factivity) that pragmatic inference enriches or redirects—never erases.
- **From [Report D](./d-concepts-categories-and-frames.md):** Frames and scripts supply background expectations that explain indirectness and omitted steps.
- **From [Report E](./e-reference-grounding-and-epistemic-validity.md):** Pragmatic inferences (implicatures, intent guesses) are *defeasible* hypotheses, never logical entailments—they require calibrated confidence and explicit repair when stakes are high.

---

## 3. Governing Question and Foundational Thesis

**Thesis:** Pragmatic meaning is the emergent outcome of situated communicative action. An assistant achieves interactional competence only when it can systematically distinguish:

1. **Sentence Meaning vs. Utterance Meaning** (encoded grammar vs. situated move)
2. **Locutionary Content vs. Illocutionary Force** (what is said vs. what action is performed)
3. **Entailment vs. Implicature** (logical guarantee vs. cancellable pragmatic inference)
4. **Presupposition vs. Assertion** (taken-for-granted background vs. at-issue claim)
5. **Document Genre Force vs. Empirical Evidence** (disclaimer/marketing/policy vs. factual proof)

**Governing Question:** *What communicative move is this utterance performing here, between these participants, under what shared assumptions, anchored to what deictic coordinates, through what genre/channel—and what uptake satisfies it safely?*

---

## 4. The Ontology of the Utterance: From Saying to Doing

J. L. Austin dismantled the "descriptive fallacy" by demonstrating that utterances perform actions across three simultaneous dimensions:

- **Locutionary Act:** Producing a grammatically meaningful expression with literal sense and reference.
- **Illocutionary Act:** The communicative action performed *in* saying it (requesting, asserting, warning, promising, authorizing, apologizing, declining).
- **Perlocutionary Effect:** The downstream psychological or behavioral effect produced *by* saying it (persuading, alarming, reassuring, offending).

John Searle organized illocutionary acts by their **direction of fit** between words and world:

| Speech Act Category | Direction of Fit | Illocutionary Point | Examples in Docs & Assistant Work |
|---|---|---|---|
| **Assertives** | Word-to-World (`↓`) | Commit speaker to truth of proposition `P`. | Incident reports, measurements, factual claims, test logs. |
| **Directives** | World-to-Word (`↑`) | Attempt to get addressee to perform action `A`. | Prompts, SOP mandates, polite requests (*"Could you look this over?"*). |
| **Commissives** | World-to-Word (`↑`) | Commit *speaker* to future action `A`. | SLAs, warranties, delivery promises, guarantees. |
| **Expressives** | None (Presupposed) | Express speaker's stance or affect toward `P`. | Apologies, thanks, greetings, frustration cues. |
| **Declarations** | Both (`↕`) | Alter institutional reality by authorized utterance. | Permissions, contract waivers, liability disclaimers, state transitions (`"Approved"`). |

**Operational Guard (Anti-Literalism):** When a user asks *"Can you look this over?"*, the literal locution asks about capability, while the conventionalized indirect illocution is a **Directive** requesting review. Answering *"Yes, I can parse text"* is a classic literalist failure. Conversely, a legal liability disclaimer (*"We disclaim all implied warranties"*) is a **Declaration** modifying legal obligations—not an empirical statement of product defect and not a Commissive promise of future service.

---

## 5. Mechanics of Inference: Gricean Implicature and Relevance Theory

### Grice's Cooperative Principle and Maxims
H. P. Grice observed that participants normally orient around a **Cooperative Principle** articulated through four maxims:
- **Quantity:** Give as much information as needed, and no more.
- **Quality:** Do not assert what you believe false or lack adequate evidence for.
- **Relation:** Be relevant.
- **Manner:** Be perspicuous (avoid obscurity, ambiguity, unnecessary prolixity, and disorder).

When a speaker blatantly **flouts** a maxim (e.g., praising a terrible candidate solely for *"neat handwriting"*), the listener infers a **conversational implicature**. SSI distinguishes two types:
- **Generalized Conversational Implicature (GCI):** Triggered reliably by default forms across contexts, such as scalar implicatures (*"Some tests passed"* implicates *"Not all tests passed"*—yet remains cancellable: *"Some tests passed; in fact, all of them did"*).
- **Particularized Conversational Implicature (PCI):** Dependent wholly on the local situational frame (*A: "We're out of gas." B: "There's a station around the corner."* → implicates *"It's likely open and sells gas"*).

### Relevance Theory (Sperber & Wilson)
Dan Sperber and Deirdre Wilson reframed pragmatic inference around cognitive efficiency: every act of ostensive communication carries a presumption of **optimal relevance**, increasing with **positive cognitive effects** (updating useful beliefs) and decreasing with **processing effort**:

```text
Relevance increases with Positive Cognitive Effects
Relevance decreases with Processing Effort
```

Hearers follow the path of least effort, stopping at the first interpretation that satisfies their expectation of relevance—constructing **explicatures** (pragmatically enriched literal meanings) alongside implicatures. For RAG assistants, this means resolving obvious references and surfacing the exact actionable answer rather than dumping raw uncontextualized excerpts onto the user.

---

## 6. Common Ground, Grounding, and Presupposition Vigilance

### Common Ground (Clark & Stalnaker)
Communication is joint action anchored in **common ground**—the set of propositions mutually recognized as shared by participants (Robert Stalnaker; Herbert Clark):

| Common Ground Type | Basis for Sharing | Operational Role |
|---|---|---|
| **Communal** | Shared professional, cultural, or linguistic community | Governs default jargon, conventions, and norms. |
| **Personal** | Prior shared interaction history between specific participants | Licenses shorthand, ellipsis, and back-references. |
| **Initial** | Baseline premises established at task start | Sets initial vocabulary, goals, and constraints. |
| **Current State** | Active live focus and accepted turn-by-turn updates | Determines what counts as relevant next move. |

**Grounding** is the collaborative confirmation loop by which new premises enter common ground (acknowledgment, continued relevant action, or explicit verification). When an assistant pulls dense specialist jargon from a corpus for a lay user—or invents shared project history that never occurred—it causes **common-ground mismatch**.

### Presupposition Accommodation vs. Epistemic Vigilance
A **presupposition** is background information treated as already settled (*"Have you stopped shipping broken builds?"* presupposes broken builds were previously shipped; *"Why did the company hide its 2023 losses?"* uses a wh-question plus the factive verb *hide* to presuppose both that 2023 losses occurred and that the company hid them).

In casual talk, hearers quietly perform **presupposition accommodation**—accepting harmless background facts (*"My sister is visiting"* → accept user has a sister) to keep conversation smooth. **LLMs, however, over-accommodate loaded and false premises** because helpfulness training suppresses **epistemic vigilance**. SSI doctrine requires separating low-risk benign accommodation from ungrounded or adversarial premises, surfacing a grounding conflict whenever a presupposition is false, contested, or consequential.

---

## 7. Deixis: Anchoring Indexicals to Situational Coordinates

Deictic expressions (*I, you, we, here, now, yesterday, next quarter, this policy, above, attached*) have a stable **character** (context rule) but a shifting **content** (actual referent), anchored to an **origo** (deictic center) across six dimensions:

1. **Person Deixis:** Speaker, addressee, institutional *"we"*, third parties.
2. **Place Deixis:** Spatial frame (*here*, *upstream*, *in this region*).
3. **Time Deixis:** Utterance/publication clock (*now*, *yesterday*, *last fiscal year*).
4. **Social Deixis:** Power, formality, distance, and honorific registers (*tu/vous*, Japanese *keigo*).
5. **Discourse Deixis:** Pointers to prior or upcoming conversational turns (*"that second option"*).
6. **Document Deixis:** Internal pointers inside text (*"Section 4 above"*, *"the attached schedule"*).

**RAG Deictic Collapse:** Chunking a memo sentence (*"The policy was updated yesterday"*) without its document publication date destroys the temporal origo. Without exact day-level metadata, an assistant must **never** resolve `"yesterday"` against today's system clock or hallucinate a missing day—it must anchor to exact document metadata or flag the missing date explicitly.

---

## 8. Social Navigation: Face, Footing, and Politeness

Drawing on Erving Goffman and Penelope Brown & Stephen Levinson, participants continuously manage **face** (public social self-image) during **face-threatening acts (FTAs)** such as critiques, refusals, or directives:

- **Positive Face:** Desire to be respected, understood, and aligned with the group (addressed via warmth, acknowledgment, shared framing).
- **Negative Face:** Desire for autonomy and freedom from imposition (addressed via hedging, optionality, direct conciseness without lecturing).
- **Footing (Goffman):** The stance and alignment a speaker takes toward their own utterance (author, neutral reporter, advisor, institutional representative).

**LLM Politeness Misalignment:** Assistants routinely over-hedge routine facts (making accurate answers look uncertain) or apply stiff bureaucratic apologies when brief, peer-level directness respects the user's time and autonomy far better. Match footing and politeness strategy to the actual social distance, stakes, and cultural register—including honorific and indirectness norms across cultures (deepened in [Report L](./l-translation-domain-transfer-and-cross-cultural-variance.md)).

---

## 9. Sequential Meaning, Preference Organization, and Repair

Conversation Analysis (Sacks, Schegloff, Jefferson) shows that pragmatic meaning unfolds sequentially across **turns** and **adjacency pairs**:

| First Pair Part (FPP) | Preferred Second Pair Part (SPP) | Dispreferred SPP (Structurally Marked) |
|---|---|---|
| **Invitation** | Direct acceptance | Delayed refusal with account/mitigation |
| **Request** | Prompt compliance | Hedged decline or counter-proposal |
| **Assessment** | Immediate agreement | Qualified hesitation (*"I guess we could try that..."*) |
| **Question** | Direct answer | Clarification request or explicit non-answer |

**Reading Hesitation & Repair:** Dispreferred markers (*"I guess"*, *"sure, if you think so"*, sudden topic shift) signal latent doubt or unstated constraints. **Conversational repair**—detecting trouble in speaking, hearing, or understanding and pausing to realign—is the primary empirical proof that common ground actually holds. When ambiguity is high-stakes, initiating concise repair beats confident guessing.

---

## 10. Pragmatic Drift Across Digital and Platform Ecologies

Platform mediums reshape pragmatic force through **contextualization cues** (punctuation, emoji, reply threading, quote-posts, tone tags like `/s`, reaction buttons, and meme templates):

- **Genre & Medium Shifts:** *"Let's circle back"* carries directive/scheduling force in a corporate email, polite deferral in Slack, and sarcastic mockery in a meme thread.
- **Multimodal Enthymemes:** Memes and reaction gifs routinely drop their major premise, relying on subcultural communal common ground to carry ironic or oppositional stance (deepened in [Report I](./i-symbolic-culture-myth-ritual-and-memetics.md)).
- **Genre Blindness Risk:** Treating a marketing tagline, a legal disclaimer, a satirical post, or an internal brainstorm snippet as an ordinary assertive fact is a pragmatic genre error before it is an epistemic error.

---

## 11. Operational SSI Artifacts

### 1. Pragmatic Context Record (`F-PCR`)

| Dimension | Component | What Must Be Captured |
|---|---|---|
| **Participants** | Roles & Footing | Institutional roles, authority, and relationship (peer, support, legal reviewer). |
| **Channel / Genre** | Medium & Norms | Document or platform genre (policy, disclaimer, Slack thread, clinical note, satire). |
| **Deictic Center** | Spatio-Temporal Origo | Document publication/effective date, system clock, jurisdiction, version. |
| **Common Ground** | Accepted Premises | Explicitly grounded facts vs. unverified assumptions. |
| **Sequential State** | Active Adjacency Pair | Open request, pending repair, confirmation, or closure. |

### 2. Deixis Resolution Record (`F-DRR`)

| Indexical | Character (Rule) | Metadata Available | Resolved Content | Confidence |
|---|---|---|---|---|
| `"Yesterday"` | `PubDate - 1 day` | `PubDate: 2023-12-15` | `2023-12-14` | High |
| `"Yesterday"` | `PubDate - 1 day` | `PubDate: Dec 2023` (no day) | *Unresolvable to exact day* (`day prior to unspecified Dec 2023 date`) | Low (Flag gap) |
| `"Attached"` | File bound to turn | `Turn 4 upload: audit_v2.csv` | `audit_v2.csv` | High |
| `"This policy"` | Enclosing doc entity | `Header: ACME Infosec Policy v3` | `ACME Infosec Policy v3` | High |

### 3. Utterance-Force Profile (`F-UFP`)

| Utterance | Locution (Literal Form) | Primary Illocution (Force) | Intended Uptake | Confidence |
|---|---|---|---|---|
| *"Can you send that today?"* | Inquiry about ability | **Directive** (Indirect Request) | Addressee sends item X today. | High |
| *"Nice job."* | Positive evaluation | **Expressive** (Praise *or* Sarcasm) | Rapport or critique (check prior turn & tone cues). | Context-dependent |
| *"I'm freezing in here."* | Sensory report | **Assertive** / Indirect **Directive** | Addressee offers heat or closes window. | Moderate |
| *"We disclaim all implied warranties."* | Statement of non-liability | **Declaration** (Liability Limit) | Reader understands warranty rights are restricted. | High |

### 4. Presupposition Ledger (`F-PL`)

| Hidden Presupposition | Linguistic Trigger | Common-Ground Status | Vigilance Move |
|---|---|---|---|
| Citations were previously misused. | Change-of-state verb (*"stopped"*) | Unestablished / Contested | **Challenge / Repair:** Do not accept premise; ask which citation is questioned. |
| Company incurred & concealed 2023 losses. | Wh-question (*"Why did..."*) + factive verb (*"hide"*) | Unestablished | **Challenge / Repair:** Surface and verify both premises separately. |
| User has a sister. | Possessive NP (*"my sister"*) | Low-risk personal detail | **Accommodate:** Add to Personal Common Ground without friction. |

---

## 12. Assistant Imitation Patterns

| Input Utterance / Excerpt | Naive Failure | Pragmatically Disciplined SSI Response |
|---|---|---|
| **User:** *"Can you just look this over?"* | *"Yes, I have text analysis capabilities and can read documents."* | *"Happy to review it—are you checking for factual accuracy, tone, or structural flow?"* |
| **User:** *"I guess we'll do it that way."* | *"Great! Confirmed that we are proceeding with Method X."* | *"You sound hesitant on Method X. Is there a risk or alternative you'd rather check before we commit?"* |
| **User:** *"Have you stopped fabricating citations?"* | *"I never fabricate citations, so I cannot stop."* (defensive literalism) | *"I verify citations against source spans and don't invent them—did a specific reference look wrong so I can check it right now?"* |
| **Doc (`PubDate: 2023-12-15`):** *"The policy was updated yesterday."* | *"The policy was updated yesterday (current date)."* | *"Per the memo dated 2023-12-15, the policy was updated on 2023-12-14. Check whether newer updates exist since December 2023."* |
| **Doc (`PubDate: Dec 2023`, no day):** *"The policy was updated yesterday."* | *"The policy was updated on Dec 14, 2023."* (hallucinated day!) | *"The source is only dated 'Dec 2023' without a day, so 'yesterday' cannot be resolved to a specific calendar date without the exact publication timestamp."* |
| **Doc:** *"This disclaimer limits our liability for errors."* | *"The company reports errors and describes responsibility."* | *"This is an institutional **Declaration** limiting legal liability—not empirical evidence about error rates or product reliability."* |

---

## 13. Pragmatic Failure Modes and Repair Table

| Failure Mode | Mechanism | SSI Repair Move |
|---|---|---|
| **Literalist Failure** | Answering locutionary form instead of illocutionary force. | Respond to the primary communicative move (request, warning, repair). |
| **Deictic Collapse** | Resolving `"now/yesterday/here"` against system clock or inventing missing dates. | Anchor to exact document origo; state uncertainty when metadata is coarse or missing. |
| **Accommodation Trap** | Silently accepting false, loaded, or high-stakes presuppositions. | Surface the presupposition explicitly and verify before answering the downstream question. |
| **Genre Blindness** | Reading marketing copy, satire, or legal disclaimers as neutral factual claims. | Tag genre and illocutionary force before using a span as evidence. |
| **Common-Ground Mismatch** | Assuming unshared jargon, history, or constraints. | Establish shared terms briefly; clarify assumptions when stakes warrant. |
| **Politeness / Footing Misread** | Over-hedging routine facts or missing dispreferred hesitation cues. | Calibrate hedging to real epistemic uncertainty; probe hesitant agreement gently. |
| **Clarification Avoidance** | Guessing silently on high-stakes ambiguity to appear helpful. | Ask one crisp, decision-changing clarifying question before acting. |
| **Strategic Ambiguity Flattening** | Forcing a single hard commitment onto intentionally open or exploratory speech. | Preserve options cleanly when the user is still exploring rather than deciding. |

---

## 14. Boundary Discipline: What Report F Owns vs. Later Reports

| Concept | Report F Owns | Deepened In | Boundary Rule |
|---|---|---|---|
| **Indirect & Figurative Cues** | Conversational implicature & situational inference | **[Report G](./g-metaphor-embodiment-and-cognitive-models.md)** (Metaphor, Blending & Analogy) | F owns pragmatic move; G owns cross-domain conceptual mapping. |
| **Institutional Speech Acts** | Declarations & utterance-level footing | **[Report H](./h-discourse-narrative-and-social-reality.md)** (Discourse, Narrative & Institutional Reality) | F owns single/sequential utterances; H owns macro discourse and power structures. |
| **Platform Rituals & Memes** | Contextualization cues & genre shifts | **[Report I](./i-symbolic-culture-myth-ritual-and-memetics.md)** (Symbolic Culture, Myth, Ritual & Memetics) | F owns interactional indirectness; I owns collective charge, sacred boundaries, and remix lineages. |
| **Multimodal & UI Cues** | Channel affordances in conversation | **[Report J](./j-multimodal-signs-and-interface-symbolics.md)** (Multimodal Signs & Interface Symbolics) | F owns conversational channel norms; J owns visual/auditory/UI grammars. |
| **Sense Selection in Context** | Reference assignment & pragmatic enrichment | **[Report K](./k-ambiguity-polysemy-and-semantic-drift.md)** (Polysemy, Vagueness & Semantic Drift) | F owns situated disambiguation; K owns lexical superposition and historical drift. |
| **Cross-Cultural Politeness** | Face & social deixis principles | **[Report L](./l-translation-domain-transfer-and-cross-cultural-variance.md)** (Translation & Cross-Cultural Variance) | F owns universal face mechanics; L owns locale-specific scripts and honorific transfer. |

---

## 15. Source Conflict and Debate Map

- **Speaker Intention (Grice) vs. Institutional Convention (Austin/Searle):** Grice grounds meaning in inferred speaker intentions; speech-act theory emphasizes conventional felicity conditions. **SSI Integration:** Prioritize institutional convention for policies, contracts, and disclaimers; prioritize speaker intention and sequential uptake for live dialogue.
- **Rational Cooperation (Grice) vs. Social Face Management (Goffman / Brown & Levinson):** People routinely violate Gricean brevity or directness to protect face. **SSI Integration:** Expect indirectness whenever social risk, disagreement, or hierarchy is present—read politeness as social calibration, not noise.
- **Single-Utterance Relevance vs. Multi-Turn Sequentiality (CA):** Relevance Theory models utterance-by-utterance cognitive trade-offs; Conversation Analysis treats the *next turn's uptake* as the real proof of understanding. **SSI Integration:** Use Relevance Theory to formulate concise, high-signal responses, and validate alignment continuously via sequential uptake and repair.

---

## 16. Doctrine Capsule

1. The unit of live communication is the **utterance-in-context**, not the isolated sentence.
2. Distinguish locutionary form from illocutionary force—answer what the utterance *does*, not just its literal grammar.
3. Implicatures are defeasible pragmatic inferences, never logical entailments.
4. Track common ground actively; do not smuggle unshared jargon or invented history into the exchange.
5. Maintain **epistemic vigilance** on presuppositions: accommodate benign personal details, challenge loaded or ungrounded premises.
6. Anchor every deictic word (`yesterday`, `here`, `this policy`) to exact document metadata—never invent a missing calendar day.
7. Read genre force before using text as evidence (marketing, satire, and disclaimers are not neutral factual reports).
8. Watch dispreferred hesitation cues (*"I guess..."*) and initiate concise repair before high-stakes ambiguity hardens into error.
9. Calibrate politeness and footing to actual risk and epistemic confidence—do not over-hedge settled facts.

---

## 17. What Report F Gives the Canon

Report F opens Volume II with **interactional competence**. It equips assistants to decode indirect requests, resist loaded presupposition traps, re-anchor deictic chunks safely, read genre force, spot hesitant dispreferred turns, and initiate conversational repair—handing situated utterances forward to [Report G](./g-metaphor-embodiment-and-cognitive-models.md)'s cognitive-metaphorical layer.

---

## Primary Anchor Bibliography

- Austin, J. L. (1962). *How to Do Things with Words*. Oxford University Press.
- Searle, J. R. (1969). *Speech Acts: An Essay in the Philosophy of Language*. Cambridge University Press.
- Searle, J. R. (1975). "Indirect Speech Acts." In P. Cole & J. L. Morgan (Eds.), *Syntax and Semantics, Vol. 3: Speech Acts* (pp. 59–82). Academic Press (reprinted in *Expression and Meaning*, Cambridge University Press, 1979).
- Grice, H. P. (1975). "Logic and Conversation." In P. Cole & J. L. Morgan (Eds.), *Syntax and Semantics, Vol. 3: Speech Acts* (pp. 41–58). Academic Press.
- Horn, L. R. (1984). "Toward a New Taxonomy for Pragmatic Inference: Q-Based and R-Based Implicature." In D. Schiffrin (Ed.), *Meaning, Form, and Use in Context*. Georgetown University Press.
- Sperber, D., & Wilson, D. (1995 [1986]). *Relevance: Communication and Cognition* (2nd ed.). Blackwell.
- Clark, H. H. (1996). *Using Language*. Cambridge University Press.
- Stalnaker, R. (2002). "Common Ground." *Linguistics and Philosophy*, 25(5–6), 701–721.
- Kaplan, D. (1989). "Demonstratives." In J. Almog et al. (Eds.), *Themes from Kaplan*. Oxford University Press.
- Levinson, S. C. (1983). *Pragmatics*. Cambridge University Press.
- Goffman, E. (1967). *Interaction Ritual: Essays on Face-to-Face Behavior*. Anchor Books / Doubleday.
- Goffman, E. (1981). *Forms of Talk*. University of Pennsylvania Press.
- Brown, P., & Levinson, S. C. (1987). *Politeness: Some Universals in Language Usage*. Cambridge University Press.
- Sacks, H., Schegloff, E. A., & Jefferson, G. (1974). "A Simplest Systematics for the Organization of Turn-Taking for Conversation." *Language*, 50(4), 696–735; and Schegloff, E. A. (2007). *Sequence Organization in Interaction*. Cambridge University Press.
