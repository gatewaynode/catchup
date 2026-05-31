# catchup

A [Claude Code](https://claude.com/claude-code) skill that re-orients fast after a
context compact or a session restart — by reading a project's own **living context
documents** instead of re-deriving state from code.

It classifies docs by *role* (status/handoff, plan/todo, decisions, lessons,
vision) rather than filename, reads the freshest and most-digested ones first,
treats large vision docs as reference pulled on demand, and produces a single
concise *where we are / what's next* brief.

**Chat brief only** — it never writes files or runs build/test/scan commands.

## When it fires

- Right after a context compact, when prior state has been summarized away.
- At the start of a new session on a project you were mid-stride on.
- When you ask to "catch up", "get oriented", "where were we", or invoke `/catchup`.

## Install

Drop the skill folder into your Claude Code skills directory:

```sh
# User-level (available in every project)
git clone https://github.com/<you>/catchup.git ~/.claude/skills/catchup

# or copy just the skill file into an existing checkout
mkdir -p ~/.claude/skills/catchup
cp SKILL.md ~/.claude/skills/catchup/
```

For a single project instead, place it at `<repo>/.claude/skills/catchup/SKILL.md`.

Claude Code discovers the skill from the `name`/`description` frontmatter — no
other registration needed.

## How it works

1. **Discover & classify** context docs across the usual homes (`tasks/`, `docs/`,
   repo root), using git freshness to spot the current state doc.
2. **Read budget-aware** — state doc in full, plan's active section only, decisions
   index only, and vision docs *outlined-then-targeted* (never dumped wholesale).
3. **Brief** — Where we are / What's next / Open decisions / Watch-outs / Doc map.

The skill is a reusable template: it adapts to any repo that keeps status, plan,
decision, and vision documents, whatever they're named.

## Example: a real project's doc system

These roles aren't hypothetical. Here's how they map onto **Marain**, a Latin-keyword
transpiler whose context docs the skill was designed against:

| Role | File | How `catchup` reads it |
| ---- | ---- | ---------------------- |
| **State** | `tasks/CONTINUITY.md` | In full — rewritten on every compact, with a *When You Resume* checklist that names the exact next step and which spec sections to read cold. |
| **Plan** | `tasks/TODO.md` | Active section only (`## v0.2 implementation plan` + open sub-decisions); the long `## Completed` tail is skipped. |
| **Decisions** | `tasks/DECISIONS.md` + `tasks/decisions/` | Index in full; a per-round rationale file (e.g. `R13_functio_calls.md`) is opened only when a specific *why* is needed. |
| **Lessons** | `tasks/LESSONS.md` | Read if non-empty. |
| **Vision** | `PRD.md` (*what*) · `ARCHITECTURE.md` (*how*) | **Never dumped.** `ARCHITECTURE.md` is ~99KB — the skill uses its §0 "Reading Order" table to jump straight to the active round's section. |

The payoff is the read budget. A naive "read the context docs" would pull ~180KB
across five files. `catchup` reads `CONTINUITY.md` in full (it's the digest written
for exactly this moment), skims the active slice of `TODO.md`, glances at the
decisions index, and touches the two big vision docs only through their tables of
contents — a fraction of the tokens, with the part that changes the next action up front.

### Sample brief

Running `/catchup` against Marain mid-project produces something like:

> **Where we are** — v0.2 mid-stride. Round 13 (`functio` declarations, `redde`
> returns, function calls) closed clean: 415 tests passing, sentrux signal improved.
> Two pressure-release file splits landed (`ast_tests.rs` sibling, `parser/expressions.rs`).
>
> **What's next** — Round 14+15 (`pro` loops + range tokens + `nihil`), batched.
> Entry point is the 6-point framing slate in `CONTINUITY.md` → *What's Next*.
>
> **Open decisions** — emit shape for `nihil.` (`();` vs `{}`, leaning `();`); range
> arity (likely just `a..b` and `a..=b` in v0.2).
>
> **Watch-outs** — `emit.rs` at 454 LOC may cross the 500 target as R14+R15 lands;
> three carry-over concerns stay pinned (Variabile runtime, cross-file Stage 2 diagnostics).
>
> **Doc map** — read `CONTINUITY.md` (full), `TODO.md` (active plan), `DECISIONS.md`
> (index); skimmed `ARCHITECTURE.md` §0; skipped `PRD.md` (no flagged sections).

## License

MIT — see [LICENSE.md](LICENSE.md).
