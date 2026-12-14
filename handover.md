# Kickoff (read first)

You are on a different computer from the one these briefs were written on.

1. **Get the real repo.** Work from a fresh clone of GitHub `main`, not from any
   unzipped copy of the factory (an older zip has no git history and lacks
   later commits):
   `gh repo clone Aabid-A/code-factory && cd code-factory && git log --oneline -1`
   The head must be `3ab63fa Rework the factory around PR review and a UI check kit (#1)`
   or newer. If it is older or the clone fails, stop and say so.
2. **This message is the whole brief.** Appendix A is the detailed gap list and
   workstreams W1–W4. There are no brief files to read from disk. Save this
   message as `docs/briefs/fable-handover.md` in your first PR (the plan PR),
   so the brief is versioned with the plan.
3. Then follow section 7 below: plan PR first, then the workstreams, one branch
   and PR each, never merging. The owner merges.

---

# Handover: make code-factory the best version we can build

Run this with Claude Fable at the highest reasoning effort, in a clone of
`Aabid-A/code-factory` (private) on GitHub `main`.
Appendix A at the end holds the detailed gap list and workstreams W1–W4; they still apply.

---

## 1. Mission

Turn code-factory into a system that gives one person the output of a strong
product team. That means shipping products with:

- **exceptional UI and UX**: it looks and feels like a top studio made it, on
  every surface
- **exceptional delivery**: it works, it's tested, it's fast, it's observable,
  and it ships often
- **speed and efficiency**: short time from idea to merged PR, low token and
  money spend, high parallelism, little waiting
- **no slop**: no generic AI look, no filler code, no filler prose, no
  unverified claims

You have authority to decide and to edit the factory. The owner keeps
authority over product direction and taste (section 4).

## 2. What exists today (read it all before deciding anything)

The factory is a harness-agnostic, model-agnostic set of agent skills,
workflow rules and GitHub automation that takes work from an idea to a merged PR.

- `AGENTS.md`: the workflow. Its managed block is refreshed by
  `install.sh --update` and limited to 110 lines. The project's own sections
  come after it.
- `skills/`: 17 skills, each ≤ 120 lines:
  - planning: `plan`, `grill`
  - building: `start`, `code-structure`
  - UI: `ui-design` (with `motion.md`, `3d.md`, `scene-lifecycle.js`), `design-review`
  - proof and shipping: `prove`, `ship`, `pr`, `review-loop`, `revise`
  - running and support: `dispatch` (`factory.py`, `worker-brief.md`),
    `domain-docs`, `retro`, `unslop`, `create-verification-skill`, `new-project`
- `skills/dispatch/factory.py` (no model in it) has these commands:
  - `board`: batches issues whose files don't overlap
  - `dispatch`: publishes merged plans as issues, tidies labels, fills worker slots
  - `validate`: checks plan folders
  - `automerge`: auto-merges only safe PRs (a task PR, two-way door, no unticked
    "(needs you)", no requested changes, required checks), and comments why
    otherwise
  - `route`: turns a GitHub event into plan, build or revise; checks the author
    is a collaborator; picks the model tier from mode, Type and Difficulty
- Workflows (`templates/github/workflows/`):
  - `checks.yml`: jobs `checks` and `pr-hygiene`
  - `factory-dispatch.yml`: hourly and on events
  - `factory-worker.yml`: runs `claude -p` or `$FACTORY_AGENT_CMD` with a
    per-run budget
- Brakes:
  - ruleset "factory: protect main", applied by `github/setup.sh`: 0 approvals
    by default, code owners for their paths, required checks, no pushes to main
  - `.githooks/`, a Claude Code guardrail hook, and `scripts/check.sh`
- UI kit (`install.sh --ui`, `templates/ui-kit/`): Playwright and axe checks
  for tokens, accessibility, states, layout and type, motion, 3D scenes,
  speed, weight and visual diffs. `selftest/ui-kit/run.sh` proves it against
  53 planted defects.
- `design-references/`: 13 reference sites, each as a summary plus a full
  prompt, with `INDEX.md` and `STYLE.md` (modes A quiet light and
  B cinematic dark). The direction is set; the details are still a draft and
  every "Your take" is empty.
