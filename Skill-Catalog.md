> **Applies to:** epistemic-skills v3.0.0
>
> **Canonical source:** [released skill tree](https://github.com/ZMS-Labs/epistemic-skills/tree/v3.0.0/plugins/epistemic-skills/skills)

# Skill Catalog

The released package has exactly seventeen skills: the epistemic router, fifteen disciplines, and Helix. Descriptions below summarize released triggers; the linked guide and tagged `SKILL.md` control.

| Skill | Entry trigger | Purpose | Output | Guide |
|---|---|---|---|---|
| `using-epistemic-skills` | Non-routine work that may need more than one discipline, ordering, external crossing, or resumption | Applies the routine gate and routes positive epistemic triggers | Routing/handoff path; routine exit is record-free | [Guide](Skill-Using-Epistemic-Skills) |
| `helix` | Workflow layer plus epistemic collection, non-routine task, and a positive pairing trigger; external crossing; ambiguous sequencing | Central passage pairing workflow stages to epistemic members | Member artifact plus fired/overridden `helix-check` where applicable | [Guide](Helix-Central-Passage) |
| `blindspot-pass` | Micro-recon exposes material mismatch, hidden coupling, fuzzy scope, or fan-out risk | Read-only territory recon and request rewrite | Rewritten request, map, landmines, questions | [Guide](Skill-Blindspot-Pass) |
| `applying-formal-rigor` | Explicit formal request or material multi-option system/design claim | Derive properties and synthesize the decision | Inline focused answer or `formal-rigor-record@2` | [Guide](Skill-Applying-Formal-Rigor) |
| `evidence-research` | Scholarly evidence claim or before Consensus/Scite/Zotero calls | Build and qualify literature evidence | Evidence with reception/holdings provenance and stated limits | [Guide](Skill-Evidence-Research) |
| `write-goal` | Explicit request to author/start/refine a durable goal or completion contract | Bind intent to proof, scope, blockers, and stop rule | Approved goal contract | [Guide](Skill-Write-Goal) |
| `continuity-verify` | Resume from a summary/handoff/prior-state claim that the next action needs | Re-anchor remembered state | Verified state digest or explicit uncertainty | [Guide](Skill-Continuity-Verify) |
| `decision-ledger` | Uncovered consequential decision, assumption, or recurrent correction needs durable reuse | Persist only what an adequate durable artifact does not already carry | Reused durable artifact or `ledger-entry@1` | [Guide](Skill-Decision-Ledger) |
| `outsource` | Durable handoff to external model, agent, or process | Create and publish a complete repo-backed handoff | Exact-ref packet/pointer, or `BLOCKED` | [Guide](Skill-Outsource) |
| `gauntlet` | High-stakes/irreversible decision, risky pre-merge, or high-stakes hard-to-verify claim | Multi-lens adversarial gate on a frozen subject | Conflict Ledger and computed GO/CONDITIONAL/NO-GO | [Guide](Skill-Gauntlet) |
| `evidence-locked-uat` | Material UI acceptance claim or explicit UAT request | Blinded acceptance from evidence | Deterministic verdict and packet; `INCONCLUSIVE` stays inconclusive | [Guide](Skill-Evidence-Locked-UAT) |
| `open-questions` | Operator asks an exhaustive one-by-one interview; un-best-guessable irreversible fork with operator present | Walk an append-allowed question ledger to empty | Emptied-or-parked ledger + 4-field stamp | [Guide](Skill-Open-Questions) |
| `context-audit` | Explicit audit request; detected cross-layer instruction conflict; model-generation upgrade | Audit the assembled instruction context for conflicts, duplicates, and dead weight | Cut list as diff, conflict ledger, re-baseline watch; operator-gated apply | [Guide](Skill-Context-Audit) |
| `agent-interface-design` | Authoring or modifying a tool schema, MCP surface, structured-output or dispatch contract another agent consumes | Encode constraints in interface structure, not prose or examples | Shipped interface + cold-consumer test evidence | [Guide](Skill-Agent-Interface-Design) |
| `wayfinding` | Large foggy effort with unresolved decisions; tickets encoding unmade decisions | Decompose by decisions, work the frontier, mint tickets only from fog-free regions | Decision map + tickets with the three-fact handoff | [Guide](Skill-Wayfinding) |
| `throwaway-prototyping` | A live decision cheaper to resolve by a disposable build than by more argument | Build to answer one pre-registered question; capture the answer; dispose; never promote | Recorded answer; disposed prototype | [Guide](Skill-Throwaway-Prototyping) |
| `intent-traced-merge` | Merge/rebase conflicts with non-trivial hunks; undocumented merge resolutions | Trace both sides to origins; preserve both intents or record the drop; verify against both | Merged result with per-hunk rulings, both-origin checks green | [Guide](Skill-Intent-Traced-Merge) |

Routine work is not an eighteenth skill. It exits after a bounded check when it is reversible, local, directly checkable, and non-precedential. [Choosing a Skill](Choosing-a-Skill) and [Workflow Recipes](Workflow-Recipes) provide task-first routes.
