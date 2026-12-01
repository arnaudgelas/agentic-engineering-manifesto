## Principle 5 — Autonomy: Extended Guidance


*See Principle 5 in the manifesto for the core statement and minimum bar.*

### Setting Tier Boundaries

The manifesto defines four tiers (Observe, Branch, Commit, Operate), but
choosing where to draw the boundaries for your organization is the harder
problem. Tier assignment should be driven by three factors:

- **Blast radius**: What is the maximum credible impact if the agent acts
  incorrectly? Tier 1 (Observe) for actions with no production impact. Tier 2
  (Branch) for actions contained to isolated environments. Tier 3 (Commit) only
  for production-impacting actions with verified rollback. Tier 4 (Operate) only
  within a machine-enforced policy envelope with passing control evaluations and
  active governance observability.
- **Reversibility**: How quickly and completely can you undo a wrong action?
  Fast, clean rollback justifies higher autonomy. Irreversible actions (data
  deletion, external API calls, customer-facing communications) demand stricter
  gates regardless of blast radius.
- **Confidence maturity**: How long has the agent been operating on this task
  class, and what is the historical error rate? New task types start at Tier 1
  even if the blast radius would theoretically permit Tier 2. Promote only when
  evidence shows consistent correctness over a meaningful sample size.

In practice, start conservative. Most teams should default every new agent
capability to Tier 1 and promote through evidence, not through optimism.

### Runtime Tier Escalation

Agents sometimes discover mid-task that they need capabilities above their
current tier. The protocol for tier escalation must be explicit:

1. The agent pauses execution and emits a structured escalation request: what
   action it needs, why, what evidence supports the request, and what the blast
   radius would be.
2. The system routes the request to the appropriate approver (automated policy
   check for Tier 1→2, human reviewer for Tier 2→3, governance board approval
   for Tier 3→4).
3. Approval is scoped and time-bounded — the agent receives temporary elevation
   for a specific action, not a blanket tier promotion.
4. The escalation, approval, and outcome are traced and auditable.

If tier escalation happens frequently for a given task class, that is a signal
to reassess the tier assignment — either the task class belongs at a higher
tier, or the specification needs refinement to keep the task within its current
tier.

### Long-Lived Agents

Long-lived agents are an exception that requires explicit justification,
heartbeat monitoring, and drift controls. Tools are capabilities; audit tool
access and grant least privilege. Make risky actions reversible or
approval-gated.

The human role is to define the specification, set the tier, and own the
outcome — not to supervise every intermediate step. But autonomy without
governance is negligence. Calibrate the tier to the stakes.

### Infrastructure-Level Tier Enforcement in Practice

Enterprise agent runtimes are demonstrating what infrastructure-level tier
enforcement looks like at scale: declarative permission policies (typically
YAML or equivalent), audit logs for every agent action, and guardrail
constraints that the agent cannot override regardless of prompt instructions.
This is the pattern the manifesto requires — enforcement at the infrastructure
layer, not the prompt layer. Tiered autonomy is only meaningful when the
infrastructure, not the agent, enforces the boundaries.

### Auditing Tier Compliance

Tier boundaries are only meaningful if compliance is verified. Implement:

- **Runtime enforcement**: The infrastructure (not the agent) blocks actions
  outside the agent's tier. An agent at Tier 1 physically cannot write to a
  production database, regardless of what its prompt says.
- **Compliance dashboards**: Track tier violations, escalation frequency,
  and approval latency per domain. Rising violation rates signal either
  misconfigured tiers or inadequate specifications.
- **Periodic tier reviews**: Quarterly review of tier assignments against
  incident data. Promote agents with strong track records; demote or
  constrain agents with elevated error rates.

### Tier Assignment Decision Checklist

Before assigning a tier to a new agent capability — or promoting an existing
capability to a higher tier — answer the following questions. Each "yes" to
a risk question is a reason to stay conservative or require additional gates.
This checklist is a decision aid, not a policy replacement; it does not
substitute for domain-specific regulatory requirements.

**Blast radius and reversibility**

1. Could a wrong action affect production data, external parties, or
   safety-critical systems? → Default Tier 1 unless verified rollback exists.
2. Is the action irreversible within a one-hour window (data deletion,
   external API calls, customer-facing communications, financial transactions)?
   → Require Tier 1 or an explicit human approval gate at Tier 2.
