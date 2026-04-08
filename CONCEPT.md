# The Concept

## The problem

When you work with a single AI agent on a single task, things go well. When you work with one agent on a complex task, the context fills up, the agent loses the thread, and you spend more time managing context than producing work.

The naive solution is "use more agents". The naive failure mode is **relay-solo**: you spawn ten agents but they end up sequenced through a single bottleneck (you, or one coordinator agent), and you have ten times the cost with no parallelism.

The harder solution is to design a flow where information truly fans out, gets processed in parallel, and condenses back into something a human can act on. That flow needs a name, a shape, and a discipline. This is what Snowmelting describes.

## The metaphor

```
    SNOWBALL          DELEGATION         MELTING            GLACIER WATER

    Human input  →    Coordinator   →    Many agents   →    Distilled output
    rolls down        dispatches         work in            returns clean
    the mountain      to teams           parallel           to the human
```

A snowball gathers mass as it rolls (human intent gathers context). A coordinator routes that mass to specialized teams. The teams melt the snow into water (raw agent output). The water is then **distilled** — not summarized, distilled — into something the human can drink without choking on volume.

The key word is **distillation**, not aggregation. Aggregation gives you ten reports stapled together. Distillation gives you one paragraph that contains the load-bearing decisions and nothing else.

## The four phases

### 1. Snowball — Human Input

The human gives direction. Not a task list — direction. "We need to ship X by Friday and the auth layer is the risk." The coordinator's job is to turn this into work units, not the human's.

### 2. Delegation — Routing

A coordinator agent (not the human) decides which teams get what. The coordinator does not write code. It dispatches, monitors, and prevents collisions. The discipline here: **the coordinator never executes the work it dispatches**. If it does, you are back to relay-solo.

### 3. Melting — Parallel Work

Specialized agents work in parallel on independent slices. Each agent has a **single tool profile** matched to its role (a research agent has read-only tools, a code agent has edit tools, a security agent has audit tools). This is enforced by the harness, not by prompts. If a research agent has write access, it will sometimes write — and the discipline collapses.

### 4. Glacier Water — Distillation

A distillation agent reads all the parallel outputs and produces one document the human can absorb in five minutes. The human reads, decides, and the next snowball starts.

## The role split

There are three distinct roles:

- **CEO** (the human): gives direction, makes value judgments, approves or kills work. Does not execute.
- **CTO** (the lead agent): translates direction into delegation packages. Does not write code.
- **Specialists** (worker agents): each has a narrow tool profile and a narrow scope. They execute.

The hard rule: **roles do not bleed into each other**. The CEO does not write code. The CTO does not write code. The specialists do not make value judgments. When roles bleed, accountability disappears.

## Why this works

It works because it acknowledges three things most agentic workflows ignore:

1. **Context is the bottleneck, not capability.** Modern models are smart enough. What they lack is room to think. Snowmelting protects context by giving each agent a fresh, narrow context.

2. **Parallelism without coordination is chaos.** Just spawning agents in parallel produces conflicting writes, duplicate work, and merge hell. A coordinator prevents this — but only if the coordinator does nothing else.

3. **Humans can drink water, not snow.** A human cannot read ten parallel agent reports. A human can read one distilled paragraph. The distillation step is not optional.

## What it costs

- **Discipline** to never let one role do another role's work
- **Tooling** to enforce tool profiles per agent (most harnesses do not do this out of the box)
- **Patience** at decision points — the human is the bottleneck again, but only at the right moment

## What it gives

- Days of work compressed into hours, without losing the thread
- Decisions that survive the next session because they are documented at the right altitude
- A human who stays in the loop for the parts that need a human, and stays out for the parts that do not
