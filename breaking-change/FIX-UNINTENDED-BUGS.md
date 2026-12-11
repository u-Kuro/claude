# Bug Hunt Plan

**Goal:** Find unintended bugs in this codebase, show them to the user in plain language, let the user decide what to do about each one, then fix exactly what was approved.

**Date this plan was written:** 2026-12-11

---

## Ground Rules

1. **Backward compatibility does not matter.** The user is fine with breaking changes and with resetting or rewriting any work in the codebase. Change public APIs, schemas, file formats, configs, and function signatures freely if that is the cleanest fix. Do not add compatibility shims, deprecation layers, or migration code. Delete dead code instead of preserving it.
2. **"Unintended bug" means** behavior that differs from what the code, its comments, tests, docs, or names clearly intend. It does not mean style nitpicks, refactors, or feature requests. Those can go in a short "Not bugs, but noticed" list at the end of the findings, and nothing in that list gets fixed unless the user asks.
3. **Evidence over speculation.** Every finding needs a concrete trigger scenario and, where practical, a failing test or a traced execution path. Do not invent bugs to pad the list. If unsure, say so and give a confidence level.
4. **No fixing before approval.** Nothing is changed in Phases 0 to 4 except the report files under `docs/bug-hunt/` (and throwaway repro tests, which must be clearly labelled).
5. **Stay in scope.** If a new bug turns up during fixing, add it to the findings and ask the user. Do not silently fix it.
6. **Still ask before actions outside the repo**: pushing to a remote, touching production data, deleting things outside the project folder, or spending money. Breaking changes inside the repo are pre-approved.

---

## Phase 0: Orient

- Read the README, top-level layout, dependency files, and CI config.
- Identify languages, frameworks, entry points, and the main modules.
- Find the build, test, lint, and type-check commands. Run them once and record the **baseline** (what passes, what already fails) in `docs/bug-hunt/00-baseline.md`.
- If this is a git repo, create a checkpoint (`git tag pre-bug-hunt` or a commit). This is a convenience only and must never limit what the fixes can change.

**Output:** `docs/bug-hunt/00-baseline.md`

---

## Phase 1: Research recommended approaches

Search the web for current, recommended ways an LLM can find unintended bugs in a codebase. Today is December 2026, so favor recent sources and note the publication date of each.

**Search angles (run each separately, 8 to 15 searches in total):**
- LLM-assisted bug finding and code review: what works and what causes false positives
- LLM plus static analysis: using analyzers to produce candidates and the LLM to triage them
- LLM-generated tests, property-based testing, and fuzzing to confirm suspected bugs
- Vulnerability and logic-bug detection benchmarks and what their results say about prompting strategy
- Multi-pass or multi-agent review (separate "finder" and "verifier" roles)
- Bug classes to hunt for: concurrency, error handling, resource leaks, off-by-one, null/undefined, state and ordering, input validation, time and timezone, numeric overflow and precision, security

**Prefer** papers, vendor docs, reputable engineering blogs, and tool documentation. Skip low-quality listicles.

**Starting hypotheses to verify, not assume:**
- Run linters, type checkers, and sanitizers first, then have the LLM triage their output.
- Review module by module using different "lenses" (one bug class per pass) instead of one vague "find bugs" pass.
- Compare comments, docs, names, and tests against what the code actually does.
- Mine git history for past bug-fix commits and look for the same pattern elsewhere.
- Trace data flow and error paths across function and module boundaries.
- Use a second, skeptical pass to try to disprove each candidate before reporting it.
- Write a failing test to prove a bug is real.

**Then decide:** pick the 4 to 7 approaches that best fit this codebase's language, size, and test setup, and say why. Drop the rest.

**Output:** `docs/bug-hunt/01-approaches.md` containing:
- The sources (title, URL, date), each with a one-line takeaway in your own words
- The chosen approaches and the reason for each
- The ordered hunt procedure you will follow in Phase 2

---

## Phase 2: Hunt for bugs

Follow the procedure from Phase 1.

1. **Prioritize** modules by risk: core logic, data handling, auth and security, concurrency, I/O and parsing, recently changed or heavily patched files, and areas with weak test coverage.
2. **Run the tools** (linters, type checkers, sanitizers, existing tests) and collect candidates.
3. **Run LLM review passes**, one lens at a time per module. Record each candidate as it is found.
4. **Verify every candidate** by trying to prove it:
   - Write a minimal failing test or repro script (store under `docs/bug-hunt/repros/`), or
   - Trace a concrete execution path that triggers it and write the trace down.
   - If it cannot be shown, mark it **low confidence** or discard it.
