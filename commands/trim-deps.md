---
description: Reduce third-party dependencies one pass at a time (unused, stdlib, simple replacements, consolidation, heavy trees, dev/prod scope, larger replacements, final verification); runs a single pass per invocation and stops for review
argument-hint: "[pass number 1-8]"
---

Run **one pass** of the dependency-trimming workflow below against the current
project, then stop. Pass to run: `$ARGUMENTS`.

If no pass number was given, do not start trimming. List the eight passes,
say which ones the git log shows were already run (`trim-deps pass N` in
commit subjects), and name the next one.

Adapted from Jim Manico's "Trim Reaper" workflow (see `EXTERNAL-LEARNINGS.md`,
2026-12-08). The principle, in his words: every dependency should justify its
maintenance cost. So should every replacement.

## Rules for every pass

1. **One pass per invocation.** Never continue into the next pass. The passes
   are ordered from least to most risk, and each one changes what the next
   one finds.
2. **Start from a committed green state.** Run `git status --porcelain`. If it
   prints anything, stop and say so: uncommitted work is not a restore point.
   Then run the repo's declared gate (the command CI runs) and name it in your
   output. If the gate is red before you change anything, stop and report.
   If the repo declares no single gate, say that; do not invent one.
3. **Scanner output is a list of candidates, not findings.** A tool saying a
   package is unused is a reason to look. Confirm by hand before removing.
4. **One dependency at a time.** Remove or replace it, run the gate, record
   the result. A red gate means that one change is reverted or fixed before
   touching the next dependency.
5. **Replacement code is production code.** Before swapping a library for
   local code or a standard-library call, write tests that pin the behaviour
   the project relies on, and watch them pass **against the library**. Then
   swap the implementation under them. Tests written after the swap only
   prove the new code agrees with itself.
6. **Keep-list: never replace these with local code.** Cryptography, key and
   secret handling, authentication and session handling, parsers for
   untrusted input (HTML, XML, YAML, archives, images), sanitizers and
   encoders, and any library the project's language rules name (for Rust in
   this setup: `thiserror`, `zeroize`). Passes 1, 4, 5 and 6 may still apply
   to them; passes 2, 3 and 7 may not, unless the standard library provides
   the same primitive.
7. **Defer, do not force.** Anything that turns out harder than its pass
   describes goes in the report under "deferred", with what you found.
8. **Do not commit.** End with the report and wait for commit approval.
   Suggested subject: `deps: trim-deps pass N — <summary>`.

## The passes

### Pass 1: Remove confirmed unused dependencies

Check every place a dependency can be used before calling it unused:
application code, dynamic loading and plugin registration, configuration
files, scripts, tests, and build and deployment tooling. Remove the confirmed
ones and let the package manager prune transitive packages that are no longer
required. Report each removal with the evidence that it was unused.

### Pass 2: Use the standard library

Replace functionality the language's standard library or the supported
platform APIs already cover. Preserve behaviour, error handling, and
compatibility with every runtime version the project supports. Check the
edge cases (empty input, encodings, time zones, large values) before
removing the dependency.

### Pass 3: Replace simple functionality

Replace narrowly scoped utilities with a small local module and focused
tests. Judge "simple" by correctness and maintenance burden, not by line
count. Anything that reveals real complexity once you read its source is
deferred to pass 7.

### Pass 4: Consolidate overlapping libraries

Where two libraries do the same job, keep one and move callers onto its
supported API. Do not add significant new coupling to get there. Say why the
retained library is the better fit.

### Pass 5: Reduce heavy dependency trees

Find libraries that pull in a large subtree for functionality the project
barely uses. Options: a supported minimal package, turning off unused
optional features or extras, or an alternative the project already has.
Compare the resolved dependency graph before and after. Never remove a
transitive package that a retained dependency still requires.

### Pass 6: Separate development from production

Move build, test and development dependencies to the correct scope and keep
them out of production artifacts where the ecosystem supports it. Verify with
a clean production-only install and a representative runtime flow. Report
scope changes separately from removals: a moved dependency is not a removed
one.

### Pass 7: Evaluate larger replacements

For each remaining candidate, compare implementation effort, code added,
security, correctness, performance and ongoing maintenance. Present the
comparison and a recommendation **before** implementing; implement only
bounded replacements with a clear net benefit, one per approval. Keeping a
specialized library is a valid outcome and is recorded as one.

### Pass 8: Verify the final result

From a clean checkout: reproducible install, build, full gate, and
representative application flows. Update manifests, lockfiles,
documentation, and the SBOM if the project has one. Then produce the
cumulative report across all passes.

## Report (every pass)

- Direct dependencies removed, and transitive dependencies that went with them
- Production scope changes (pass 6 only; kept separate from removals)
- Local code added: files, line counts, and the tests that cover it
- Dependencies examined and retained, each with the reason
- Deferred items and what made them harder than expected
- Checks you could not complete, and why
- The gate command you ran and its result, before and after
