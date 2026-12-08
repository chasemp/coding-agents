# External Learn Review: Trim Reaper dependency-reduction workflow (Jim Manico)

**Source:** text pasted into a session by the repo owner, attributed to Jim Manico. Original URL not recorded.
**Upstream:** not known
**Reviewed:** 2026-12-08
**Summary verdict:** Adopt as a user-invoked command (`/trim-deps`) with adaptation, plus one always-loaded bullet in `CLAUDE.md` for the case the source does not cover (adding a dependency). Tagline rejected.

## Problem Statement

This repo had no guidance on third-party dependencies. The only mention was
the "fail loud" bullet in `CLAUDE.md` § Code Style, which is about a
dependency failing at runtime, not about whether to have it. A session could
add a library, or be asked to remove some, with nothing to work from.

## Source Summary

Eight prompts, run one at a time, ordered from least to most risk:

1. Remove confirmed unused dependencies
2. Use the standard library
3. Replace simple functionality
4. Consolidate overlapping libraries
5. Reduce heavy dependency trees
6. Separate development from production
7. Evaluate larger replacements
8. Verify the final result

Followed by a five-item report (removed, scope changes, local code added,
retained and why, checks not completed) and the principle "Every dependency
should justify its maintenance cost. So should every replacement."

## Our Current Coverage

- `CLAUDE.md:119` — "fail loud, fail early" mentions dependencies failing.
  Different axis.
- `CLAUDE.md` § Type Safety (Rust) — requires `thiserror` and `zeroize`.
  This is guidance to *keep* specific libraries.
- `CLAUDE.md` § Development Workflow — declared gate, commit-before-mutate,
  destructive-git checks. These apply to any dependency change but say
  nothing about dependencies themselves.

**Gap:** nothing on when to add a dependency, and no procedure for removing
them.

## Approach

| # | Candidate | Rating | Where it landed |
|---|-----------|--------|-----------------|
| 1 | The eight passes and their order | adopt | `commands/trim-deps.md` § The passes |
| 2 | "Run these one at a time" | adopt | Rule 1 of the command; one pass per invocation via `$ARGUMENTS` |
| 3 | "Treat scanner findings as candidates" | adopt | Rule 3 |
| 4 | Report format | adopt with adaptation | § Report; added deferred items and the gate result |
| 5 | Closing principle | adopt | Quoted in the command and in `CLAUDE.md` § Code Style |
| 6 | "Small, maintainable modules and focused tests" (pass 3) | adopt with adaptation | Rule 5: tests pin the library's behaviour before the swap |
| 7 | "Establish the build and test baseline" (pass 1) | adopt with adaptation | Rule 2: committed green state plus the declared gate, for every pass |
| 8 | Tagline "Third-party libraries must all die" | reject | Not carried over |

Added, not in the source:

- **Keep-list** (rule 6): crypto, secrets, auth, parsers for untrusted
  input, sanitizers, and libraries our language rules name.
- **Pass 7 presents before it implements.** The source says "implement only
  bounded replacements with a clear net benefit"; whether the benefit is
  clear is the user's call.
- **No commit without approval** (rule 8), per `CLAUDE.md` § Development
  Workflow.
- **The always-loaded bullet** in `CLAUDE.md` § Code Style for adding a
  dependency.

## Reasoning

**Why a command, not a skill or an agent.** `agents.md` § Choosing Your
Mechanism: a multi-step workflow the user explicitly starts is a command.
The source itself says to run the passes one at a time. A skill that loads
whenever dependencies come up could start removing libraries during
unrelated work. An agent that gates dependency changes is a different job
(blocking additions) from the source (pruning). The repo owner chose the
command on 2026-12-08.

**Why one bullet in `CLAUDE.md` as well.** The command only runs when asked,
so it does nothing at the moment a session is about to add a library. That
moment needs something always loaded. `CLAUDE.md` is already over its
200-line budget, so the addition is a single bullet and the procedure stays
in the command.

**Why the tests-first rule.** Passes 2, 3 and 7 replace working code. Tests
written after the swap can only show that the new code agrees with itself.
Tests written first and seen passing against the library show the two
agree on what the project uses.

**Why a keep-list.** The source's pass 7 says to retain specialized
libraries but leaves "specialized" to judgment. For crypto, auth and
parsers of hostile input, a wrong judgment is a vulnerability rather than a
bug, so those are named rather than left to the pass.

**Why reject the tagline.** It contradicts the body it introduces, and an
agent takes a heading as literally as a step.

## Conflicts Worth Surfacing

- `CLAUDE.md` grows by one line while over budget. Accepted for now; the
  budget overrun predates this change.

## Open Questions

- The command is untested against a real project. First full run should
  feed back into the keep-list and the pass boundaries (see the ledger
  entry's follow-ups).