- `test.sh`, run by `scripts/check.sh`, tests the factory itself, using a
  fake `gh`. Run `selftest/ui-kit/run.sh` for the browser kit.
- First real project: `Aabid-A/airmouse`, a Python desktop app that moves the
  cursor by hand gesture through a webcam. It still runs the old factory. Leave
  migrating it to the owner.

## 3. Outcome you are building towards

The finished flow, end to end:

```
OWNER                                   FACTORY (unattended)
PRODUCT.md, STYLE.md, taste session
idea  ──► grill (big ideas) ──────────► plan PR: spec + Experience + tasks
          answer "Decisions for you"     + Decisions for you + Assumptions
merge plan ───────────────────────────► task issues, board batches, workers start
pick a visual direction (new surfaces) ◄─ direction options (2–3), then build
                                         build ─► prove ─► review (code, spec,
                                         direction, design, fresh context)
                                         ─► safe PRs merge on green; preview deploy
check "(needs you)", merge held PRs  ◄── held PRs, with a reason
read the daily digest ◄─────────────── digest: merged, waiting, stuck, spend
                                         ledger ─► retro tunes rules and models
```

The owner's touchpoints are only:
- direction: `PRODUCT.md`, taste and style
- grilling big ideas
- answering plan decisions
- picking visual directions
- hand checks marked "(needs you)"
- merging held PRs
- reading the digest

Everything else runs without them.

## 4. What you decide, and what you leave to the owner

**Decide yourself**, and record each decision with its reason in the PR's
Assumptions: architecture, file layout, scripts, tests, check thresholds,
routing tables, defaults, wording, and how to structure skills.

**Default answers to the owner's open questions.** Use these unless the code
gives you a strong reason not to, and if you depart from one, say why in the PR:

1. Direction answers live in the plan PR, and the merged plan is the record.
   Lasting decisions also become ADRs.
2. The unattended planner refuses big or vague ideas unless they were grilled
   or the Idea form's "direction set" box is ticked. It labels them `needs-human`.
3. The visual direction gate applies only to a new screen, a new lead (scene,
   film or motion sequence), or a new mode.
4. The gate offers 2 options by default and 3 for a landing or hero screen:
   stills, plus clips where motion matters.
5. Protected paths always wait for the owner:
   - direction: `PRODUCT.md`, `design-references/STYLE.md`, `docs/adr/**`,
     `docs/plans/**`
   - the brakes: `scripts/check.sh`, `.github/workflows/**`,
     `tests/ui/budgets.json`, `ui.config.json`
   - `AGENTS.md`, `.github/CODEOWNERS`, and anything the project's
     `CODEOWNERS` names
6. The digest is daily, as one pinned issue updated in place.
7. Tiers for Claude: cheap = Haiku, standard = Sonnet, strong = Opus, at the
   current versions. Reviewers use a different model from the builder: another
   provider's if one is configured, otherwise a fresh context on standard.
   Design review uses strong.
8. The run ledger lives in one issue's comment thread.
9. Order: direction layer, then model routing, then UX in plans, then the
   visual gate, then the workstreams in section 5.
10. The UX guide covers desktop, TUI and CLI, and real-time hardware input now.
    A desktop-UI check kit waits until a real project shows what to measure.

**Never decide for the owner** (put these under "Decisions for you" in the PR
instead):
- the product direction of any project
- taste in `STYLE.md` and the references' "Your take"
- spending more money
- making anything public
- deleting the owner's data

## 5. Workstreams

W1–W4 are specified in Appendix A:
- W1: direction the owner controls
- W2: UX design inside the plan
- W3: the visual direction gate, plus a fresh-context design review with a rubric
- W4: model routing per step, plus the ledger

Build them as written there, then these. Each workstream is one issue, one
branch and one PR.

### W5. Anti-slop, enforced rather than requested

Slop is anything generic, unearned or unverified. Make each kind fail a check
where a tool can see it, and fail review where it can't.

