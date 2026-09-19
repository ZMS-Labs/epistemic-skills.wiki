> **Applies to:** epistemic-skills v7.0.0.
> **Editorial source:** [documentation commit b2c7270ee531](https://github.com/ZMS-Labs/epistemic-skills/tree/b2c7270ee53142046e1fda38980053d2dd7906fb/docs/handbook/pages). Documentation improvements do not change the released skill contracts.

# Better reasoning. Observable results.

![Epistemic Skills: a visual introduction to evidence, judgment, and continuity](https://raw.githubusercontent.com/ZMS-Labs/epistemic-skills/b2c7270ee53142046e1fda38980053d2dd7906fb/docs/assets/epistemic-cover.svg)

Epistemic Skills gives AI agents practical methods for knowing what they know, checking what they claim, and preserving the reasoning another session will need. “Epistemic” means concerned with knowledge: what supports a conclusion, where uncertainty remains, and what would change our mind.

The suite has **seventeen skills: one usage entry and sixteen substantive disciplines**. Use the method that answers the live question, at a depth the task warrants. Routine work still gets to be routine.

| If you want to… | Start here |
|---|---|
| Try the suite on a real task | [Start here](Start-Here) |
| Find the right method quickly | [Skill catalog](Skill-Catalog) |
| Understand why similar methods stay separate | [How the pieces fit](How-the-Pieces-Fit) |
| See complete examples with stopping points | [Worked examples](Workflow-Recipes) |
| Understand the engineering choices | [Design rationale](Design-Rationale) |
| Inspect what has actually been verified | [Testing and evidence](Testing-and-Evaluations) |
| Install or resolve a host issue | [Installation](Installation-and-Harness-Compatibility) · [Troubleshooting](FAQ-and-Troubleshooting) |
| Change the project responsibly | [Maintainer guide — current development](https://github.com/ZMS-Labs/epistemic-skills/blob/b2c7270ee53142046e1fda38980053d2dd7906fb/docs/MAINTAINING.md) |

### One small example

> **Request:** “The setting is saved, but it resets after reload. Fix it.”
>
> **Useful contribution:** Triage distinguishes a failed write from a stale read. The authorized repair follows, and a reload observes the persisted value. The final answer says what was fixed and what was checked.

That is the intended shape: a method contributes to the user's outcome, its use is briefly visible, and the task continues. A diagnostic report alone would not finish this repair request.

[v7.0.0 release](https://github.com/ZMS-Labs/epistemic-skills/releases/tag/v7.0.0) · [Final publication receipt](https://github.com/ZMS-Labs/epistemic-skills/releases/download/v7.0.0/publication-receipt.json) · [Core concepts](Core-Concepts)

*This handbook can improve after release. Method links are pinned to v7.0.0; the cover is a current editorial documentation asset. Historical release snapshots remain unchanged.*
