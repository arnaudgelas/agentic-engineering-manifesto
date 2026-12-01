# Decision-Rights Register

**Status:** DRAFT template — calibrate every value to your domain, risk class and review data before use.
**Audience:** Domain owners, engineering stewards, governance authorities, reviewers, internal audit.
**Purpose:** Record, for each decision point where an agent operates, who frames it, who decides it, who answers for it, when it escalates, and what the human sees. Operationalizes [Decision rights and the escalation path](../manifesto/manifesto-principles-05.md#decision-rights-and-the-escalation-path) in Principle 5.

**Cross-references:** [Decision brief](decision-brief.md), [decision record](decision-record.md), [Extended guidance](../companion/principles-05.md#decision-rights-escalation-and-human-attention-extended-guidance), [Pattern I](../companion/patterns.md#pattern-i-decision-brief-and-escalation-path).

---

## 1. When an entry is required

Any decision point at which an agent operates at **Tier 2 or above** has an entry. "Tier" means what the agent's permissions actually allow, not what is declared. Entries at **Tier 3 and above** also complete the extended fields. **Tier 4** entries add reversion triggers and an audit cadence.

A decision point is a recurring kind of fork inside a task (for example "dependency choice", "retry versus abort", "schema change"). Register the high-volume and high-consequence ones first; grow the register from forks observed in traces.

## 2. Core fields (every entry)

| Field | Meaning | Notes |
| --- | --- | --- |
| Decision point | Name of the recurring fork | Plain name; one decision point per row |
| Framer | Who defines the problem and generates the options | Agent, human, or both. A human with the reframe right can reject the framing and request different options |
| Oversight pattern | HITL, HOTL, HOLL or EDL | From Principle 5 |
| Decider | Derived from the pattern: human (HITL, EDL) or agent (HOTL, HOLL) | **Read-only.** Never free text; it must agree with the pattern |
| Accountable human | A named person (or named role with a current holder) | Always a human (P12) |
| Non-delegable | Yes / No | Yes for decisions P12 reserves to humans; then pattern must be HITL or EDL |
| Escalation triggers | Conditions that send the fork to a human | For example: leaves the envelope, irreversible step, conflicting evidence, novelty, repeated failure, cost ceiling |
| Default | What happens if no human responds in time | A default on timeout is allowed only for reversible decisions; otherwise defer |

**Validity rule.** An entry is invalid if the decider does not follow from the pattern, if a non-delegable decision point is not HITL or EDL, or if the accountable human is not a human.

## 3. Extended fields (Tier 3 and above)

| Field | Meaning |
| --- | --- |
| Brief form | Full or compact (see the [decision brief](decision-brief.md)). Full for non-delegable, Tier 3, novel or irreversible decisions and for expert review |
| Qualification | Who may decide (EDL and non-delegable entries); where their qualifications are documented |
| Verification time | How long checking the key claims in the brief against the trace should take |
| Evidence for the current pattern | Escalation precision, override correctness, after-action results, with the review period |
| Coverage tracking | How the share of observed forks that matched a registered decision point is measured, or "manual: not measurable" |
| Audit sampling | Sampling approach for the brief adequacy audit, and who samples (not the brief's author) |
| Interruption target | The target rate of human requests for this decision point and per person |
| Review cadence | When the entry's evidence is next reviewed; a stale entry is handled under the most restrictive permitted pattern |

## 4. Tier 4 fields

| Field | Meaning |
| --- | --- |
| Reversion triggers | Conditions, defined before deployment, that move the decision point to a more restrictive pattern |
| Compliance audit cadence | How often in-envelope actions are checked against behavioral intent |
| Intervention exercise | Date and result of the last exercise of reversion or intervention |

## 5. Unclassified forks

A fork that matches no entry is escalated, or handled under the most restrictive pattern permitted. It is never resolved on agent discretion alone. Record each such fork and review the list at the register's review cadence as candidates for registration.

## 6. Example entry (illustrative)

| Field | Value |
| --- | --- |
| Decision point | Dependency choice |
| Framer | Agent (human may reframe) |
| Oversight pattern | HITL |
| Decider | Human (derived) |
| Accountable human | Domain owner, payments platform |
| Non-delegable | No |
| Escalation triggers | New dependency; license class change; advisory on any candidate |
| Default | Defer |
| Brief form | Full |
| Verification time | Stated in each brief |
| Evidence for the current pattern | Override correctness and escalation precision reviewed quarterly |
| Coverage tracking | Matched from tool-call traces |
| Audit sampling | Security reviewer samples briefs |
| Review cadence | Quarterly |

## 7. Lifecycle notes

- **Promotion** to a less restrictive pattern needs evidence in the fields above and pre-defined reversion triggers.
- **Demotion** is immediate on a failure the current pattern should have caught, and is recorded with the reason.
- Counting uses decision **instances** from traces, not entries.