- **Code slop**
  - Kinds to catch:
    - dead code
    - copy-pasted blocks
    - comments that restate the code
    - leftover TODOs with no issue number
    - wrappers or abstractions with one caller
    - unused exports
    - catch-and-ignore error handling
    - logging noise
    - speculative options and settings
  - Add a factory-owned `scripts/slop-check` (or a `check.sh` section) that
    runs per stack. Use the stack's own tools (unused-code finders,
    duplication detectors, lint rules for empty catches and TODO format) and
    keep the rules in one config the project can tune.
  - `review-loop`'s standards axis gets a short slop list for what tools miss.
  - `CODING_STANDARDS.md` gets "earn every line" rules.
- **UI slop**
  - Add a "generic AI look" list to `ui-design`, each item with the rule that
    replaces it:
    - purple or blue decorative gradients
    - a centred hero with a gradient headline and two buttons
    - three-card feature grids by default
    - emoji as icons
    - glassmorphism on flat colour
    - drop shadows everywhere
    - random accent colours
    - lorem ipsum, or placeholder copy that ships
    - stock-looking illustrations
    - the same rounded card for everything
  - Where it's measurable, add it to `ui-lint`: gradient text, more than one
    accent hue, emoji in UI strings, more card variants than the budget.
  - The design rubric scores "would a person know an agent built this?"
- **Prose slop.** `unslop` already has 20 rules. Make it checkable: a small
  linter for banned phrases and filler in PR bodies, commit messages and docs,
  run in `pr-hygiene`.
- **Claim slop.** Any "works", "fixed", "faster" or "passes" in a PR must point
  at evidence: a test name, output, a screenshot or a number. `review-loop`
  treats an unsupported claim as a finding. `pr-hygiene` checks that the
  Evidence section isn't empty on code PRs.

### W6. Speed and efficiency

Measure first. Record time-to-PR, time-to-merge, tokens and cost per run in
the ledger (W4), then improve the biggest numbers.

- **Faster CI.** Cache the stack's dependencies, the Playwright browsers and
  the agent CLI install in the worker and `checks` workflows. Fail fast.
  Split `check.sh` into `--quick` (format, lint, typecheck, changed-file
  tests; under a minute, used by `pre-push` and during the build) and full
  (CI).
- **Faster start.** The worker brief from `dispatch` and `route` carries a
  **context pack**: the issue, the spec section, the named Files, the related
  ADRs and glossary terms, and the matching `design-references` entries. The
  worker reads that instead of searching the whole repo. Cap what a worker
  reads before its first edit.
- **More parallel work.** The planner writes tasks with narrow Files so the
  board can batch more. Flag tasks whose Files cover whole directories.
  Raise default slots only when the ledger shows review keeps up.
- **Token economy.**
  - Skills stay short, with detail loaded only when needed (sub-files).
  - `AGENTS.md` stays the router.
  - Subagents return conclusions, not file dumps.
  - Reviewers get the diff, the spec and the context pack, not the whole repo.
  - Cheap models do wording and mechanical edits.
- **Golden paths.** Add opinionated starter stacks that `new-project` can lay
  down in minutes, each with `check.sh` filled, CI wired, tokens set up, and
  the UI kit or test setup ready:
  - a web app (choose a mainstream, well-supported stack: framework, styling
    with tokens, component primitives, unit tests, end-to-end tests)
  - a Python app or CLI

  Pick the stacks, justify them, and keep each small. A starter is a template
  the project owns after install, not a framework.

### W7. Delivery quality: from merged to shipped

- **Preview per PR** for web projects. Document the hook for the common hosts
  and make it optional. `design-review` and the owner review the preview URL,
  and the PR links it.
- **Release flow.**
  - Merges to `main` add to a changelog through the PR titles.
  - Releases are tagged and versioned.
  - A `release` step drafts the release notes, run through `unslop`.
- **Post-merge health.** A scheduled check runs the full `check.sh` and the
  end-to-end tests on `main`. On red it opens a `needs-human` issue with the
  first bad merge, found by bisecting the merged PRs. No automatic rollback,
  which stays out of scope.
