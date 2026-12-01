# Adoption Playbook — Roles and the Human Side

*How roles evolve and how to manage the human dimension of the transition.*

Read the [Manifesto](../manifesto/manifesto.md) for the core principles.  See the [Adoption
Playbook](playbook.md) for the full table of contents.  See the
[Adoption Path](path.md) for incremental steps and phase transitions.

---

## How Roles Evolve

The transition from writing code to steering agents changes what each role owns
day-to-day. This is not a minor adjustment. It is a fundamental shift in
professional identity that must be named, supported, and managed — not imposed
silently.

These role descriptions show one likely trajectory from current state toward
Phase 5 (Agentic Engineering). The shift is progressive — no one wakes up in
the end state. At Phase 2, developers still write most code; at Phase 3, they
begin delegating and reviewing; at Phase 4, specifications and evidence become
the primary work product. Read these as a direction of travel, not a
before/after switch.

### Developers

**Before (Phase 1-2):** Own code quality through implementation. Write
features, fix bugs, review peers' code. At Phase 2, AI assists with suggestions
and completions, but the developer remains the author.  Professional identity
is rooted in craftsmanship — the ability to think through a problem and express
a solution precisely in code.

**Transition (Phase 3-4):** Begin delegating bounded tasks to agents. Write
informal specifications with acceptance criteria. Review agent-generated output
— initially every line, increasingly by evaluating evidence bundles as
evaluation suites mature. Still write code directly for complex or ambiguous
work where specification would cost more than implementation.

**After (Phase 5):** Own specification quality, constraint encoding, and
outcome acceptance. Write machine-readable acceptance criteria and constraints.
Review agent-generated diffs against specifications. Accept or reject outcomes
based on evidence bundles. The core skill shifts from writing code to
expressing intent precisely enough that agents can execute it, then refining
intent based on evidence.

**What this means in practice:** The shift is gradual. At Phase 3, a developer
might spend 70% of their time writing code and 30% reviewing agent output. By
Phase 4, that ratio inverts for routine work. By Phase 5, the primary work
product is the specification and the evaluation — implementation is delegated.
But even at Phase 5, developers still read, understand, and occasionally write
code. The skill doesn't disappear; it becomes the foundation for a harder
skill.

**The identity challenge:** Many engineers became engineers because they love
writing code. The shift to steering agents can feel like being told the skill
they spent years mastering is suddenly less important. This is not imaginary —
it is a real loss of craftsmanship that leaders must acknowledge. The new role
is not lesser; it requires different and often harder skills (system-level
reasoning, precise specification, critical evaluation of code you didn't
write). But the transition needs support, not just announcement.

### Tech Leads

**Before:** Own architectural decisions, code review standards, and technical
direction. Mentor junior engineers through code review and design discussions.

**After:** Own domain boundaries, decision records, topology choices, and
conflict-resolution rules. Design constraints that keep multi-agent
collaboration reliable under load. The core skill shifts from reviewing
individual code quality to designing system-level governance.

**What this means in practice:** Tech leads spend less time in code review and
more time in constraint engineering: defining what agents may and must not do,
choosing swarm topologies, and designing the evaluation portfolios that verify
agent output at scale.

**Accountable owner of the harness identity.** The tech lead is the named
accountable owner of the harness identity: the single versioned
configuration that binds the execution loop, hooks/skills/instruction
files, tool registry, permission set, runtime image, routing policy,
compaction policy, evaluator versions, and orchestration topology
(Principle 3, Principle 7). When any one of those components changes
materially, the tech lead is accountable for ensuring the identity value
changes accordingly, that the change is recorded in the evidence bundle,
and that evaluations run under the superseded identity are treated as
invalidated rather than silently carried forward.

**Accountable owner of the agent identity and delegation record.** The tech
lead is also accountable for ensuring the accountability chain required by
Principle 12 is answerable from recorded state for every Tier 2–4 action:
which agent instance acted, under which principal, with what delegated
authority, issued by whom, valid until when, and whether that authority has
since been revoked. This is a set of properties the harness must expose, not
a specific identity protocol — the tech lead selects and operates whatever
stack (OAuth/OIDC, SPIFFE, SCIM, NGAC, or another) fits the organization's
existing identity infrastructure, and is accountable for the record being
queryable, not for the choice of standard.

### QA Engineers

