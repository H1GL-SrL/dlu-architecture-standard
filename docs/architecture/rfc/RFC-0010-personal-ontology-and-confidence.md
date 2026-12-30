# RFC-0010 — Personal ontology and one confidence formula

Status: **Accepted** (2026-12-30) — product owner and architect; not implemented yet
Owner Books: **06** (Student Digital Twin, L4 and Ch. 8-9) · **01** (Ch. 6, learner model) · **09A** (Ch. 2, mastery semantics) · **13** (Ch. 5, learner plane)
Implements: the learner model of the EKG position paper, §2.2-2.3 and §4

## Problem

1. **Three confidence formulas exist for the same evidence.** The position paper defines one; the reference
   implementation computes two others. On the paper's own example (concept *Overfitting*: prior Beta(1, 1), three
   qualified observations, α = 2.70, β = 1.80, M = 0.600, γ = 0.5) they give:

   | Formula | C | E = M·(γ + (1−γ)·C) |
   |---|---|---|
   | Paper: `C = 1 − 2·√Var[Beta(α, β)]` | 0.582 | 0.474 |
   | Evidence saturation: `C = 1 − exp(−N/τ)`, N = 2.5, τ = 5 | 0.393 | 0.418 |
   | Bloom engine: `C = (1 − 1/(1+k·N)) · diversity · consistency`, k = 0.5 | 0.295 | 0.389 |

   A learner must not see a different confidence depending on the screen.
2. **Two mastery engines run side by side.** BOOK-01 Ch. 6 and BOOK-06 L4 still name BKT P(L) as the knowledge state.
   BKT has no confidence, so an open learner model (BOOK-06 Ch. 8) cannot be built on it alone.
3. **"Personal ontology" is not defined.** Read literally it suggests one copy of the concepts per learner, which would
   break the single concept identity of BOOK-13.
4. **Who may see what is only partly written.** In particular, nothing says that tutor conversations are closed to staff.

## Proposal

### 1. Definition

The **personal ontology** is a *view*: the canonical concepts of the learner's own courses, seen through that learner's
state. It extends the Personal Knowledge Graph (BOOK-06 L4) with goals, open misconceptions and supporting evidence.
For each concept it returns:

| Field | Meaning |
|---|---|
| mastery `M`, confidence `C` | two separate values, never merged; both `null` when there is no evidence |
| effective mastery `E` | derived from M and C, used for ordering and gaps, never shown in place of M |
| prerequisites, readiness, blockers | approved prerequisite edges only (§4) |
| goals, open misconceptions | misconceptions carry a probability and are never shown as facts |
| evidence | the observations behind the value, with the date of the latest one |
| model version | the parameter version that produced the numbers |

- The relational store is the source. The graph database is a projection that can be deleted and rebuilt.
- Concepts are **never copied per learner**. Learner rows refer to the canonical concept by id.
- It is not a new node type. No class, edge or event noun is added to the registry.

### 2. Decision (a): one confidence formula

What learners and teachers see is the paper's formula, `C = 1 − 2·√Var[Beta(α, β)]`, with prior Beta(1, 1) and γ = 0.5.
The other two are still computed for the components calibrated on them. They are not shown.

Rules that come with it:

- **No evidence is `null`, not a number.** The formula gives C = 0.423 on the bare prior, which would read as "42% sure"
  about a learner nobody has assessed.
- **C is always at least 0.423.** With this prior, M = 0.90 needs at least 8 units of evidence weight, so C is at
  least 0.819. The pair (0.90, 0.25) used in the paper and in BOOK-09A Ch. 2 to explain the difference between M and C cannot
  occur; it stays an illustration of the principle.
- **Thresholds do not transfer.** A cut-off tuned on another formula (for example "C ≥ 0.4") is always true here.
  Every consumer that moves to this C recalibrates its own thresholds.