- **Observability baseline** in the golden paths: structured errors and an
  error-reporting hook. Real products need this, and the factory should set it
  up rather than leave it to chance.
- **Product feedback.** `PRODUCT.md` goals carry their metric. Plans name how
  a feature's success is measured, and tasks include the instrumentation where
  the project has analytics. The digest can include those numbers once they
  exist.

### W8. Evals for the factory itself

The factory has to prove it gets better. Build a small, repeatable benchmark:

- A scratch repo fixture with a `PRODUCT.md`, a `STYLE.md` choice and three
  ideas:
  1. a small web feature with a UI surface
  2. a backend or logic change
  3. one deliberately vague idea that must be refused or grilled
- A script that runs the factory unattended against it (local or Actions)
  and records:
  - wall time and cost per stage
  - review findings by axis
  - design rubric scores
  - UI kit results
  - slop-check results
  - which PRs merged themselves and which waited, with the reasons
- Run it before and after each workstream, and put the comparison in that
  workstream's PR. A change that makes the numbers worse needs a reason.

## 6. Rules you must follow

- **Use the factory's own workflow on itself.**
  - One branch per workstream: `agent/<n>-<slug>` from `origin/main`, never
    work on `main`.
  - `scripts/check.sh` must be green on every commit you push.
  - `/pr`-format bodies with evidence.
  - `review-loop` on every code PR, with reviewers in a fresh context.
  - **Open the PRs, but don't merge them.** The factory repo has no ruleset,
    so the owner merges. Stack PRs on each other where needed, and say so.
- **Every safety rule gets a test that fails when the rule is removed.** Break
  it, watch the test fail, restore it, and note this in the PR.
- **Size limits:**
  - skills ≤ 120 lines, with descriptions that start "Use when/before/after/while"
  - the `AGENTS.md` factory block ≤ 110 lines
  - `test.sh` enforces both
  - detail goes in sub-files
  - a rule a tool can check belongs in a check, not prose
- **Harness- and model-agnostic.** Every capability that may be missing
  (subagents, image input, per-call model choice, a browser) has a written
  fallback. Claude Code specifics go in clearly marked optional notes.
- **Never overwrite project-owned files:** `install.sh --update` refreshes only
  what the factory owns. Test it.
- **Keep the "Legal and rights review" section in `AGENTS.md`**, and follow it.
- **Git:** no secrets in commits, and no force-push except `--force-with-lease`
  on your own branch. Write commit messages to a file and use `git commit -F`.
  End them with `Co-Authored-By: Claude Fable 5.2 <noreply@anthropic.com>`.
- **Keep what works.** Don't rewrite something that tests prove works unless
  the rewrite is measurably better (W8). Delete what nothing uses, and the
  tests prove it.
- **Spending:** use no paid service. Use no new runtime the factory doesn't
  already need, unless a golden path needs it for its own stack.

## 7. How to work

1. **Read everything in section 2, then Appendix A.** Write
   `docs/briefs/fable-plan.md`. For each workstream it holds:
   - the problem
   - your design
   - the files you'll touch
   - the tests that prove it
   - the risks
   - what you're deliberately leaving out

   Include a dependency graph across workstreams. Open it as the first PR
   (docs only) so the owner can redirect you cheaply.
2. **Don't wait on that PR unless it has "Decisions for you".** Start on W1 in
   its own branch. Work in the order of section 4, item 9, and stack PRs where
   one needs another.
3. **After each workstream,** run W8's benchmark once it exists, update the
   README's owner-touchpoints table, and update `CREDITS.md` if you adapted
   outside work.
4. **Finally, open a summary PR or issue.** It holds:
   - what changed
   - before and after benchmark numbers
   - what's left and why
   - the remaining "Decisions for you"
   - a short migration note for existing projects such as airmouse

## 8. The quality bar for your own output

- Each skill reads like a sharp senior engineer wrote it for another one: a
  short imperative, no padding, every rule with its reason or its check.
- No new concept without a name in the glossary-style wording the factory
  already uses: `lead`, `safe PR`, `(needs you)`, `protected path`, `tier`.
