---
name: catchup
description: Re-orient fast after a context compact or session restart by reading a project's living context documents (status/handoff, plan/todo, decisions, vision) in priority order and producing one concise "where we are / what's next" brief. Use when the user says "catch me up", "where were we", "/catchup", or at the start of a new session on an ongoing project. Chat brief only — no file writes, no commands run.
---

# Catch up on project context

Quickly rebuild a working mental model of an ongoing project after a compact or a
fresh session, by reading the project's own context documents instead of
re-deriving state from code. Output is a single concise brief in chat. **No side
effects** — this skill does not write files or run build/test/scan commands.

## When to use

- Right after a context compact, when prior state has been summarized away.
- At the start of a new session on a project you were mid-stride on.
- When the user asks to "catch up", "get oriented", "where were we", or invokes `/catchup`.

## The core idea

Mature projects keep **living context documents** — files written specifically so a
future reader (or future Claude) can resume. Classify candidate docs by **role,
not filename**, then read the freshest, most-digested ones first and treat large
vision docs as reference pulled on demand. The goal is the *delta that changes the
next action*, not a re-summary of everything.

## Step 1 — Discover the context docs

Look in the usual homes: repo root, `tasks/`, `docs/`, `notes/`, `.claude/`.
Use `git log --since` / file mtimes to spot the **freshest** docs — the most
recently rewritten one is almost always the state doc.

Sort what you find into roles:

| Role | What it holds | Typical names | How to read |
| ---- | ------------- | ------------- | ----------- |
| **State** (read first) | "Where we are right now"; rewritten each compact; often has a *When You Resume* / *What's Next* section | `CONTINUITY.md`, `STATUS.md`, `HANDOFF.md`, `SCRATCHPAD.md` | In full |
| **Plan** | The roadmap / task tracker | `TODO.md`, `ROADMAP.md`, `PLAN.md`, `TASKS.md` | Active/open section only; skip long *Completed*/archive tails |
| **Decisions** | What was decided and why | `DECISIONS.md`, `ADR-*`, `decisions/` | Index in full; follow into a per-decision file only if a rationale is needed |
| **Lessons / meta** | Correction patterns, working agreements | `LESSONS.md` | In full if present and small |
| **Vision** (large) | *What* the project is and *how* it's shaped | `PRD.md`, `ARCHITECTURE.md`, `DESIGN.md`, `SPEC.md` | **Outline first, then targeted sections** — never dump wholesale |
| **Entry / rules** | Onboarding + standing instructions | `README.md`, `CLAUDE.md`, `AGENTS.md` | Skim if not already loaded |

## Step 2 — Read in priority order, budget-aware

1. **State doc — in full.** It is the digest someone wrote for exactly this
   moment. Mine its *Where We Are*, *What's Next*, *Open decisions*, *Carry-over
   concerns*, and *When You Resume* sections — they often name the precise next
   action and which other sections to read cold.
2. **Plan doc — active section only.** Read the current/open round or milestone;
   skip the completed/archive tail unless the state doc points you there.
3. **Decisions index — in full** (usually small). Open a specific per-round/ADR
   file only when the brief genuinely needs that *why*.
4. **Lessons/meta — in full** if present and short.
5. **Vision docs — selectively.** These are large reference. Read the status
   line + the table of contents / reading-order table, then only the sections the
   state doc explicitly flags as needed-cold-after-compact.

Efficiency rules:
- Large file (>~40KB / ~1500 lines): outline via headers first, then read named sections — do not read the whole thing.
- Let the **freshest state doc be the spine**; everything else is pulled on demand against it.
- Don't re-read what's already in context.
- If no state doc exists, fall back to: newest plan doc + `git log --oneline -15` + README, and say the project lacks a living state doc.

## Step 3 — Produce the brief

One tight message. Aim for what changes the next action — not a per-doc summary:

- **Where we are** — 2–4 sentences of current state.
- **What's next** — the immediate entry point / recommended first move, lifted from the state doc.
- **Open decisions** — unresolved choices the user may need to make.
- **Watch-outs** — carry-over concerns, pressure points, known caveats.
- **Doc map** — one line listing which docs you read fully, skimmed, or skipped, so coverage is transparent.

Keep it skimmable. Offer to drill into any section the user wants.

## Worked example — Marain (this project)

The doc system here maps onto the roles cleanly:

- **State** → `tasks/CONTINUITY.md` — read in full; its *When You Resume* list names the exact next step and which PRD/ARCHITECTURE sections to read cold.
- **Plan** → `tasks/TODO.md` — read `## v0.2 implementation plan` (the open round) and the open-sub-decisions block; skip the long `## Completed` tail.
- **Decisions** → `tasks/DECISIONS.md` — read the index; open a file under `tasks/decisions/` only if a specific round's rationale is needed.
- **Lessons** → `tasks/LESSONS.md` — read if non-empty.
- **Vision** → `PRD.md` (*what*) and `ARCHITECTURE.md` (*how*) — do **not** dump (99KB ARCH). Use `ARCHITECTURE.md` §0 "Reading Order" table to jump to the section for the active round; read PRD sections only when CONTINUITY flags them.

A good Marain brief leads with the current round status (e.g. "R13 closed, R14+R15 is
the next entry point"), the open sub-decisions (e.g. `nihil` emit shape), the
pressure-release watch-outs (file LOC nearing 500), and a one-line doc map.
