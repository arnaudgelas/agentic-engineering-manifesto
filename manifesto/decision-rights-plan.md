# Decision Rights, Escalation and Human Attention — Integration Plan

*How to add "who decides, and what the human sees" to the manifesto, anchored in Principle 5.*

**Status:** Proposal for review. No manifesto text has been changed by this document.
**Scope:** Additive. No principle is removed or renumbered. No existing minimum-bar sentence is edited (decision D2).

---

## 1. Thesis

Principle 5 governs what an agent may **do** (permission ceiling, tiers, blast radius). It does not govern what an agent may **decide**, nor how a human is brought into a decision. As maturity rises, execution stops being the bottleneck and decisions become the bottleneck. Three consequences follow:

1. **Decision rights must be explicit.** Without defined decision points and their rights, "who decides" defaults to whoever happens to be present, and the tier model is nominal.
2. **Human attention is the scarcest input.** Every HITL or HOTL gate spends it. A human cannot be asked every 30 seconds. More escalation is not automatically safer: past a threshold, more gates mean less scrutiny per gate.
3. **What the human sees determines the quality of the decision.** An escalation must present the right information (intent, problem, options, consequences, perspectives) in a form designed to support critical thinking, not to produce approval.

Today the corpus treats rubber-stamping as a *symptom to detect* (P5 Tier 4 prerequisites, P9 observability, P12, metrics, control-theater anti-pattern). This plan makes attention and decision rights a *design input* that sets the autonomy ceiling in advance.

## 2. What already exists (do not duplicate)

| Existing material | Location | Relationship to this plan |
| --- | --- | --- |
| Tiers 1–4, oversight patterns HITL/HOTL/HOLL/EDL, minimum bars | `manifesto/manifesto-principles-05.md` | Extend. New subsection goes after the oversight patterns. |
| Tier-by-action-class accountability table; non-delegable list | `manifesto/manifesto-principles-12.md` | Cross-reference. The non-delegable list becomes the non-delegable flag on decision points. |
| Governance-state observability, rubber-stamping signals | `manifesto/manifesto-principles-09.md` | Cross-reference. Add escalation precision to the governed signals. |
| Pattern E (Autonomy Tier Escalation at Runtime) | `companion/patterns.md` | Generalise. Its structured escalation request becomes a special case of the decision brief. |
| Pattern G (Exception-Based Governance at Scale) | `companion/patterns.md` | Align. It is the closest existing pattern to "route only exceptions to humans". |
| Risk-class pre-screener and the "review the right things" anti-pattern | `companion/patterns.md` | Reuse as the classification front end. |
| Authority/accountability matrix (cross-framework DCIE) | `governance/authority-accountability-matrix.md` | Distinct scope (authority between frameworks, not human vs agent). Link, do not merge. |
| Low-consequence resolution | `integration/low-consequence-resolution.md` | Reference for workflow-level accountability at the low end. |
| Retired term "autonomy budget" (replaced by "ceiling") | `glossary.md` | Do **not** introduce "attention budget". Use **review capacity**. |
| *Critical-thinking-driven* correction | `errata.md`, `domains/pharma.md` | Present critical thinking as this manifesto's own term. Do not attribute it to any standards body. |
| Claim ledger and numeric-claim CI | `evidence/`, `.github/workflows/` | Every number or attribution added needs a ledger row. |

## 3. Evidence base

Strength ratings: **A** = primary source checked; **B** = abstract or reputable secondary; **C** = secondary only, verify before citing.