- No feature without a test and no claim without evidence.
- If a workstream turns out to be a bad idea once you've looked closely,
  don't build it. Say why in the plan PR. Judgement beats completeness.


---

# Appendix A. Brief: human-owned direction, a real UX layer, and model routing per step

Detailed gaps and workstreams W1–W4, referred to by the main brief above.

---

## Your role

You are improving **code-factory**: a harness-agnostic, model-agnostic set of
agent skills, workflow rules (`AGENTS.md`), scripts (`factory.py`,
`install.sh`, `github/setup.sh`) and GitHub automation. It takes work from an
idea to a merged pull request. Projects install it with `install.sh`, and
`--update` refreshes what the factory owns.

Read these before changing anything: `AGENTS.md`, `README.md`, `GUIDE.md`,
`skills/*/SKILL.md` (above all `plan`, `grill`, `ui-design` with `motion.md`
and `3d.md`, `design-review`, `review-loop`, `ship`, `revise`, `dispatch`),
`skills/dispatch/factory.py`, `design-references/STYLE.md` and `INDEX.md`,
`templates/` and `test.sh`.

## The goal, in one line

**People own the direction and agents own the execution.** The factory runs
unattended from an approved plan to merged PRs. It never decides product
direction, UX direction or visual direction alone, and never makes up
direction it wasn't given (no "vibing").

## Where the factory is now (verified 2026-12-14)

**Strong**
- Building runs unattended: plan PR, task issues, `start`, build, `prove`,
  `ship`, `review-loop`, `revise`.
- Safe PRs auto-merge: a task PR, a two-way door, no unticked
  "(needs you)" items, no requested changes, and required checks.
- UI engineering is measured on every change by the `--ui` kit:
  - tokens, accessibility, states, layout and type
  - motion, 3D scene budgets, speed, weight, visual diffs
  - 53 planted defects caught in its self-test
- The worker's model is picked per job (`factory.py model_tier`):
  - plans: strong
  - a second automatic revision: strong
  - Difficulty `hard`: strong, `easy`: cheap
  - otherwise by Type: `ui` and `refactor` strong, `docs` cheap, the rest standard

**Gaps to close**

Direction
1. The unattended `plan` skill settles every decision itself and lists them
   all under Assumptions, including product, UX and visual direction. Big
   direction choices are buried next to small details.
2. No document you own holds product direction (who it's for, goals,
   non-goals, principles). `STYLE.md` covers look and feel only.
3. Nothing stops an agent from changing direction or brakes in a PR that
   then auto-merges. Direction lives in `PRODUCT.md`, `STYLE.md`, ADRs and
   `docs/plans/*/spec.md`. Brakes are `scripts/check.sh`, the workflows,
   `tests/ui/budgets.json` and `ui.config.json` budgets, and the ruleset.
   `CODEOWNERS` can't guard them while the agents use the owner's own token.
4. The owner has no summary of activity (merged, waiting, stuck, spend), so
   steering means watching GitHub.

UX (the UI kit is strong; UX is thin)

5. No UX design step before building. There are no user flows, screen
   inventory, information architecture, per-screen states or copy in the plan.
   The `ui-design` "What no check sees" list is good, but it's a checklist at
   build time, not a design at plan time.
6. No visual direction gate. For a new screen or a new lead (scene, film,
   motion sequence), the worker picks the concept alone. Nothing produces two
   or three directions for the owner to choose from before the full build.
7. `design-review` is run by the agent that built the UI, judging its own
   work. There's no fresh-context reviewer, no side-by-side with the chosen
   reference, and no fixed rubric with scores that compare across PRs.
8. The taste anchor is weak:
   - `STYLE.md` "Details" is still marked as an agent's draft.
   - Every `design-references/sites/*.md` "Your take" (Like and Skip) is empty.
9. UX coverage is web-only. Nothing covers desktop apps, native apps,
   terminal (TUI or CLI) interfaces, or hardware feedback. The first real
   project, airmouse, is a Python desktop app that moves the cursor by hand
   gesture.
10. No usability heuristics (feedback, error recovery, consistency, user
    control), no voice-and-tone guide for copy, and no patterns for screens
    full of data (tables, dashboards, settings, forms with many steps).

