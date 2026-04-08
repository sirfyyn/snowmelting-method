# Methodology

## How to actually run a Snowmelting cycle

This document is operational. If you want the philosophy, read CONCEPT.md first.

---

## Phase 0 — Load

Before anything else, the coordinator loads the current state:

- Last session's status (what was open)
- Recent commits
- Live system state (if applicable)
- Known blockers

This is not optional. Skipping load means the coordinator delegates from a stale model of reality, and the snowball rolls in the wrong direction.

---

## Phase 0a — Build Window Plan

If your system has long-running build steps (image rebuilds, deployments, anything > 2 minutes), classify the work first:

- **Build-free work**: docs, configuration, manifest changes that apply instantly
- **Build-window work**: anything that triggers a long pipeline

Never mix the two in the same cycle. A cycle that contains both will have the second item waiting on the first, defeating parallelism. Run them sequentially in two cycles.

---

## Phase 1 — Snowball

The human gives input. Forms it can take:

- Direct answers to open questions
- Corrections of a previous direction
- New priorities
- Results of the previous cycle

The human does not need to break this into tasks. The coordinator does that.

---

## Phase 2 — Delegation

The lead agent (CTO) constructs a delegation package and hands it to a coordinator agent. The package contains:

- The goal
- The teams that should be involved
- Constraints (what not to do, what not to touch)
- A checkpoint definition (what "done" looks like)

The coordinator dispatches to specialists in parallel. The coordinator does not execute. If you find yourself making the coordinator do work, split it into two agents.

---

## Phase 3 — Melting

Specialists execute in parallel. Each specialist:

- Has a narrow tool profile (enforced by the harness, not by prompt)
- Has a single scope (one file area, one concern)
- Returns a structured result (not a chat-style response)

Common specialist roles:

- **Knowledge**: read-only research, returns a "current state summary"
- **Security**: read-only audit, returns clearance or block
- **Dev**: the only role allowed to write code
- **Quality**: runs verification (lint, compile, tests), returns pass/fail

Note: Knowledge and Security run **before** Dev, not after. They produce the briefing that Dev acts on. This is the opposite of how most pipelines work, and it is the point.

---

## Phase 4 — STOP

Before code is written, the human reviews:

- What Knowledge found
- What Security flagged
- The proposed changes

The human approves or redirects. This is a **hard stop**. Skipping it means specialists make value judgments they should not make.

---

## Phase 5 — Execution

Dev specialists write code in parallel, each in their own scope. No agent edits a file another agent is editing. If two agents need the same file, they run sequentially.

---

## Phase 6 — Quality Gate

Quality specialists verify:

- Lint and compile pass
- Tests pass
- No secrets in the diff
- No overreach beyond the declared scope

A failed gate sends the work back to Dev with the failure reason. Not to the human.

---

## Phase 7 — STOP

The human reviews the verified work. Approves or rejects. Hard stop.

---

## Phase 8 — Distillation

A distillation agent reads:

- All specialist outputs
- The cycle log
- The git diff

It produces one document, no longer than one screen, that contains:

- What was decided
- What changed
- What surprised the team
- What is open for the next cycle

This document is the "glacier water". It is what the human reads at the start of the next cycle. Everything else can be discarded — the agent outputs, the chat logs, the intermediate state.

---

## Phase 9 — Persist

The decisions and surprises are written to:

- The next cycle's input file
- A long-term knowledge store (vector DB, notes, whatever you use)

This is what makes the system **learn across cycles** instead of being amnesiac.

---

## The non-negotiables

1. **Tool profiles are enforced, not requested.** A specialist that should not write code must not have write tools available. Prompt-only restrictions fail.

2. **The coordinator never executes.** If your coordinator writes a single line of code, it is no longer a coordinator. Split it.

3. **Distillation is mandatory.** If you skip Phase 8, you will be unable to start Phase 1 next time, because you will not remember what state you are in.

4. **Hard stops are hard stops.** Phases 4 and 7 require human approval. Even if the human said "go ahead with anything" yesterday. The stops protect the human from drift.

5. **Knowledge before Dev, not after.** Research is not a phase you skip when you "already know". You always know less than you think.