| Claim used | Source | Strength | Caveat |
| --- | --- | --- | --- |
| Information consumes attention; design problem is allocation | Simon (1971), "Designing Organizations for an Information-Rich World" | B | Verify wording in the original. |
| Types and levels of automation; stage × level | Parasuraman, Sheridan & Wickens (2000) | B | Foundational; cite the paper itself. |
| Autonomy as the user's role (operator … observer) | Feng, McDonald & Zhang (2025), *Levels of Autonomy for AI Agents* | A | Preprint/essay; scale is a proposal. |
| Experienced users auto-approve more and interrupt more; agents stop to ask | Anthropic (Feb 2026), *Measuring agent autonomy in practice* | B | Check figures against the primary page before quoting. |
| Oversight has finite capacity; flooding attack; optimum below full escalation | Turan (2026), arXiv 2606.08919 | C | Simulated reviewers, 125 actions. Hypothesis, not proof. |
| Review effectiveness falls with size and speed | Cisco/SmartBear peer-review study | C | Vendor-sourced, dated, human-written code only. Prefer "calibrate locally"; no universal thresholds. |
| Cognitive forcing reduces overreliance, but is less liked | Buçinca, Malaya & Gajos (CSCW 2021) | B | Verify numbers in the full paper. |
| Confidence in AI ↔ less critical thinking; barriers: awareness, motivation, ability | Lee et al. (CHI 2025) | B | Self-report survey; association, not causation. |
| One-way vs two-way (reversible) decisions | Bezos, 2015 shareholder letter (published April 2016, SEC Exhibit 99.1) | A | Verified against the SEC text. The 2016 letter does not use the Type 1 / Type 2 terms. Not cited in the text so far. |
| Single decider; recommend/agree/perform/input/decide roles | Bain RAPID | B | Use only as a precedent for role clarity. |
| Pre-mortem / prospective hindsight | Klein; Mitchell, Russo & Pennington (1989) | B | Omit the "+30%" figure (untraced). |
| Intuition is trustworthy only with regular environments and fast feedback | Kahneman & Klein (2009) | A (abstract) | Basis for the delegation criterion. |
| Situation awareness | Endsley (1995), *Human Factors* 37(1):32–64 | C | Bibliography verified; the three-level content was **not** confirmed from primary text. The "out-of-the-loop" attribution was dropped because it likely belongs to a different Endsley paper. Ledger row is `unverifiable` pending a primary read. |
| Problem/solution diamonds (diverge/converge) | Design Council, Double Diamond | B | Verified: the Design Council history page says development around 2003 and sharing from 2004. The "2005" date is not supported there. Diverge/converge wording appears on the history page only. |
| Monitoring paradox, skill degradation, competence irony | Bainbridge (1983), *Automatica* 19(6):775–779 | A | 1983 theory from process control. The ~30-minute vigilance figure is Mackworth (1950) as reported; use as a design principle, not a threshold. |
| Disuse (underuse, often from false alarms) and abuse of automation | Parasuraman & Riley (1997), *Human Factors* 39(2):230–253 | B | Disuse and abuse supported by the publisher abstract/snippet; the definition of misuse as over-reliance was not verified, so the text does not use it. |
| Shared human-AI mental-model alignment via after-action review | arXiv 2503.19607 | C | Early preprint. |

Known gap: no controlled human-subject study of approval fatigue for *agent* oversight was found. Say so in the text.

## 4. Target design

### 4.1 Decision rights: decision points and three questions (decision D1 = C+)

No new pattern taxonomy. The existing oversight patterns (HITL, HOTL, HOLL, EDL) remain the structural vocabulary. What is new:

- **Unit of classification: the decision point.** A decision point is a recurring type of fork inside a task (for example "dependency choice", "retry versus abort", "schema change"). The register is keyed on decision points, not on work-item classes.
- **Three questions per decision point.**
  1. **Who frames?** Who defines the problem statement and generates the options.
  2. **Who decides?** Derived by lookup from the oversight pattern (HITL: human; HOTL and HOLL: agent; EDL: qualified human). It is never free text, so it cannot contradict the pattern.
  3. **Who is accountable?** Always a named human (P12). Agents never hold accountability.
- **Non-delegable flag** for decision points on the P12 list (accept residual risk, approve production exposure, waive controls).
- **Human reframe right.** For HITL and EDL decision points, the human may reject the framing and request different options. The brief's option-diversity rule supports it.
- **Default for unclassified forks:** escalate, or take the most restrictive permitted pattern. Never proceed on agent discretion alone.
- **Classification coverage** is reported: the share of observed forks that matched a registered decision point. Unmatched forks found in traces become candidates for registration (the precedent-to-policy loop).
- **Lifecycle.** Moving a decision point to a less restrictive pattern requires evidence (escalation precision, override correctness, after-action results). Reversion triggers are defined in advance, in the manner of the HOLL conditions. Demotion after failure is symmetrical.
- **Counting unit:** decision instances observed in traces, not work-item classes.

Plain headline for the P5 text: *Decision rights answer three questions: who frames, who decides, who answers.*

### 4.2 Classification criteria

A decision point is assigned an oversight pattern using:

- **Reversibility** (one-way vs two-way) and the irreversibility window.
- **Blast radius** (P5).
- **Novelty** and whether the case is inside the specified distribution.
- **Outcome verifiability and feedback speed.** This is the main delegation rule. Delegate where outcomes are verifiable and feedback is fast (for example, an evaluation suite). Where feedback is slow or absent, keep a human or expert and require structured analysis.
- **Non-delegability** under P12.
- **Time-criticality** (cost of waiting for a human).

Agent self-reported confidence is **not** a criterion. P9 already treats model-authored rationale as an untrusted assertion.

### 4.3 Escalation design

- **Pre-defined triggers**, not agent discretion alone: envelope boundary, irreversible step, conflicting evidence, novelty, repeated failure, cost ceiling.
- **Rationing:** non-urgent decisions batched into digests; default-on-timeout allowed only for reversible decisions; interruption rate treated as a measured target.
- **Monitoring by exception.** HOTL must not rely on continuous human vigilance (Bainbridge; Mackworth). Detection is automatic; humans receive exceptions.
- **Precedent to policy.** Every human decision is recorded; recurring decisions are codified into the envelope, which reduces future escalations. This extends the EDL codification rule to all human decisions.

### 4.4 Decision brief (what the human sees)

1. **Frame:** original intent; problem statement (explicitly challengeable); what is being decided.
2. **Situation:** current state, evidence with provenance, known unknowns. Organised as perceive / comprehend / project (situation awareness).
3. **Options (3–5):** genuinely diverse, always including *defer / do nothing* and, where possible, a *reversible probe*. Each has pros, cons, how it could fail (pre-mortem), projected consequences, who is affected, and the perspectives involved.
4. **Recommendation:** in the full-form brief, shown **after** the alternatives (decision D4); the compact form may lead with it. Includes assumptions and what would change it. No raw confidence score. Recommended practice, not required: the human records a preliminary leaning before seeing the recommendation (to be tested in the pilot).
5. **Logistics:** deadline, default if no response, reversibility, and how to verify the key claims against the trace and how long that takes.

Design rules: bounded length (about one page); every material claim checkable against the trace; briefs are untrusted assertions until checked.

**Normative shape (decision D3 = A2).** P5 states *properties*, not a field list (about 12–14 lines). The brief must let the human:
1. see what is being decided and challenge the framing;
2. see genuine alternatives and the consequences and failure modes of each;
3. verify the key claims within a stated time;
4. know the deadline and the default if no response;
5. see raw evidence (quoted, with provenance) separately from the agent's synthesis;
6. (full form only) see the alternatives before the recommendation;
and the brief as shown must be recorded (decision record). Field names live only in the template, so there is a single definition.

**Two forms, chosen per decision point in the register.**
- *Full brief:* non-delegable (P12), Tier 3, novel or irreversible decisions, and expert (EDL) review. Diversity floor: at least two materially different alternatives besides "defer", or a recorded reason fewer exist. "Defer" does not count toward the floor.
- *Compact brief:* routine, reversible HITL decisions, and time-critical cases. Carries: what is decided, the consequence, how to verify, deadline and default, and a link to the full brief.

**Decision record (required).** The brief as shown (versioned or hashed), the decision, the rationale, the decider's identity, time-to-decide, and a link to the eventual outcome for after-action review. It feeds the existing evidence bundle and control state record. P9 trace data governance applies (redaction, retention, access control).

**Independent adequacy check.** Automated completeness validation (the schema, if T2.5 is done) plus periodic sampled audit by someone other than the brief's author; reframe rate and override correctness are outcome signals. The properties are reasoned from adjacent research and are to be revisited after the pilot (T4.1).

### 4.5 Keeping humans capable

- Periodic situation digests for HOTL and Tier 4 owners, so their model of the system does not decay.
- Takeover drills so that reversion from HOLL to a stricter pattern is real.
- Reviewer qualification for D4 and D5.
- After-action review: compare predicted and actual consequences; use the result to adjust decision points' patterns and escalation thresholds.

Normative footprint (D6 = A): one sentence in the P5 subsection, scoped to patterns that rely on a human acting (HOTL intervention, HOLL reversion): *the named humans' ability to intervene is exercised and evidenced at a defined cadence.* No new minimum bar; the detail above lives in `adoption/roles.md` and `companion/principles-05.md`.

### 4.6 Metrics

Escalation rate; decision latency; override rate; rubber-stamp rate; share of decision instances delegated (counted from traces); reversal rate after approval. Add:

- **Classification coverage:** share of observed forks matching a registered decision point.
- **Reframe rate:** how often a human changed the problem framing or the option set (a low rate on HITL decision points can indicate nominal oversight, a very high rate indicates poor framing by the agent).
- **Escalation precision:** share of escalations that changed or informed the decision (low precision signals disuse risk).
- **Override correctness:** share of human overrides later confirmed right.
- **Prediction calibration:** predicted vs actual consequence in after-action reviews.

All thresholds are heuristics to be calibrated locally; none is universal.

### 4.7 Draft minimum bars

- *Decision rights:* If the decision points in an agent's work have no stated framer, decider and accountable human, who decides is whoever happens to be present, and the tier model is nominal.
- *Unclassified forks:* If a fork with no registered decision point can be resolved on agent discretion alone, decision rights exist only on paper.
- *Escalation:* If escalation relies only on agent discretion, or its precision is not measured, it is either silent or noise.
- *Brief:* If a human-decided brief cannot be checked against the trace within its stated verification time, the human is approving a narrative.
- *Decision record:* If the brief as shown to the human is not recorded alongside the decision, the decision cannot be audited or learned from.
- *(HOTL, additive per D2; the existing HOTL bar sentence is unchanged):* In addition to the HOTL minimum bar above, HOTL that depends on continuous human vigilance is not providing oversight; detection must be automatic and humans must receive exceptions.

## 5. Decisions (all resolved)

| ID | Decision | Recommended default |
| --- | --- | --- |
| D1 | ~~Five decision classes, or fewer~~ **DECIDED: C+.** No new pattern taxonomy; decision points as the unit; three questions (frames / decides / accountable); default-escalate for unclassified forks; lifecycle; counting by instances (section 4.1) | Decided |
| D2 | ~~Strengthen the existing HOTL minimum bar~~ **DECIDED: B + C2.** Leave the existing HOTL bar sentence untouched; add a separate monitoring-by-exception bar with a pointer sentence in the HOTL paragraph (B); plus a definitional gloss of "detection", a seeded-exception measurement protocol, a reachability requirement and a review-prompt update (C2) | Decided |
| D3 | ~~Brief fields as a normative minimum in P5, or template only~~ **DECIDED: A2.** Short property-based normative minimum in P5 (not a field list); two forms (full and compact) chosen per decision point; diversity floor for the full form; required decision record; independent adequacy check; evidence separated from synthesis; template holds the field definitions | Decided |
| D4 | ~~"Options before recommendation" required for D5 and Tier 3~~ **DECIDED: Option A.** For the full-form brief only (non-delegable, Tier 3, novel or irreversible decisions, EDL), the recommendation is not shown before the alternatives; the compact form may lead with it. A human-first commit step is recommended practice, not required, and is tested in the pilot | Decided |
| D5 | ~~Phase at which a decision-rights register becomes required~~ **DECIDED: tier-triggered, stated simply.** Normative rule (P5, phase matrix): any decision point where an agent operates at Tier 2 or above has a register entry; entries at Tier 3 and above also complete the extended fields. One template with core and extended column groups. Adoption docs use phase wording (Phase 3→4: core entries; Phase 4→5: extended fields and fork detection). The tier is what permissions actually allow (P5 tool-authorization bar), not what is declared | Decided |
| D6 | ~~Human-upkeep detail (digests, drills, qualification) location~~ **DECIDED: Option A.** One normative sentence in the P5 decision-rights subsection, scoped to patterns that rely on a human acting (HOTL intervention, HOLL reversion): the named humans' ability to intervene is exercised and evidenced at a defined cadence. No new minimum bar. Detail in `adoption/roles.md` and `companion/principles-05.md`; intervention exercises added to the seeded-exception protocol (T1.3b); review prompt tests it. Known weakness: not in the conformance checklist, so recorded as a revisit trigger (T4.3) | Decided |
| D7 | ~~Plain terms in normative text; design-thinking and mental-model vocabulary only in the bridge~~ **DECIDED: Option C.** Normative text (P5, P9, P12, minimum bars, checklist) uses plain terms only. Companion and adoption guidance may use terms of art, each with a plain gloss and a citation at first use. The vocabulary bridge carries rows for "design thinking" and "mental model" in its existing row format (what practitioners mean, provenance and date, evidence class, covering AEM construct). No "critical thinking" row unless requested, given the attribution history in `errata.md`. Beware the informal use of "mental model" already present in the companion | Decided |
| D8 | ~~Work on a branch, one commit per file group, no push~~ **DECIDED: Option A with rules.** Branch `docs/decision-rights` from `main`; explicit paths staged only, and `ref/` never enters a commit; the plan file is the first commit (publish status decided at T3.5); the monitoring-by-exception change (T1.3) is its own commit; `index.html` rebuilt and committed last, after the coverage, anchor and numeric-claim checks pass; conventional subjects (for example `docs(p5): …`) with the attribution trailer; no push and no PR without explicit instruction | Decided |