Model routing

11. The tier is picked once per job and used for every step in it. A build
    job runs planning, coding, `review-loop`, `design-review` and `unslop` on
    the same model.
12. `review-loop` reviewers run on the builder's model and lean towards the
    builder's own view. A different model or a fresh context would catch
    more.
13. `design-review` needs a model that is good at reading screenshots.
    Nothing asks for one.
14. Only the model is set. Reasoning effort and spend cap per tier are not:
    `FACTORY_MAX_BUDGET_USD` is the same for every tier.
15. No feedback loop. Nobody records which tier built which PR or how it went
    (revisions, changes requested, CI failures), so tiers can't be tuned and
    a planner's Difficulty guess is never checked.
16. Local `/dispatch` puts the tier in the worker brief as text. Whether it
    takes effect depends on the harness, and nothing says how to make it.

## What to build

Work in this order. Each workstream is one issue and one PR, built with the
factory's own workflow (`start`, build, `prove`, `ship`).

### W1. Direction the owner controls

- **`templates/repo/PRODUCT.md`.** Sections:
  - Who it's for
  - The problem
  - Goals (measurable where possible)
  - Non-goals
  - Principles (ranked, so trade-offs resolve the same way every time)
  - What good looks like
  - Open questions

  Short and fill-in-the-blanks, like `ARCHITECTURE.md`. `install.sh` installs
  it, project-owned and never overwritten.
- **`plan` splits its output in two:**
  - `## Decisions for you`: every product, UX, visual or one-way-door choice.
    Each has two or three options, a recommendation and a one-line reason.
  - `## Assumptions`: details the agent settled itself.

  A plan PR with any unanswered "Decision for you" never merges itself. It
  doesn't anyway, but now say why. The owner answers by editing the PR or
  requesting changes, and `revise` updates the plan.
- **`plan` checks the idea against `PRODUCT.md`.** An idea that contradicts a
  non-goal, or that `PRODUCT.md` can't settle, gets a "Decision for you"
  instead of a guess. An empty `PRODUCT.md` means every direction choice is a
  decision for the owner.
- **Big or vague ideas go to `grill` first.** The unattended planner takes an
  idea only if it is small, or if the owner says the direction is settled
  (for example, a `direction-set` checkbox on the Idea form). Otherwise it
  comments "needs a grill session" and labels the issue `needs-human`.
  Keep this rule short and testable.
- **A third review axis, direction.** `review-loop` checks the diff against
  `PRODUCT.md` principles and non-goals and against `STYLE.md`. A conflict is
  a finding.
- **Protected paths.** A list in `AGENTS.md` Conventions (or a small
  `factory.json`) read by `factory.py automerge`. Any PR touching a protected
  path is not safe: it gets a comment and waits for the owner. Defaults:
  - `PRODUCT.md`, `design-references/STYLE.md`, `docs/adr/**`, `docs/plans/**`
  - `scripts/check.sh`, `.github/workflows/**`, `tests/ui/budgets.json`, `ui.config.json`
  - `AGENTS.md`, `.github/CODEOWNERS`

  Tests in `test.sh` must cover a protected path, a glob, and a path that
  isn't protected.
- **Digest.** `factory.py digest` (no model) updates one pinned issue,
  "Factory digest", each day and on demand. It lists:
  - what merged
  - what waits for the owner, with the reason from the automerge comment
  - `needs-human` items
  - plans with unanswered decisions
  - open PR count against the cap
  - runs and spend by tier, if workflow runs expose it

  The schedule is a new trigger on `factory-dispatch` or its own workflow.
  `test.sh` checks it against the fake `gh`.

### W2. UX design as part of the plan

- The `plan` spec gets a **`## Experience`** section for any idea with a
  person-facing surface (web, desktop, native, CLI, voice, hardware feedback):
  - the main user journeys as numbered steps
  - the screen or surface inventory, with each one's job and its lead (or "none")
  - per screen, the states: default, loading, empty, error, success, and stressed
    (long content, many items, a slow connection)
  - the key copy: headings, button verbs, error messages, in the voice from
    `PRODUCT.md`
  - navigation and how people go back or undo

  `factory.py validate` rejects a spec for a person-facing idea without this
  section. The plan's Type, or a new field, says whether there's a surface.
