# Patterns and Anti-Patterns

Observations from running this methodology in private use across many cycles. Some hold up. Some are still being tested.

---

## Patterns that work

### Coordinator-as-firewall

Putting a non-executing coordinator agent between the human and the workers has more value than expected. Not because the coordinator is smarter than the human at routing — but because **it absorbs the chaos** of "what should we even do next" and presents the human with a clean choice.

### Knowledge-first, not last

Most pipelines do research after a failure ("why did this break?"). Snowmelting does research before any write ("what is the current state?"). This sounds obviously correct and is almost never done. The reason it gets skipped is the agent feels confident. The reason it should not be skipped is the agent is often confidently wrong.

### Single-purpose tool profiles

A specialist with one job and one set of tools is dramatically more effective than a general-purpose agent with many tools. Not because it is smarter — but because it cannot wander. The narrowness is a feature.

### Distillation by a different agent

If the agent that did the work also writes the summary, the summary is biased toward what the agent wants to remember. A separate distillation agent, given only the artifacts, produces something a human can actually use to make a decision.

### Hard stops at decision points

Even when the human said "you have full authorization", introducing mandatory pauses at value-judgment points prevents drift. The human may wave them through 90% of the time. The 10% they intervene is what saves the project from going sideways.

---

## Anti-patterns

### Relay-solo

Spawning multiple agents but bottlenecking them through a single sequential dispatcher. Symptoms: agents have identical timestamps in the log, the "parallel" run takes the same time as a sequential one, the cost is N times higher with no speedup. Detection: check the spawn log timestamps. If they are spaced more than a few seconds apart, you are in relay-solo.

### Coordinator drift

The coordinator starts writing code "just this once" because it would be faster than spawning a specialist. Within three cycles, the coordinator does most of the work and the specialists are vestigial. Fix: take write tools away from the coordinator at the harness level.

### Distillation as summary

A distillation that is just "agent A said X, agent B said Y, agent C said Z" is not distillation. It is concatenation. Real distillation answers: what is the load-bearing decision the human needs to make next? Everything else is noise.

### Skipping load

Starting a cycle without reading the previous cycle's glacier water output. Result: the human and the coordinator have different models of where the system is, and the snowball rolls in a direction nobody wanted.

### Premature broadening

Adding more specialists, more roles, more phases because the existing setup feels limited. Almost always wrong. The right fix is usually to make the existing roles narrower, not to add new ones.

### Trusting prompt-only restrictions

Telling an agent "do not edit files" in its prompt is not enforcement. It is a suggestion. The agent will follow it most of the time and break it at the worst moment. Enforce restrictions at the harness level (tool availability), not at the prompt level.

---

## Open questions

These are things the methodology has no good answer for yet:

- How to handle a specialist that needs to call another specialist mid-task without re-entering the coordinator
- How to bound the cost of distillation (the distillation agent is reading the entire cycle, which is expensive)
- How to handle a multi-day cycle where the human is unavailable for several hard stops
- Whether the role split survives at very small scale (2 agents) or only at medium scale (5+ agents)

If you have thoughts on these, open an issue.