## 6. Work breakdown

Priorities: **P0** blocks everything; **P1** core normative content; **P2** supporting guidance and templates; **P3** polish and follow-ups. Effort: S (under 1 hour), M (1–3 hours), L (over 3 hours).

### Phase 0 — Preparation (P0)

**T0.1 Resolve decisions D1–D8.** DONE: all eight decisions are recorded in section 5. *Effort:* S.

**T0.2 Create a working branch (D8).** `docs/decision-rights` from `main`; one commit per file group; stage explicit paths only (never `git add -A`); `ref/` never committed; no push. *Acceptance:* branch exists; `main` untouched; `git status` shows `ref/` still untracked. *Effort:* S.

**T0.3 Verify primary sources.** Check the sources rated B or C in section 3 against originals (Endsley 1995; Parasuraman & Riley 1997; Buçinca et al. 2021; Lee et al. 2025; Anthropic page; Turan preprint; Design Council page; Bezos letter year). *Acceptance:* verified quotation and canonical URL for each claim intended for the text; unverifiable claims dropped. *Recommendation:* use a verifier that did not draft the text (the ledger's standing rule). *Effort:* M.

**T0.4 Add ledger rows.** One row per cited number or attribution, per `evidence/claim-ledger-schema.md`. *Acceptance:* the numeric-claim CI passes. *Depends on:* T0.3. *Effort:* M.

### Phase 1 — Core normative content (P1)

**T1.1 P5: add subsection "Decision rights and the escalation path"** to `manifesto/manifesto-principles-05.md`, after the four oversight patterns and before their minimum bars.
- Content: thesis in three sentences; decision points and the three questions (4.1); classification criteria and delegation rule (4.2); escalation triggers and rationing (4.3); one paragraph on review capacity bounding the tier ceiling; the one-sentence human-capability statement (D6).
- Constraints: use "review capacity" and "decision rights"; no "budget"; no universal numeric thresholds; state the evidence gap on approval fatigue.
- *Acceptance:* the section stands alone, links to P9 and P12, adds no new numbers without ledger rows. *Depends on:* T0.1, T0.4. *Effort:* L.

**T1.2 P5: add three minimum bars** (decision rights, escalation, brief) in the existing italic "Minimum bar (…)" style. *Acceptance:* each bar is falsifiable and phrased as the existing bars are. *Depends on:* T1.1. *Effort:* S.

**T1.3 P5: HOTL monitoring by exception (D2 = B + C2).** Do **not** edit the existing HOTL minimum-bar sentence. Instead, in its own commit:
- add a separate minimum bar, worded "in addition to the HOTL minimum bar above" (HOTL that depends on continuous human vigilance is not providing oversight; detection is automatic and humans receive exceptions);
- add one non-normative pointer sentence in the HOTL paragraph;
- add a definitional gloss next to the existing bar: "detection" means an automated mechanism that routes exceptions to a named responder, and a human watching a dashboard is not a detection mechanism;
- add the reachability requirement: a named responder and a backup, with acknowledgment time measured, not only notification time.
Ask the repo owner whether the gloss warrants an `errata.md` or changelog entry (no precedent for clarifications was found). *Acceptance:* the original bar sentence is byte-identical; the new bar and gloss do not contradict the irreversibility-window arithmetic. *Effort:* S.

**T1.3b Seeded-exception measurement protocol (D2 = C2).** In `companion/principles-05.md` ("Auditing Tier Compliance"): inject synthetic exceptions and measure detect, notify and acknowledge latency; repeat at a defined cadence including off-hours; retain the evidence. Include an intervention exercise (D6): the responder performs the actual intervention or reversion step in a safe environment, and the time taken is recorded. *Acceptance:* the protocol makes "measured and confirmed" in the existing bar testable. *Depends on:* T1.3. *Effort:* M.

**T1.3c Review-prompt update (D2 = C2).** In `review/prompts/prompt-03b-loop-build.md`, make "Met" for "Irreversibility window measured" require seeded-test evidence of automated detection and responder reachability. *Depends on:* T1.3b. *Effort:* S.

**T1.4 P12: cross-reference.** Add a short passage tying the non-delegable list to class D5, and stating that the decision brief is the visibility mechanism that makes accountability real. *Acceptance:* no duplicate definitions; link back to P5 anchor. *Depends on:* T1.1. *Effort:* S.

**T1.5 P9: add escalation precision** to the governance-state signals list. *Acceptance:* one sentence plus link. *Depends on:* T1.1. *Effort:* S.

**T1.6 Update the principles overview and manifesto summary** (`manifesto/manifesto-principles.md`, `manifesto/manifesto.md`) only where they restate P5's scope. *Acceptance:* summaries mention decision rights without new claims. *Effort:* S.

### Phase 2 — Guidance and templates (P2)

**T2.1 Companion extension.** Add to `companion/principles-05.md`: how to classify decisions, delegation rule worked examples, escalation rationing, the human-capability section (digests, drills, qualification), and after-action review. *Depends on:* T1.1. *Effort:* L.

**T2.2 New pattern.** Add "Pattern I — Decision Brief and Escalation Path" to `companion/patterns.md`, next to Pattern E and Pattern G. Include one worked example (for instance a schema-migration decision with three options and a reversible probe). Update Pattern E to point to it, and Pattern G to cross-reference. *Acceptance:* pattern names a trigger, brief, human response, recorded precedent, and outcome review. *Depends on:* T1.1. *Effort:* L.

**T2.3 Decision brief template (D3 = A2).** `operational-templates/decision-brief.md`: the single definition of field names, with both forms (full and compact), the diversity floor for the full form, the evidence-versus-synthesis separation, guidance notes and a short checklist for the human ("what would change my mind", "how long to verify"). *Effort:* M.

**T2.13 Decision record template.** `operational-templates/decision-record.md` (or a section of T2.3): the brief as shown (version or hash), decision, rationale, decider identity, time-to-decide, outcome link. Specify how it feeds the evidence bundle and control state record, and apply P9 trace data governance. *Depends on:* T2.3. *Effort:* M.

**T2.14 Brief adequacy audit.** In the companion guidance: automated completeness validation, sampling rate and sampler independence (not the brief's author), what auditors look for (strawman options, boilerplate failure modes, blended evidence and synthesis), and how findings feed back into the brief template. *Depends on:* T2.3. *Effort:* M.

**T2.4 Decision-rights register template.** `operational-templates/decision-rights-register.md`: one row per **decision point** (framer, oversight pattern, decider [derived by lookup, read-only], accountable human, non-delegable flag, reframe right, tier, triggers, qualification, verification time, default-on-timeout, evidence for current pattern, reversion triggers, review cadence). Include a validity rule that rejects pattern/decider combinations that contradict each other. Two column groups (D5): **core fields** for every entry (framer, oversight pattern, decider, accountable human, triggers, default); **extended fields** for entries at Tier 3 and above (brief form, lifecycle evidence, coverage tracking, and at Tier 4 reversion triggers and compliance-audit cadence). *Effort:* M.

**T2.5 Optional machine-readable schemas** following the evidence-bundle precedent: a JSON schema for the brief and the register, with one conformant and one invalid fixture each. *Decision:* only if you want automation to validate briefs. *Effort:* L. *Priority:* lower end of P2.

**T2.6 Phase matrix (D5).** Add one sentence in tier terms to the P5 phase-table note and to `governance/phase-level-matrix.md`: any decision point where an agent operates at Tier 2 or above has a register entry; Tier 3 and above also complete the extended fields. No new phase row, since the phase already caps the tier. *Acceptance:* the sentence agrees with the phase-to-tier table and states that tier means what permissions actually allow. *Effort:* S.

**T2.7 Glossary.** Add: decision rights; decision point; framer; classification coverage; reframe right; decision brief; escalation precision; review capacity; monitoring by exception. Resolve any term collision noted in the glossary's appendix. *Effort:* S.

**T2.11 Decision-point lifecycle.** In the companion guidance (T2.1) and the register template (T2.4), specify promotion and demotion of a decision point's oversight pattern: evidence required, who approves, reversion triggers defined in advance, and how a demotion after failure is recorded. *Acceptance:* a worked example of one promotion and one demotion. *Depends on:* T1.1. *Effort:* M.

**T2.12 Fork detection and unclassified-fork handling.** Describe how decision points are discovered from traces (P9), how unmatched forks are handled by default (escalate or most restrictive pattern), and a manual-registration path for phases without trace instrumentation. *Acceptance:* guidance names the minimum trace fields needed to recognise a fork. *Depends on:* T1.1. *Effort:* M.

**T2.8 Metrics.** Add the metrics in 4.6 (including classification coverage and reframe rate) to `adoption/metrics.md`, framed as calibrate-locally heuristics, and map each to a failure mode (misuse, disuse, abuse of automation). *Effort:* M.

**T2.9 Adoption docs (D5: phase wording here).** `adoption/roles.md` (who owns decision points; reviewer qualification), `adoption/path.md` and `adoption/playbook.md` (Phase 3→4 deliverable: core register entries, which also provide the oversight-load baseline for the Phase 4→5 gate "oversight load stable while output scales"; Phase 4→5 deliverables: extended fields and fork detection from the new trace standards), `adoption/pilot.md` (pilot the brief on one decision point first). *Effort:* M.

**T2.10 Vocabulary bridge (D7 = C).** Add rows to `companion/vocabulary-bridge.md`, in its existing row format, for "design thinking" and "mental model", mapped to the constructs that cover them (problem framing and diverse alternatives; situation digest and after-action review). Each row states provenance and date and an evidence class, and may honestly conclude "AEM has no position" where that is true. Note the informal use of "mental model" elsewhere in the companion. No new obligation is created by a row. *Effort:* S.

### Phase 3 — Integration and conformance (P2/P3)

**T3.1 Definition of Done and conformance checklist.** Decide whether any decision-rights condition belongs in `manifesto/manifesto-done.md` or only in `manifesto/conformance-checklist.md`. *Recommendation:* checklist only for now; do not change the seven DoD conditions. *Effort:* S.

**T3.2 Authority matrix cross-reference.** One link in `governance/authority-accountability-matrix.md` clarifying scope difference (authority between frameworks vs human/agent decision rights). *Effort:* S.

**T3.3 Domain files.** Add one line per regulated domain where a non-delegable decision point interacts with a hard autonomy cap (start with `domains/medical-devices.md`, `domains/aviation.md`, `domains/financial-services.md`). Avoid adding regulatory claims without ledger rows. *Effort:* M. *Priority:* P3.

**T3.4 Review prompts.** Add decision-rights checks to the relevant files in `review/prompts/` (for example the autonomy and maturity prompts) so future reviews test the new minimum bars. *Effort:* M. *Priority:* P3.

**T3.8 Conformance checklist rows.** `manifesto/conformance-checklist.md` states that each row restates a minimum-bar sentence verbatim. For every new minimum bar added in T1.2 and T1.3 (decision rights, unclassified forks, escalation, brief, monitoring by exception), add the corresponding P5 row text, restated directly from the bar. Do not add rows that have no bar. *Acceptance:* each new bar appears in the checklist word-for-word. *Depends on:* T1.2, T1.3. *Effort:* S.

**T3.5 Build and link hygiene.** Register any new `.md` file in `build.mjs` (sections and `sourceAliases`) or confirm it is deliberately unpublished; run `node tools/check-build-coverage.mjs`; run `node build.mjs`; run the anchor cross-reference check and the numeric-claim check from `.github/scripts/`. *Acceptance:* all checks pass; no dead anchors; generated HTML rebuilt. *Depends on:* all content tasks. *Effort:* M.

**T3.6 Consistency read-through.** Confirm that no normative sentence (principles, minimum bars, checklist rows) uses a term of art (D7), and that every term of art in guidance has a plain gloss and a citation at first use. Search for stale phrasing that implies per-action human approval is always the goal, and for "budget" misuse. Confirm the Tier 4 disclosure tone (no validated deployment) is mirrored: no claim that these thresholds are validated. *Effort:* S.

**T3.7 Independent review.** Run the repository's review skill or an independent reviewer on the diff. *Acceptance:* findings triaged; none open at P0/P1 severity. *Effort:* M.

### Phase 4 — Follow-ups (P3)

**T4.1 Pilot evidence.** Run the brief on a real decision point and record escalation precision, decision latency and override correctness. Compare with and without the optional human-first commit step (D4). Publish as a failure/learning record if results are poor.

**T4.2 Human-subject study design.** Draft a protocol for the missing evidence (approval fatigue for agent oversight), or watch for one.

**T4.3 Revisit after the pilot:** whether the monitoring-by-exception bar should be folded into the HOTL bar (D2); whether a drill or intervention-capability bar is warranted, since the D6 sentence is not tested by the conformance checklist; and whether the register's core and extended field split (D5) is right.

## 7. Sequencing and commits

1. T0.x (branch, decisions, source verification, ledger).
2. T1.1–T1.2 as one commit. T1.3 as its own commit. T1.4–T1.6 as one commit.
3. T2.1–T2.2 (guidance), then T2.3–T2.5 (templates), then T2.6–T2.10 (supporting edits). One commit per group.
4. T3.x (integration, then build and checks, then review).
5. Rebuild HTML last, in its own commit, following the repository's existing practice.

## 8. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Overclaiming from thin evidence (preprints, vendor study, self-report survey) | Evidence ratings (section 3); drop unverifiable claims; state the gap explicitly |
| Reusing the retired "budget" framing | Use "review capacity"; glossary check in T3.6 |
| Crediting a standards body for critical thinking | Own-term framing; no external attribution |
| P5 grows too long (already 183 lines) | Keep P5 text to the core; push detail into companion, pattern and templates |
| Brief becomes a persuasion artifact | Options-before-recommendation; check claims against the trace; genuine "do nothing" option |
| The brief itself consumes attention | Bounded length; verification time stated; batch non-urgent decisions |
| Delegation rule misapplied to slow-feedback domains | Rule requires verifiable outcomes *and* fast feedback; otherwise human or expert |
| Edit to HOTL bar contradicts existing meaning | Separate commit; errata check; preserve the irreversibility-window condition |
| New files silently unpublished | T3.5 coverage check |
| Register overload from too many decision points (C+) | Start with the few highest-volume decision points; grow from trace-observed forks |
| Default-escalate for unclassified forks floods humans early | Pair with batching and timeouts; start with narrow scope; track classification coverage |
| Fork detection depends on trace maturity | Manual registration path for early phases (T2.12) |
| Framing power stays with the agent despite HITL | Human reframe right; option-diversity rule; reframe-rate signal |

## 9. Definition of done for this plan

- Decisions D1–D8 recorded.
- P5 contains the decision-rights subsection and three minimum bars; P12, P9 and the overview cross-reference it.
- Companion guidance, Pattern I and both templates exist and link to the normative text.
- Glossary, metrics, roles and phase matrix are updated consistently.
- Every added number or attribution has a verified ledger row; the numeric-claim and anchor checks pass; the build-coverage check shows no silently unpublished file.
- An independent review of the diff has no open P0/P1 findings.

## 10. Implementation status (2026-12-01)

Written on branch `docs/decision-rights` and **not yet committed**: the branch guard blocked the commit and the override was not approved.

**Done:** P5 subsection and six minimum bars (T1.1, T1.2, T1.3 as an additive bar plus gloss and pointer, per D2); P12 and P9 cross-references (T1.4, T1.5); extended guidance, including the seeded-exception protocol, lifecycle, fork detection, adequacy audit and human-capability material (T2.1, T2.11, T2.12, T2.14, T1.3b); Pattern I and pointers from Patterns E and G (T2.2); brief, register and record templates (T2.3, T2.4, T2.13); phase-matrix sentence (T2.6); glossary (T2.7); metrics (T2.8); adoption path, roles and pilot (T2.9); vocabulary-bridge rows (T2.10); authority-matrix cross-reference (T3.2); conformance-checklist rows (T3.8); review prompt 03b (T1.3c); claim-ledger rows CL-0002 to CL-0009 (T0.3, T0.4); anchor check clean; `index.html` rebuilt (T3.5).

**Deferred:** optional JSON schemas (T2.5); domain-file lines (T3.3); decision-rights checks in other review prompts (T3.4); independent diff review (T3.7); all of Phase 4.

**Known gaps:** CL-0008 (Endsley) is `unverifiable` pending a primary read; CL-0004, CL-0007 are `low` confidence; the plan file and the three new templates are not in the published `sections` list (same status as 50+ existing files, per `tools/check-build-coverage.mjs`).