- **Task acceptance criteria take their wording from the Experience section,**
  so `review-loop`'s spec axis checks UX as well as function.
- **A `ux` skill, or a `ux.md` beside `ui-design`,** that holds:
  - usability heuristics written as checkable questions
  - a voice-and-tone template the project fills in `PRODUCT.md`
  - patterns for forms, tables, dashboards, settings, onboarding, empty first
    runs and destructive actions
  - guidance for non-web surfaces:
    - desktop: native conventions, menus and shortcuts, focus
    - TUI and CLI: help text, exit codes, colour fallbacks, progress
    - hardware or real-time input: latency budgets, visible system state,
      calibration flows, a way out of every mode

  It must stay under 120 lines; put detail in sub-files the way `ui-design`
  does.

### W3. A visual direction gate, then build

- A task that adds a new screen, a new lead or a new mode first produces
  **two or three directions**: still mockups, or short clips for motion. Each
  is built from `STYLE.md` and named references in `INDEX.md`, and they go in
  one "direction" PR, or a comment on the plan PR, with screenshots. The owner
  picks one and it becomes that screen's reference. Changes inside an existing
  direction skip the gate.
- Mark these tasks in the plan with a `direction-gate` task field. Workers on
  them stop after the directions and hand over. That's the one planned pause
  in the build loop, and it's by design.
- **`design-review` runs in a fresh context:** a separate reviewer agent, or a
  subagent with no memory of the build. It gets only:
  - the screenshots and motion frames
  - the chosen reference and `STYLE.md`
  - a fixed rubric

  The rubric scores each item 1–5: lead clarity, hierarchy, spacing rhythm,
  type, colour restraint, motion feel, state coverage, copy, accessibility as
  seen, and match to the reference. A blocker under 3, or an average under 4,
  fails it. Scores go in the PR, so taste becomes comparable across PRs.
- **The reference sits beside the build.** `design-review` puts a reference
  frame next to the built screen at the same width, so "match the reference"
  is judged by looking, not from memory.
- **Seed the taste anchor.** Add a `/taste` step, or a section in `new-project`,
  that walks the owner through `STYLE.md` "Details" and each site's
  "Your take" in one session. It records their Like and Skip answers and
  removes the "draft" banner. This is human work the factory organises, not
  agent work.

### W4. Model routing per step

- **Replace per-job tiers with a routing table** in one place: `factory.py`,
  with the README table generated or tested against it. It maps
  *(mode, step, Type, Difficulty) → tier + reasoning effort + budget*:

  | Step | Default tier | Why |
  |---|---|---|
  | plan, grill prep, direction options | strong, high effort | a wrong direction wastes every task |
  | build: `hard`, `ui` with a lead or scene, `refactor` | strong | costly mistakes, taste |
  | build: `normal` | standard | |
  | build: `easy`, `docs` | cheap | mechanical |
  | `review-loop` reviewers | a *different* model from the builder, standard or better | independence beats strength here |
  | `design-review` | strong, good at reading images | judging screenshots |
  | `unslop`, PR body, commit messages | cheap | wording only |
  | `revise` round 1 / round 2+ | the builder's tier / strong | escalate when the first fix failed |

- **Effort and budget per tier.** New variables:
  - `FACTORY_EFFORT_{CHEAP,STANDARD,STRONG}`
  - `FACTORY_BUDGET_{CHEAP,STANDARD,STRONG}_USD`

  Each falls back to the current single values. Pass effort to the agent CLI
  only where it supports it, and expose `$EFFORT` to `FACTORY_AGENT_CMD`,
  as `$MODEL` is today.
- **Steps inside a job.** Skills that start subagents (`review-loop`,
  `design-review`) say which tier to ask for. Where the harness can't pick a
  model per subagent, use a separate CLI call (`claude -p --model …` or
  `$FACTORY_AGENT_CMD`), or say in the PR that it ran on one model.