3. Does the action cross a domain boundary (e.g., write to a system outside
   the agent's primary scope)? → Require explicit authorization, regardless
   of tier.

**Confidence maturity**

4. Has this agent operated on this exact task class for fewer than a
   calibration-minimum number of cycles with tracked outcomes? → Stay at Tier 1
   until evidence accumulates. (Calibrate the minimum to domain: typically
   20–50 cycles for low-blast-radius tasks; 100+ for production-impacting tasks.)
5. Has the agent's error rate on this task class been measured and is it
   within the threshold for the target tier? → If not measured, start at Tier 1.

**Specification and governance readiness**

6. Is the specification for this task class machine-readable with observable
   success criteria? → If no, Tier 1 regardless of blast radius. Tier escalation
   without a complete specification is not a risk decision — it is an unmanaged
   risk.
7. Is there an evaluation portfolio covering adversarial cases, not just
   happy-path behavior? → If no, do not promote beyond Tier 1.
8. Does the applicable domain set a regulatory floor (e.g., aviation DAL A/B,
   automotive ASIL C/D, medical device Class C, financial services SR 11-7
   high-risk model)? → The regulatory floor overrides the blast-radius
   assessment; it cannot be overridden by team judgment.

**Promotion and demotion rules**

- **Promote** one tier at a time, only after a consecutive-cycle window with
  zero incidents where the agent exceeded its authorized scope or caused
  undetected harm downstream (calibrate cycle count to domain; a reasonable
  starting default is 30 cycles for Tier 1→2, 60 cycles for Tier 2→3, and 90
  cycles with validated governance infrastructure for Tier 3→4).
- **Demote immediately** on any of: agent exceeded authorized scope; incident
  where blast radius exceeded predicted level; regulatory audit finding;
  specification drift detected; new task class introduced without fresh
  assessment.
- Demotion is immediate; re-promotion requires a fresh checklist pass and
  a complete incident review.

---

## Decision Rights, Escalation and Human Attention: Extended Guidance

*See [Decision rights and the escalation path](../manifesto/manifesto-principles-05.md#decision-rights-and-the-escalation-path)
for the normative text. Worked example:
[Pattern I](patterns.md#pattern-i-decision-brief-and-escalation-path).
Templates: [decision-rights register](../operational-templates/decision-rights-register.md),
[decision brief](../operational-templates/decision-brief.md),
[decision record](../operational-templates/decision-record.md).*

### Finding Decision Points

Start from the forks that already reach humans: merge approvals, escalation
requests, exception queues. Group them into recurring kinds ("dependency choice",
"retry versus abort", "schema change") and register each as a decision point.
Do not try to list every possible fork in advance. Register the high-volume and
high-consequence ones first, then grow the register from what the traces show.

Where traces can recognize a fork (a tool call or state change that matches a
decision point's trigger), classification coverage is the share of observed
forks that matched a registered decision point. Unmatched forks are handled under
the most restrictive permitted pattern and reviewed as candidates for
registration. Where trace standards do not yet exist, register decision points by
hand from incident and review records; coverage then cannot be measured, and the
register should say so.

### Choosing Who Decides

For each decision point, work through the assignment criteria in the principle,
in this order:

1. **Is it reserved to a human by Principle 12?** If yes, it is non-delegable
   (HITL or EDL) and the rest of the analysis only chooses the brief form.
2. **Can the outcome be verified, and how fast does feedback arrive?** Decisions
   whose outcomes an evaluation suite or a production check confirms quickly
   are candidates for delegation. Kahneman and Klein's analysis of when
   intuitive judgment can be trusted turns on the same two conditions: an
   environment regular enough to learn, and feedback from practice
   ([Kahneman & Klein, 2009](https://pubmed.ncbi.nlm.nih.gov/19739881/)). The
   point applies equally to agents and to humans: where feedback is slow or
   absent, neither an agent's fluency nor a person's gut feeling is evidence of
   quality.
3. **How reversible is it, and how large is the blast radius?** Reversible,
   low-blast-radius decisions with verifiable outcomes can run at HOTL or HOLL;
   the irreversibility-window arithmetic in the principle still applies.
4. **How novel is it?** Forks outside the specified distribution stay with a
   human regardless of how the earlier criteria came out.
5. **How time-critical is it?** Time-critical decisions use the compact brief,
   or are delegated with a pre-defined reversion path; they are not made by
   skipping the brief.

An agent's statement of its own confidence is deliberately absent from this list.
Confidence in an AI system has been associated with less critical effort from the
people reviewing it ([Lee et al., 2025](https://doi.org/10.1145/3706598.3713778),
a self-report survey, so an association and not a measured effect), and the
principle already treats model-authored rationale as untrusted.

### Escalation Rationing

Treat each human gate as spending review capacity.

- **Batch** non-urgent decisions into a digest delivered at a set cadence.
- **Default on timeout** only where the decision is reversible; for irreversible
  decisions the default is to defer.
- **Measure interruption rate** per human and per decision point, and set a
  target the register records.
- **Track escalation precision**: the share of escalations that changed or
  informed the decision. Low precision means humans are being asked things the
  system could settle, and the likely consequence is that people stop
  reading. Parasuraman and Riley describe the neglect or underuse of
  automation as *disuse*, commonly traced to false alarms
  ([Parasuraman & Riley, 1997](https://journals.sagepub.com/doi/10.1518/001872097778543886)).
  Over-escalation is the same failure applied to humans: a stream of requests
  that are not worth reading.
- **Learn from precedent.** Every human decision is recorded. When the same
  decision recurs with the same outcome, propose codifying it into the
  envelope or the evaluation suite and remove the escalation.

Also see the volume-reduction approach in
[Pattern G](patterns.md#pattern-g-exception-based-governance-at-scale).

### Monitoring by Exception: Seeded-Exception Protocol

Human attention on a source where little happens degrades quickly; Bainbridge,
drawing on vigilance research, concluded that rare abnormalities need automatic
detection and alarms and cannot be left to continuous human watching
([Bainbridge, 1983](https://doi.org/10.1016/0005-1098(83)90046-8)). A theory
paper from process control rather than a measurement study, it is used here as a
design principle. For HOTL decision points, measure rather than assume:

1. **Seed exceptions.** Inject synthetic exceptions that the detection mechanism
   should catch, including ones that arrive outside working hours.
2. **Measure each stage**: detection, notification, acknowledgment by the named
   responder, and intervention. Record each time.
3. **Exercise the intervention.** The responder performs the real intervention or
   reversion step in a safe environment, so that the time includes the actual
   work and not the intention.
4. **Check reachability.** A named responder and a named backup exist, and
   acknowledgment time is measured, not only notification time.
5. **Repeat at a defined cadence** and retain the evidence with the register
   entry. A result that exceeds the irreversibility window means the pattern must
   change (to HITL) or the action must be made more reversible.

A human watching a dashboard does not count as a detection mechanism for this
protocol.

### Decision Point Lifecycle

A decision point's pattern is a claim that can be wrong, and it changes over time.

- **Promotion** (to a less restrictive pattern) needs evidence from the
  register entry: escalation precision, override correctness (were the human's
  overrides later confirmed right?), after-action results, and the absence of
  unexplained reversals. Pre-define the triggers that would reverse the change
  before promoting.
- **Demotion** is immediate on a failure that the current pattern should have
  caught, and is recorded with the reason.
- **Review cadence** is stated in the entry. An entry with no recent evidence is
  treated as stale and handled under the most restrictive pattern until
  reviewed.

### Decision Brief Adequacy Audit

The agent writes the brief, so the brief is an untrusted assertion
([Principle 9](../manifesto/manifesto-principles-09.md)). Check it independently:

- **Automated completeness validation** against the template (the schema
  if one is adopted): required properties present, verification path stated,
  deadline and default present.
- **Sampled audit** by someone other than the brief's author, at a defined
  sampling rate set in the register. Auditors look for strawman alternatives,
  boilerplate failure modes, evidence and synthesis blended together, and claims
  that cannot be checked against the trace in the stated time.
- **Outcome signals**: the reframe rate (how often the human changed the
  problem statement or the alternatives) and override correctness. A reframe
  rate near zero on a decision point that is nominally HITL can mean the human
  is not deciding; a very high rate means the agent is framing poorly.
- **Feedback**: audit findings update the template and the agent's briefing
  instructions.

### Why the Full Brief Shows Alternatives First

Studies of people deciding with AI help find that designs that make the person
think before accepting the AI's answer reduced over-reliance, while people
liked those designs least
([Buçinca, Malaya & Gajos, 2021](https://arxiv.org/abs/2102.09692)). These
"cognitive forcing" designs cost time and goodwill, which is why the principle
requires them only for the full brief, the highest-stakes cases. A further
practice, recommended and not required: have the human record a preliminary
leaning before seeing the recommendation, and compare it with the decision in the
record. Test it in a pilot before requiring it. The evidence is from laboratory
tasks and is not specific to agent oversight.

### Keeping Humans Able to Act

Automation that takes over the routine work leaves humans the exceptions, which
are harder, with less practice. Bainbridge observed that a formerly experienced
operator who monitors an automated process may now be inexperienced
([Bainbridge, 1983](https://doi.org/10.1016/0005-1098(83)90046-8)). The
principle requires that the named humans' ability to intervene is exercised and
evidenced at a defined cadence. Practical means:

- **Situation digests.** A periodic summary for HOTL and Tier 4 owners of what
  the agent has been doing, what it escalated, what it decided alone, and what
  changed. The aim is to keep the human's picture of the system current: what
  is happening, what it means, and what is likely next. That is the subject of
  research on *situation awareness*
  ([Endsley, 1995](https://doi.org/10.1518/001872095779049543)).
- **Intervention exercises.** Folded into the seeded-exception protocol above.
- **Qualification.** Expert and non-delegable decisions need reviewers who can
  evaluate the question, with their qualifications documented (the EDL bar).
  People tend to skip checks they cannot perform; qualification is the remedy.
- **After-action review.** Compare what the brief predicted with what happened.
  The comparison keeps the human's expectations and the agent's behavior aligned
  and feeds the lifecycle evidence.

### Evidence and Its Limits

The design above draws on human-factors research, much of it older and from
other domains, and on recent studies that are small, self-reported, or
simulated. No controlled study of approval fatigue in agent oversight is known
to the authors. One recent preprint models oversight as a finite resource and
argues that more escalation can lower safety, but the result comes from a model
with an assumed fatigue curve and simulated reviewers on a small curated set,
with no human participants
([Turan, 2026](https://arxiv.org/abs/2606.08919)); treat it as a hypothesis.
Treat every number you adopt from this guidance as a starting point to calibrate
against your own review data, and treat the first pilot as evidence-gathering
before any of the optional practices becomes mandatory.

---
