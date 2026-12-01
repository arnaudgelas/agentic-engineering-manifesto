# Decision Record

**Status:** DRAFT template.
**Audience:** Decision owners, auditors, evaluators, governance authorities.
**Purpose:** The durable record of one human decision: what the human was shown, what they decided and why. Required by the decision-record minimum bar in [Decision rights and the escalation path](../manifesto/manifesto-principles-05.md#decision-rights-and-the-escalation-path). Feeds the evidence bundle, the control state record, and after-action review.

**Cross-references:** [Decision brief](decision-brief.md), [decision-rights register](decision-rights-register.md).

---

## 1. Fields

| Field | Meaning |
| --- | --- |
| Record ID | Unique identifier |
| Decision point | The register entry this decision belongs to (or "unclassified fork") |
| Brief as shown | The exact brief the human saw, stored by version or content hash. Not a regenerated copy |
| Brief form | Full or compact |
| Decision | What was decided, including a reframe if the human rejected the framing |
| Rationale | Why, in the decider's words |
| Decider | Identity of the human (or, for HOTL and HOLL, the delegated authority reference) |
| Accountable human | Named person |
| Time to decide | From presentation to decision |
| Verification performed | Which claims the human checked against the trace, if any |
| Preliminary leaning (optional) | If the practice is in use: the human's view recorded before seeing the recommendation |
| Follows recommendation | Yes / No / Reframed |
| Reversibility | Whether and how it can be reversed, and any deadline |
| Outcome link | Pointer to the eventual result, added later |
| After-action note | Predicted versus actual consequences, added at review |

## 2. Handling

- The record is written when the decision is made, not reconstructed afterwards.
- **Trace data governance applies.** Briefs and records capture content that may include secrets or personal data: minimize, redact before persistence or at query time, control access, define retention, and delete on schedule (see [Principle 9](../manifesto/manifesto-principles-09.md)).
- The record feeds the decision point's evidence: escalation precision, override correctness, reframe rate, and after-action results.
- Recurring decisions with the same outcome are candidates for codification into the policy envelope.