- **Ledger.** `factory.py` records each run as one JSON line: issue, PR, mode,
  tier, model, effort, cost if known, revisions, changes requested, and final
  outcome (merged, closed, `needs-human`). Keep it in a `factory-ledger` issue
  comment thread or a workflow artifact, never a file on `main`.
  `factory.py digest` sums it by tier. `retro` reads it to change the
  routing table: for example, raise a Type's tier when its first-try success
  rate is low, lower it when cheap runs succeed.
- **Planner calibration.** When the ledger shows a task marked `easy` needed
  two or more revisions, the digest flags it, so the owner (or `retro`) can
  tighten the Difficulty guidance in the `plan` skill.
- **Local dispatch.** `dispatch`'s worker brief turns the tier into the exact
  model, effort and budget, from the same table and variables. It also says
  how to apply them in Claude Code, and generically for any CLI that takes a
  model flag.

## Constraints (the factory's own rules apply)

- Harness- and model-agnostic. Wherever a capability may be missing
  (subagents, image input, per-call model choice), write the fallback into
  the skill.
- Limits: skills ≤ 120 lines with "Use when/before/after/while" descriptions,
  and the `AGENTS.md` factory block ≤ 110 lines. Detail goes into sub-files.
  Rules a tool can check go into `scripts/check.sh` or `test.sh`, not prose.
- Every behaviour change to `factory.py`, `install.sh` or the workflows gets a
  `test.sh` case against the fake `gh`. Each new safety rule needs a test that
  fails when the rule is removed: break the rule, watch it fail, restore it.
- `install.sh --update` must still refresh only what the factory owns. The new
  project-owned files (`PRODUCT.md`) are never overwritten.
- Keep the "Legal and rights review" section in `AGENTS.md`, and follow it.
- Run `unslop` over every commit message, PR and doc. Write commit messages to
  a file and use `git commit -F`.
- Don't add a paid service, a Figma dependency or a new runtime the factory
  doesn't already need. Mockups come from code, screenshots or the user's own
  tools.
- Out of scope: automatic rollback, a monthly spend cap, migrating airmouse.
  Note them as follow-ups if you see the need.

## Decisions for the owner (ask these first with `grill`; recommended answers given)

1. **Where do direction answers live?**
   Recommended: in the plan PR, edited by the owner, so the merged plan is
   the record.
2. **When is the direction gate required?**
   Recommended: a new screen, a new lead, or a new mode. Not for changes
   inside an existing direction.
3. **How many direction options?**
   Recommended: 2 by default, 3 for a landing or hero screen.
4. **Should the unattended planner refuse big ideas without a `grill`?**
   Recommended: yes, unless the Idea form's "direction set" box is ticked.
5. **Default protected paths:** is the list above right? Recommended: yes,
   plus anything in the project's `CODEOWNERS`.
6. **Digest cadence and place?**
   Recommended: daily, one pinned issue updated in place, not a new issue
   each day.
7. **Model defaults per tier for Claude:** cheap = Haiku, standard = Sonnet,
   strong = Opus, at the current versions. Should reviewers use a different
   vendor's model where one is configured?
   Recommended: a different model where available, otherwise a fresh context
   on standard.
8. **Should the ledger live in an issue thread or workflow artifacts?**
   Recommended: an issue thread, so it's readable and needs no storage setup.

## Done means

- W1–W4 each merged through its own PR with `scripts/check.sh` green, and
  `selftest/ui-kit/run.sh` still passing.
- An unattended dry run on a scratch repo shows each of these:
  1. A big idea without a grill is refused.
  2. A plan PR's "Decisions for you" are answered.
  3. A UI task stops at the direction gate.
  4. The fresh-context design review scores the result.
  5. A PR touching `PRODUCT.md` waits for the owner.
  6. A safe PR merges itself.
  7. The digest lists all of it with tiers and spend.
- `README.md` explains the human touchpoints in one table:
  - write and update `PRODUCT.md`
  - grill big ideas
  - answer plan decisions
  - pick visual directions
  - check "(needs you)" items
  - read the digest
  - merge held PRs

  Everything else runs without the owner.