**Before:** Own test plans, manual testing, and test automation. Verify that
code behaves as specified through structured test execution.

**After:** Own evaluation portfolios, adversarial coverage, formal-invariant
checks where needed, and evidence gates. The core skill shifts from executing
tests to defining the contract between intent and behavior in
machine-verifiable terms.

**What this means in practice:** QA engineers become the architects of the
verification pyramid. They design evaluation suites that agents run
autonomously, define adversarial test cases that probe agent behavior under
stress, and set the evidence thresholds that gate promotion of changes from
branch to production.

### Operations Engineers

**Before:** Own deployment pipelines, monitoring, incident response, and
infrastructure reliability.

**After:** Own behavioral observability, cost routing, memory governance,
runtime safety, and chaos drills. The core skill shifts from keeping
infrastructure running to keeping the feedback loop honest under real-world
conditions.

**What this means in practice:** Operations engineers own a new category of
infrastructure: agent runtime, memory stores, retrieval systems, and routing
layers. They monitor not just uptime but behavioral drift, cost anomalies, and
evaluation regression. Incident response expands to include agent-specific
failure patterns (hallucination loops, memory poisoning, tier violations).

### Demand-Layer Roles

The process-level definition of these roles — what each role does in the
demand-to-specification workflow — is in [Demand &
Value](https://github.com/arnaudgelas/asdlc/blob/main/demand/value.md).  This section covers the organizational and
team-evolution perspective: how these roles emerge, what skills they require,
and how they develop through the ASDLC maturity phases.

The roles above operate within the engineering execution loop (Layer 2 of the
ASDLC). The ASDLC's demand layer (Layer 1) introduces roles that do not have a
natural home in the current engineering role taxonomy:

**Product Owner (agentic context).** Accountable for specification readiness
and business value definition at the Layer 1→2 boundary. This role differs from
the traditional product owner role in one critical respect: in an agentic
context, the product owner's primary output is a loop-ready specification — not
a backlog of user stories for human engineers. The specification must be
machine-readable, have verifiable acceptance criteria, and pass the
specification readiness gate before entering the loop. The product owner owns
the success criterion and the business-level Definition of Done, distinct from
the engineering DoD.

**Business Demand Sponsor.** Accountable for the business need validation that
precedes specification. This role may be a business analyst, a domain expert,
or a senior business stakeholder. Their function is to ensure the need is real
(evidence-backed, not assumed), the value is quantifiable, and the out-of-scope
is explicitly stated before the product owner begins translating the need into
a specification.

**Specification Analyst.** Responsible for the translation from validated
business need to loop-ready specification. In smaller organisations this is
often the product owner; in larger organisations it is a distinct role that
understands both the domain and the manifesto's specification requirements
(machine-readable acceptance criteria, versioned constraints, blast-radius
framing).

For the authoritative process-level definition of these roles and their
responsibilities in the demand layer workflow, see [Demand &
Value](https://github.com/arnaudgelas/asdlc/blob/main/demand/value.md).

---

## Talent Density and Organizational Design

Role evolution tells you *what* people do differently. Talent density tells you
*how many* people of *what kind* you need to build an organization that can
actually deliver this. These are separate questions, and confusing them is how
organizations end up with the right job descriptions but the wrong structure.

### The Build-vs-Buy Decision by Phase

The default assumption — outsource early, build in-house later — is correct in
principle but often applied too late. The governance capabilities at the core
of agentic engineering (evaluation design, memory governance, autonomy tier
management, observability of reasoning) are not purchasable as a service. They
must be built as organizational muscle, and that requires in-house
practitioners who own the outcomes.

A practical guide by phase:

| Phase | In-house minimum | Where external help makes sense | What must not be outsourced |
| --- | --- | --- | --- |
| **Phase 1–2** | Core engineering team using AI tools; no specialist role needed | AI tool vendor support; training | Judgment on which AI outputs are acceptable |
| **Phase 3** | At least one engineer who owns specification quality | Tool configuration, infrastructure setup | Specification writing; failure pattern documentation |
| **Phase 4** | Domain owners; QA lead owning evaluation suite; one ops engineer owning observability | Platform infrastructure, CI/CD pipeline build | Evidence gate design; autonomy tier policy; incident response |
| **Phase 5** | Platform team (3–5 engineers): agent runtime, memory governance, routing; evaluation guild; security lead for agent threat model | Specialized formal methods expertise (targeted, time-bounded) | All governance roles; evaluation ownership; incident accountability |

The practical target by Phase 4: the majority of people doing agentic delivery
work are in-house, the majority of those are practitioners who build and own
outcomes (not coordinators or oversight layers), and the majority of those are
operating at a competent-or-above level in their role. Organizations that
invert this — heavy external dependency, high coordinator-to-practitioner
ratio, or large numbers of engineers operating below the competency threshold
for agentic work — will not reach Phase 5. The governance infrastructure
requires practitioners who understand what they are governing.

### Team Size and Composition by Phase

Agentic engineering does not scale the way traditional software teams scale.
Adding headcount at Phase 3 before governance infrastructure exists creates
coordination problems that compound with agent output volume. The right
trajectory is:

- **Phase 1–3:** Small, high-trust teams (3–8 people). The primary bottleneck
  is governance design, not delivery throughput. Adding people before
governance patterns are established creates more output to govern, not more
governance capacity.

- **Phase 4:** Governance roles become explicit. Minimum viable structure: a
  domain owner per active agent domain, a QA lead owning the evaluation
portfolio, and one platform/operations owner. Total team size for a single
pilot domain: 5–10 people including these roles.

- **Phase 5+:** Platform team separates from delivery teams. Shared
  infrastructure (evaluation registry, trace standards, routing layer, memory
governance) is owned by a dedicated platform function, not embedded in each
delivery team. Delivery teams remain small (5–8 people each) and multiply
across domains, sharing platform infrastructure. Scale comes from replicating
the governed delivery model across domains, not from growing individual teams.

### The Skill Density Requirement

The transition to agentic engineering concentrates the value of high-skill
practitioners. A senior engineer who can write precise machine-readable
specifications, design adversarial evaluation cases, and reason about blast
radius is more valuable in a Phase 4 team than in a traditional team — because
their work governs an agent that produces the output of several engineers. A
junior engineer who cannot yet write reviewable specifications creates
bottlenecks, not throughput.

This creates a real organizational challenge: the skills most needed
(evaluation design, specification engineering, memory governance, observability
of reasoning) are not standard hiring criteria and are not covered by most
engineering bootcamps or degree programs. Build an explicit skills development
path covering specification engineering, memory governance, and observability
of reasoning — from prompt engineering fundamentals through agentic system
design. Do not assume the market supplies practitioners ready-made — it does
not, at scale, yet.

---

## The Human Side of the Transition

Adopting agentic engineering is not purely a technical change. It is an
organizational transformation that directly affects people's professional
identity, daily work, and career trajectory. Ignoring the human dimension is
how organizations lose their best engineers during the transition.

### Naming the Loss

The shift from writing code to steering agents involves a genuine loss of
craftsmanship for many engineers. AI made producing code easier and made being
an engineer harder — and both things are true simultaneously. Engineers who
raised concerns about this shift have too often been told, explicitly or
implicitly, to "just adapt faster."

That is not how you build a sustainable engineering culture. Leaders must
acknowledge that the transition asks people to redefine what they do and who
they are professionally. This acknowledgment is not a sign of weakness — it is
a prerequisite for maintaining a team that trusts you enough to follow you
through the change.

### The Supervision Paradox

Reviewing AI-generated code is often harder than writing code yourself. When
you write code, you carry the context of every decision. When AI writes code,
you inherit output without reasoning. You see the code but not the decisions
behind it. This is why the manifesto insists on traces that capture reasoning,
not just events (Principle 9). But leaders must also recognize that the
cognitive load of reviewing agent output at volume is a new kind of burden that
doesn't appear in productivity metrics.

If your engineers spend their days as judges on an assembly line, stamping pull
requests that never stop coming, production volume went up but the sense of
craftsmanship went down. That is not a morale problem to be managed. It is a
workflow design problem to be solved — through better specifications (reducing
the need for review), better evaluations (automating the reviewable parts), and
better traces (making the non-automatable review faster).

### Owning Decision Rights and Staying Able to Act

As agents take on more, the decisions left to people are fewer and harder, and
the people making them get less practice on the easy cases. Two roles follow.

**Decision-point owners** (usually the domain owner) keep the
[decision-rights register](../operational-templates/decision-rights-register.md)
entries for their domain: who frames, who decides, who is accountable, when it
escalates, which brief form applies. They also own the review cadence for the
evidence behind each entry, and they decide when a decision point is promoted to
a less restrictive pattern or pulled back.

**Qualified reviewers** are the people allowed to decide expert and
non-delegable decision points. Document their qualifications, and keep their
number matched to the decisions routed to them: a qualified reviewer who is
asked too often scrutinizes less, and the response is to reduce what is
escalated, not to add reviewers to the same queue.

Keeping people able to act is part of the job design, not a training extra:

- Give HOTL and Tier 4 owners a regular situation digest so their picture of the
  system stays current.
- Run the intervention and reversion exercises from the seeded-exception
  protocol ([Extended guidance](../companion/principles-05.md#decision-rights-escalation-and-human-attention-extended-guidance)),
  at a defined cadence, with the people who would actually act.
- Hold after-action reviews comparing what a brief predicted with what happened.
- Protect time for the people on this rota; a job that is all responsibility
  and no practice is the one Bainbridge warned about in *Ironies of Automation*
  (1983).

### The Acceleration Trap

AI makes certain tasks faster. Faster tasks create the perception of more
available capacity. More perceived capacity leads to more work being assigned.
More work leads to more AI reliance. More AI reliance leads to more code that
needs review, more context to maintain, more systems to understand, and more
cognitive load on engineers already stretched thin.

This cycle — what researchers have called "workload creep" — is self-
reinforcing. It looks like productivity from the outside (velocity charts go
up, more PRs merged, more features shipped) while quality quietly erodes,
technical debt accumulates, and the people doing the work run on fumes.

The **perception gap** makes the trap invisible from inside. METR's 2025
randomized controlled trial ("Measuring the Impact of Early-2025 AI on
Experienced Open-Source Developer Productivity") found that experienced
developers using AI tools took 19% longer to complete tasks than developers
working without them — while believing AI made them 24% faster. METR's own
Appendix B cautions against over-generalizing: the study's developers and
repositories are not claimed to represent a majority or plurality of software
development work, and the result should not be read as evidence that AI tools
fail to help most developers. They were wrong not just about the magnitude but
about the direction of the change. This perception gap is where the acceleration trap
becomes self-reinforcing: teams believe they have more capacity, take on more
work, and never measure whether the capacity was real. When the J-curve
adoption dip arrives — productivity declining before improving as new workflows
mature — teams that have already overcommitted have no slack to absorb the dip.

The corrective: set explicit throughput limits per engineer that account for
the full cycle (specification + agent execution + verification + review), not
just the implementation phase. Measure outcomes (defect rate, incident
severity, customer impact) alongside output volume. When output goes up and
outcomes don't improve, the acceleration trap has closed.

### Sustainable Pace

The manifesto optimizes for correctness, governance, and economics. But
governance that burns out the humans governing it is self-defeating.
Sustainable pace is not a nice-to-have — it is a precondition for the human
accountability that the entire manifesto depends on.

Track team health alongside system health. Burnout indicators (review latency
spikes, approval rubber-stamping, rising escaped defect rates) are system
health signals — they indicate that the human layer of governance is degrading.
When these signals appear, the correct response is to reduce autonomy scope or
simplify governance, not to push harder.

### Protecting the Junior Pipeline

If junior engineers traditionally learned by doing routine work — fixing small
bugs, writing straightforward features, implementing well-defined tickets — and
agents now handle that work, the training ground is disappearing.

This is not just a concern for individual careers. It is a systemic risk: if
junior engineers never develop foundational skills through hands-on work, the
industry will face a shortage of senior engineers who truly understand the
systems they oversee. You cannot supervise what you never learned to build.

This is an organizational policy choice, not a universal staffing rule.

Concrete actions:
- Dedicate a portion of agent-suitable work to junior engineers as learning
  tasks, even when an agent could do it faster. The efficiency cost is an
investment in the talent pipeline.
- Use agent output as teaching material: juniors review agent-generated code,
  identify weaknesses, and write the evaluations that catch those weaknesses.
This builds judgment faster than writing boilerplate ever did.
- Pair junior engineers with agents rather than replacing their work with
  agents. The junior specifies, the agent implements, the junior evaluates.
This builds specification and evaluation skills from day one.
- Create structured progression paths that move juniors from "evaluating agent
  output" to "designing specifications" to "architecting constraints" — making
the skill development explicit rather than hoping it happens through osmosis.
