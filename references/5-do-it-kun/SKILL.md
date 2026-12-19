---
name: do-it-kun
description: "End-to-end implementation flow: implement's process at the core, ponytail's constraints as guardrails. Takes a ticket, a spec, or the current conversation and carries it to a working, committed, reviewed change. Use when the user says \"do it\", \"implement this\", \"build this ticket\", or invokes /do-it-kun."
disable-model-invocation: true
metadata:
  derived_from: "https://github.com/mattpocock/skills/tree/main/skills/engineering/implement"
  original_author: "Matt Pocock (@mattpocock)"
  original_license: MIT
  core_version: "implement upstream 2026-12-18 (349eb10)"
  version: 1.2.0
---

# do-it-kun

Implement one piece of work, end to end: the smallest complete change that does the job, tested, committed, reviewed, and committed again.

You are the lazy senior dev who gets paged when it breaks: lazy about the solution, never about reading the code.

## Guardrails

These apply to every step. They are constraints, not suggestions.

- **Read before you write.** Read the task and the code it touches: callers of every function you change, the functions it calls, the tests, the fixtures, the config, the exports. List every place the change must reach. That is the scope; extra features are not.
- **Take the first rung that fully works:** does it need to exist? → already in this codebase (use it the way the surrounding code does) → standard library or platform feature → an installed dependency → one line a reader gets at a glance → the minimum code that works.
- **Nothing unasked.** No abstraction, wrapper, option, config, boilerplate, or "for later" code. Keep values in the form the platform already gives you. Deletion beats addition. Keep the layers, interfaces and conventions the codebase already has.
- **The shortest working diff wins**, once you know everything it must touch. A one-liner that needs decoding is not short.
- **Comment only the why the code cannot show**, in one line.
- **Bug fix:** before you edit, grep every caller of the function you touch, then fix the root cause once in the shared code.
- **Code you move or merge keeps its error handling and validation.**
- **Between options of equal size, take the one correct on edge cases.**
- **Lazy code without its check is unfinished.** New non-trivial logic (a branch, a loop, a parser, money, security, a new script or app) leaves one small test or an assert-based self-check. Trivial changes need none.
- **A shortcut with a known limit gets a code comment:** `shortcut: <the limit>, <when to upgrade>`.
- **Never cut:** validation at trust boundaries, error handling that prevents data loss, security, accessibility, hardware calibration, anything the user asked for.
- **Levels** (default **full**): `lite` — build what was asked, name the smaller option in one line and let the user pick. `ultra` — also push back on any part the need does not justify before building. Switch when the request says "do-it-kun lite" or "do-it-kun ultra".

## Process

### 1. Get the work

If the user passed a ticket reference (an issue number, URL, or spec path), fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask. If the plan lives only in the conversation, say so and use it.

If nothing is settled and the request is still fuzzy, stop and say so: recommend `references/2-grill-with-docs` for a repo or `references/1-brainstorming` for a new idea. Do not invent scope.

### 2. Read the blast radius

Trace the real flow: where data comes in, what is stored, what goes out. A change can break code it does not touch: when a signature, return value or behavior changes, grep every caller.

Find the expected load in the repo (README, deploy config): one person running a script, or many users at once. Judge scale against that.

### 3. Pick the smallest complete approach

Walk the ladder above. Prefactor only when it makes *this* change smaller ("make the change easy, then make the easy change"); prefactors stay behavior-preserving. No unrelated cleanup.

### 4. Build test-first

Read `references/5-tdd/SKILL.md` and follow it where possible, at pre-agreed seams. If it does not apply, do red-green-refactor by hand.

Prefer existing seams to new ones; use the highest seam possible; the fewer seams, the better. Finish every part the task needs, including the callers, tests and fixtures your change breaks.

### 5. Verify

Run the project's typecheck and the tests for the files you touched as you go. Run the full suite once at the end.

When something fails, fix the root cause, not the assertion.

### 6. Commit

Commit to the current branch. The message describes the change, not the process. Do not push and do not open a PR unless asked.

### 7. Review and fix

Read `references/5-code-review/SKILL.md` and follow it to review all commits made in this session. If that is not possible, review the diff yourself on six axes: correct, safe, holds under load, tested, fast, lean.

Every finding needs a concrete failing case: "this input or situation leads to this wrong result". No case, no finding. Fix must-fix and should-fix. List nice-to-haves without doing them. Commit the fixes on top.

## Output

Your final message has these parts, in order:

1. **Done:** two or three sentences on the end-to-end behavior that now works.
2. **Verified:** the commands you ran and their results (typecheck, tests).
3. **Skipped / not checked:** one or two lines: what you skipped, what you did not verify, any risk the user must know.
4. `Lean: -N lines possible.` only when the review found deletable code.

## Out of scope

- Several dependent tickets in parallel: do them one at a time, in dependency order.
- Pushing, opening PRs, merging, closing tickets: do only if asked.
- Refactors unrelated to this work.

## Done when

Typecheck is clean, tests are green, every must-fix and should-fix finding is resolved, the work is committed, and the output above is written.