5. **De-duplicate** and merge candidates that share a root cause.
6. **Rate** each finding for severity (Critical / High / Medium / Low) and confidence (High / Medium / Low).

**Finding format** (use this for every entry in `docs/bug-hunt/02-findings.md`):

```
### BUG-001: <short title>
- Location: <file:line(s)>
- What's wrong: <technical description>
- Trigger: <exact scenario that causes it>
- Evidence: <failing test, repro, or traced path>
- Severity: <Critical | High | Medium | Low>
- Confidence: <High | Medium | Low>
- Fix options:
  - A) <option> (effort, risk)
  - B) <option> (effort, risk)
  - C) Ignore / leave as is
- Suggested default: <A/B/C> because <reason>
```

**Output:** `docs/bug-hunt/02-findings.md`, ordered by severity, then confidence.

---

## Phase 3: Present findings to the user

For each finding, show a plain-language **card**. Do not paste the technical entry. Write for someone who does not read code.

**Card format:**

```
BUG-001 | <short title> | Severity: <level> | Confidence: <level>

In plain words (ELI5):
<2 to 3 sentences, everyday analogy, zero jargon. Example: "The app counts
your cart total before removing items, so deleted items still get charged.
It's like a cashier ringing up everything you picked up, even what you put back.">

Where: <file or feature, in plain terms>
What could go wrong: <real-world impact>

Options:
  A) <plain-language option>  (Recommended)
  B) <plain-language option>
  C) Leave it alone

Why I suggest A: <one sentence>
```

**Presentation rules:**
- Show the most severe findings first.
- Always mark exactly one option as the suggested default, and always include a "leave it alone" option.
- Group findings that share a root cause into one card.
- If there are many findings, present them in batches (about 4 at a time, using the question tool if available) so the user is never overwhelmed.
- Begin with a one-paragraph summary: how many findings, how many per severity, and what was covered.
- Offer a shortcut: "Reply 'defaults' to accept every suggested option."

---

## Phase 4: User decisions

1. Collect the user's choice for every finding. If a finding gets no answer, apply the suggested default only if the user said "defaults." Otherwise ask again.
2. Record the choices in `docs/bug-hunt/03-decisions.md`:

```
| Bug | Title | Chosen option | Notes from user |
|-----|-------|---------------|-----------------|
```

3. Show the final list of **what will be fixed and what will be skipped**, and get one last confirmation before touching any code.

---

## Phase 5: Fix

Only work on findings the user approved, in this order: Critical, High, Medium, Low (adjusted for dependencies between fixes).

For each approved fix:
1. Write or reuse a failing test that captures the bug (when practical).
2. Implement the chosen option. Breaking changes are fine. Do not add backward-compatibility code. Remove code that becomes dead.
3. Run the relevant tests, then the full suite. Fix anything the change breaks.
4. Update docs and comments that the fix makes wrong.
5. If this is a git repo, make one commit per fix: `fix(BUG-001): <title>`.

If a fix turns out to be bigger or riskier than described, stop and check with the user before continuing. If new bugs are discovered, log them in `02-findings.md` and ask. Do not fix them unasked.

**After all fixes:**
- Run the full build, tests, lint, and type-check. Compare against the Phase 0 baseline.
- Write `docs/bug-hunt/04-report.md` listing: bugs fixed, bugs skipped (by user choice), tests added, anything left failing and why, and any new findings.
- Give the user a short summary of the outcome.

---

## Definition of Done

- [ ] Approaches researched, with sources recorded
- [ ] Codebase hunted using the chosen approaches, every finding verified or marked low confidence
- [ ] Every finding shown to the user with an ELI5 card and a suggested default
- [ ] User choices recorded and confirmed
- [ ] Approved fixes implemented with tests
- [ ] Full test, lint, and type-check run is at least as green as the baseline
- [ ] Final report written

## File Layout

```
docs/bug-hunt/
  00-baseline.md
  01-approaches.md
  02-findings.md
  03-decisions.md
  04-report.md
  repros/
```