- **Evidence weight** is `classWeight · quality · reliability · authenticity · recency`. Tutor micro-assessments keep
  their reduced class weight and caps. Informal signals never enter M or C.
- **The formula is named by a versioned parameter** (`confidence_model`), in a new parameter version. Existing versions
  are never edited, so old numbers stay reproducible.

| Evidence (weight 1 each) | M | C (paper) | E |
|---|---|---|---|
| none | `null` (prior 0.500) | `null` (prior 0.423) | `null` |
| 1 correct | 0.667 | 0.529 | 0.510 |
| 4 correct, 4 wrong | 0.500 | 0.698 | 0.425 |
| 8 correct | 0.900 | 0.819 | 0.819 |

### 3. Decision (b): the Bayesian engine becomes authoritative, per institution

- For an institution that turns the personal ontology on, the Bayesian engine is the source of the values shown. This is
  the existing `cutover_status` parameter, set in a parameter version **of that institution**, not in the platform default.
- BKT keeps being written. Going back means publishing one more parameter version; nothing is lost on either side.
- **Precondition:** every reader and writer resolves the parameters *with the institution*. A resolver called without it
  silently falls back to the platform default, and the switch has no effect.
- The tutor must act on the same values the learner sees. Until its decision policy has moved to them and passed the
  agent evaluation gate, the two may differ, and the tutor must not quote a number that differs from the view.
- Official grades are untouched.

### 4. Decision (c): prerequisite readiness

Two formulas were compared. With E as input:

| Case | Product (paper) `R = Π E(p)` | Weighted geometric mean `R = Π (ε + (1−ε)·E(p))^(w/Σw)`, ε = 0.05 |
|---|---|---|
| Paper example: 0.82, 0.88 | 0.722 | 0.857 |
| One weak: 0.40, 0.88 | 0.352 | 0.617 |
| Six strong, 0.90 each | 0.531 | 0.905 |
| One very weak: 0.10 and four at 0.90 | 0.066 | 0.627 |

The product makes a weak prerequisite very visible, but it falls with the *number* of prerequisites: six well-mastered
ones give 0.53, so the better a course is modelled, the less ready its learners look. The geometric mean can be compared
across concepts, but it hides a single weak prerequisite.

**Chosen:** the geometric mean for the number, plus an explicit list of **blockers**: every approved prerequisite
with evidence and E < 0.5 (the value the paper uses in §5.2; versioned). The answer to "what is holding me back" comes
from the list, not from the number.

- The input is E, not M: the paper's definition.
- Prerequisites without evidence are listed as *not assessed yet* and left out of the number. If none has evidence,
  readiness is `null`. A concept with no prerequisites has readiness 1.
- Readiness never changes the M shown for the concept itself. The cap applies only to the roll-up to MLO and CLO, as today.

### 5. Decision (d): decay is computed at read time

- Observations are immutable. Recency is applied when the view is read, using one instant for the whole response. Stored
  states are a cache and are never the value shown.
- On the paper's example, 180 days later (one half-life) without new evidence: M 0.600 → 0.569, C 0.582 → 0.520.
- **Side effect:** decay pulls towards the prior, so a *low* mastery rises with time alone (five wrong answers: M 0.143,
  and 0.308 after 360 days). The view therefore shows the date of the latest evidence, and progress is never computed
  from a change caused only by time.

### 6. Privacy: who sees what

| Who | Sees | Never sees |
|---|---|---|
| The learner | everything about themself: M, C, evidence, blockers, misconceptions, model version | — |
| Teacher, for own learners in own courses | mastery from grades, assignments and checks. With the learner's sharing on, also exam readiness and tutor-practice results | tutor conversations; free text written by the tutor about the learner |
| Advisor, human tutor | the same as a teacher, for the learners assigned to them | the same as a teacher |
| Dean, provost | aggregates only, with n ≥ 10 | a single learner's ontology |
| Other learners, other institutions | nothing (same answer as "not found") | — |

