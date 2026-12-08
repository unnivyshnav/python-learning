# Learning State

## Learner profile

- Experience: 5+ years in full-stack JavaScript development
- Python level: Beginner
- Daily learning time: Approximately 2 hours
- Primary goal: Python and FastAPI proficiency
- Secondary goal: AI development, RAG and MCP

## Environment

- Python 3.15.2, pip 26.2.2 (system install, C:\Python315). No `uv`; no venv yet — set up before FastAPI.

## Current status

- Last session: 2026-12-08 (short; diagnostic only)
- Current focus: Object references, mutability, truthiness
- Current project: Not started
- Current unfinished exercise: Mutation-vs-rebinding check (see Next action)

## Competency tracking

| Topic | Status | Last assessed | Next revision |
|---|---|---|---|
| Equality vs identity (`==` / `is`) | Developing (correct prediction, no reasoning given) | 2026-12-08 | 2026-12-09 |
| Truthiness | Developing (missed empty containers) | 2026-12-08 | 2026-12-09 |
| Mutable default arguments | Unfamiliar → explained | 2026-12-08 | 2026-12-09 |
| Mutation vs rebinding (`+=`, immutability) | Unfamiliar → explained, not yet verified | 2026-12-08 | 2026-12-09 |
| Data structures, functions, type hints, async, FastAPI | Not assessed | — | — |

## Weak concepts

- Mutation vs rebinding: did not see why list `+=` mutates but `y = y + [...]` / str `+=` rebinds.
- Default argument evaluation time (assumed JS per-call semantics).

## Recurring mistakes

- Applying JS semantics directly: `[]` truthy, defaults re-evaluated per call.
- Answers predictions without reasons — require a one-line reason each time.

## Completed exercises

- 2026-12-08: Initial diagnostic (5 output predictions) — 1 wrong (mutable default), 1 partial (`bool([])`), 3 correct.

## Project progress

Not started.

## Revision queue

- 2026-12-09: mutable defaults, empty-container falsiness, mutation vs rebinding (use new code, not the same examples).
- 2026-12-11: same set if 12-09 is solid.

## Next action

Have learner answer the pending check, with reasons:
1. `a = (1, 2); b = a; b += (3,); print(a)` → `(1, 2)`
2. `c = {"n": [1]}; d = c; d["n"] = d["n"] + [2]; print(c)` → `{'n': [1, 2]}` (new list, but assigned into the shared dict)
If correct with reasoning, move on to functions/arguments (`*args`, `**kwargs`, keyword-only) and get to FastAPI quickly.
