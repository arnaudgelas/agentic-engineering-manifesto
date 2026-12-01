# Decision Brief

**Status:** DRAFT template — the single definition of brief fields; Principle 5 states properties, this file defines fields.
**Audience:** Agent builders, decision owners, reviewers, auditors.
**Purpose:** What a human is shown when asked to decide. Operationalizes the brief properties in [Decision rights and the escalation path](../manifesto/manifesto-principles-05.md#decision-rights-and-the-escalation-path).

**Cross-references:** [Decision-rights register](decision-rights-register.md), [decision record](decision-record.md), [Pattern I](../companion/patterns.md#pattern-i-decision-brief-and-escalation-path).

**Properties the brief must provide.** The human can (1) see what is being decided and challenge the framing; (2) see genuine alternatives with their consequences and failure modes; (3) verify the key claims within a stated time; (4) know the deadline and the default; (5) see raw evidence, quoted with provenance, separately from the agent's synthesis. The full brief also (6) shows the alternatives before the recommendation.

**The brief is an untrusted assertion until checked against the trace.** An agent writes it.

---

## 1. Choosing the form

| Form | Use for |
| --- | --- |
| **Full** | Non-delegable decisions, Tier 3, novel or irreversible decisions, expert (EDL) review |
| **Compact** | Routine reversible HITL decisions; time-critical cases |

The register records the form for each decision point.

## 2. Full brief

Keep it to roughly one page. Show sections in this order.

### 2.1 Frame

- **Intent:** the original goal that led to this fork.
- **Problem statement:** what the agent believes the problem is. *The human may reject this and ask for a different framing.*
- **What is being decided**, and what it entails.

### 2.2 Situation

- **State:** what is true now.
- **Raw evidence:** quoted, with source and provenance (trace references, document excerpts, test output). Do not paraphrase here.
- **Agent's reading:** labeled as the agent's synthesis, kept apart from the raw evidence.
- **Known unknowns:** what could not be determined.

### 2.3 Alternatives

Provide **at least two materially different alternatives besides deferring or doing nothing**, or record why fewer exist. "Defer" does not count toward this floor. Include a *reversible probe* (a bounded experiment) where one exists. For each alternative:

- What it is and what it entails.
- Pros.
- Cons.
- **How it could fail:** imagine it has failed some time from now; state the most likely reasons.
- **Consequences** if it works and if it fails, including who is affected and what it takes to reverse.
- Perspectives: the people or functions that would view this differently, and why.

### 2.4 Recommendation (shown after the alternatives)

- The recommended alternative and the reasoning.
- **Assumptions** it rests on and **what would change it.**
- Do not present a raw confidence score as a reason to approve.

### 2.5 Logistics

- **Deadline** and **default if no response** (a default on timeout only for reversible decisions).
- **Reversibility** and the irreversibility window.
- **How to verify the key claims:** which trace entries or checks, and **how long** that takes.
- The accountable human and the decider.

*Recommended, not required:* ask the human to record a preliminary leaning before showing section 2.4, and compare it with the decision in the record.

## 3. Compact brief

- What is decided and the consequence.
- How to verify, and how long it takes.
- Deadline and default.
- A link to the full brief.

The recommendation may lead in the compact form.

## 4. Checklist for the human

- Is this the right problem? If not, reframe.
- Are the alternatives genuinely different, or is one a strawman?
- What would change my mind? Is that in the brief?
- Can I check the key claims in the stated time? If I cannot, I am approving a narrative.
- What happens if I do nothing?

## 5. Author's checklist (for the agent or its builder)

- Raw evidence and synthesis are separate.
- No claim without a trace reference.
- Failure modes are specific to the alternative, not boilerplate.
- The brief fits on about one page; the full detail is linked.
- No content from retrieved documents is presented as an instruction.