- **Tutor conversations are closed to staff, with sharing on or off.** This includes quotations inside
  other data: a teacher sees a misconception by its catalogue name, never by a description drawn from a conversation.
  A learner may still choose to send a message or ask for human help; that is a separate, explicit act.
- **Sharing switch.** It covers what comes from practice with the tutor. Results of graded activities are part of
  the academic record and stay visible to the teacher. With sharing off, the teacher's values are computed
  without tutor evidence and are labelled as such, because they can differ from the learner's.
- These are the rules for the new view. Existing staff views that show more are brought in line before staff access to it opens;
  until then only the learner can read it.
- Staff reads are audited with purpose `staff_view` (BOOK-06 Ch. 7).
- **Contest.** The learner may contest any value. A contest never edits the value: it opens a review, or a new check for a
  value that comes only from practice. An upheld contest adds a superseding observation: the old one stays in the history
  and stops counting, which the engine has to support first. The view may ship to test accounts without contest, but
  **not to real learners**.
- **Erasure** goes through the erasure service and covers the observations, states, goals, misconceptions, tutor
  sessions, the graph projection and the BKT rows.
- The retention period for this data and the legal basis of the sharing switch need confirmation by the data protection officer.

### 7. Events

No new event type. `mastery_observation.recorded` already exists and tells the graph projection which learner and
target changed; the projection then reads the values from the relational store. `mastery.updated` keeps its
present BKT shape, because several consumers depend on it.

## Alternatives

- **Evidence saturation as the visible C.** It starts from 0 and reads naturally, but it ignores whether the evidence
  agrees: eight correct answers and four out of eight get the same value (0.798).
- **Bloom engine's C.** It rewards variety of evidence, but diversity never reaches 1 without informal signals, so a learner
  assessed only by exams could never exceed 0.67.
- **Paper formula rescaled to start at 0** (`1 − SD/SD₀`). It solves the 0.423 floor, but departs from the published
  formula and gives 0.276 on its example. The `null` rule solves the same problem without a fourth formula.
- **A copy of the concepts per learner.** Rejected: it breaks concept identity, multiplies storage and makes every
  curriculum correction a migration.

## Security and governance impact

- The view gathers sensitive-learning data (BOOK-06 Ch. 9) in one response: object-level authorization is required, tenant
  scoping alone is not enough.
- Values are never used for admission, pricing or official grades (BOOK-01 Ch. 6).
- The numbers are deterministic. A language model may explain them; it never computes or ranks them.

## Migration and rollout

1. Reference test on the paper's example: written, expected to fail until step 2.
2. Canonical concept id for every mastery write; new parameter version with `confidence_model`; reference test blocking.
3. Read service for the view, behind an institution-level flag that is off by default.
4. Graph projection rebuilt from the relational store with canonical ids.
5. On completion, amend BOOK-01 Ch. 6.1, BOOK-06 L4 and Ch. 9, BOOK-09A Ch. 2 and BOOK-13 Ch. 5, and add *personal ontology*,
   *readiness* and *blocker* to the GLOSSARY.

Rollback: flag off, or a parameter version with `cutover_status = shadow`.

## Open questions

1. Words or percentages for C on screen? With a floor of 0.42, a raw percentage can mislead. To be settled with the screen design.
2. Is a half-life of 180 days right for every concept? To be calibrated on pilot data.

## Decision record

| Decision | Outcome | By | Date |
|---|---|---|---|
| (a) Confidence: paper formula | accepted | product owner and architect | 2026-12-30 |
| (b) Bayesian engine, per institution | accepted | product owner and architect | 2026-12-30 |
| (c) Readiness: geometric mean on E, plus blockers | accepted | product owner and architect | 2026-12-30 |
| (d) Decay at read time | accepted | product owner and architect | 2026-12-30 |
| Privacy (§6) | accepted | product owner and architect | 2026-12-30 |
