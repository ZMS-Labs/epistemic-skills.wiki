> **Applies to:** epistemic-skills v3.0.0
>
> **Canonical source:** [released source](https://github.com/ZMS-Labs/epistemic-skills/tree/v3.0.0/plugins/epistemic-skills/skills)

# Helix: Central Passage

Helix joins two different layers without collapsing their responsibilities:

```text
workflow skills  <->  Helix central passage  <->  epistemic router and disciplines
```

Workflow skills organize how work proceeds: for example, brainstorming, planning, implementation, debugging, and verification. The epistemic collection governs when uncertainty, evidence, a consequential decision, or difficult-to-observe completion needs a particular discipline. Helix is the pairing passage between those layers.

## The boundary that must stay clear

- **Routine work exits before Helix.** A reversible, local, directly checkable, non-precedential task follows ordinary workflow and its bounded check.
- **Absent pairs are silent.** Do not emit a pairing record, an inventory of skipped disciplines, or another process artifact when no positive pair fires.
- **Helix pairs the layers.** When a workflow stage has a positive pairing trigger, Helix identifies the corresponding epistemic discipline and its position relative to that stage.
- **The router decides within the epistemic layer.** `using-epistemic-skills` applies the routine gate, identifies positive epistemic triggers, sequences disciplines, and defines their handoffs. Helix never replaces that router or routes within either collection.

## When to read Helix

Read Helix when a workflow-skill layer and this collection are both active, the task has not cleared the routine path, and a workflow stage has a positive epistemic pairing trigger. It is also the reference point when sequencing the two layers is unclear or work crosses to an external model, agent, or process.

Do not use Helix for a single collection, for a routine reversible task, or to invent pairings because both collections happen to be installed.

## How a pairing works

1. Apply the routine gate first.
2. Let the router and member disciplines establish whether an epistemic trigger is positive.
3. Use Helix's pairing map to place that discipline before, inside, at the approval boundary of, or across the relevant workflow stage.
4. Read and follow the paired member skill; the map does not substitute for it.
5. Record a `helix-check` only for a fired pair or an authorized override, as the released contract requires.

For example, a material design choice can pair a workflow brainstorming stage with `applying-formal-rigor`; an external handoff can pair with `outsource`. A clean implementation stage has no mandatory epistemic pair unless a member discipline's own positive trigger applies.

## Central, not compulsory

Helix has a first-class place in this handbook because it prevents two useful systems from giving conflicting or duplicated instructions. It is still not a process container, a twelfth discipline, or a requirement to run every skill. See [Routine Work and Proportionality](Routine-Work-and-Proportionality), [Choosing a Skill](Choosing-a-Skill), and [The Epistemic Arc](The-Epistemic-Arc) for the surrounding decisions.

## Canonical references

- [Helix source at v3.0.0](https://github.com/ZMS-Labs/epistemic-skills/blob/v3.0.0/plugins/epistemic-skills/skills/helix/SKILL.md)
- [Router source at v3.0.0](https://github.com/ZMS-Labs/epistemic-skills/blob/v3.0.0/plugins/epistemic-skills/skills/using-epistemic-skills/SKILL.md)
- [Routine fast path at v3.0.0](https://github.com/ZMS-Labs/epistemic-skills/blob/v3.0.0/plugins/epistemic-skills/skills/using-epistemic-skills/reference/routine-fast-path.md)
