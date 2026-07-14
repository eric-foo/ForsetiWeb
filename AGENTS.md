# AGENTS.md — Forseti web (forsetihq.com holding page)

This file is the project authority for THIS repository. The Forseti repository's
overlay, doctrine, and lane rules do not apply here and must not be imported;
where a rule below points into Forseti, the pointer is the rule.

## What this repo is

The static holding page for forsetihq.com, commissioned by Forseti ADR D8
(`docs/decisions/forseti_company_brand_architecture_v0.md` in the Forseti repo).
Plain static files only: no CMS, no backend, no auth, no analytics at holding
stage. The waitlist form posts to a thin, swappable form-provider endpoint —
changing providers must never require more than changing one URL.

## Hard guards

- **Deploy dark only.** Preview URLs are fine; pointing DNS or otherwise making
  anything public is owner-executed, never agent-executed.
- **No agent-executed purchases or account creations.** Owner executes or attends.
- **Copy state: ALL page copy is placeholder** until the owner-run wording round
  closes. The on-page mock note says so and stays until then. Never present a
  placeholder line as approved.
- **Privacy notice must exist as long as the waitlist form exists** (emails are
  personal data). Its wording is owner-approved copy like everything else.

## Design system — locked identity kit (owner-ratified 2026-07-08)

Three-color system: black for reading text, blue for the accent/wayfinding
layer, burgundy for the single call to action. Do not reopen any of the three
without owner word.

- Ink `#2A2620` (headlines, body) · muted `#655C4E` (support text, captions —
  always solid, never at reduced opacity) · hairline `#E5E2D8` (decorative
  rules only).
- Form controls: border `#8F887B` (3.5:1 on white — the hairline fails WCAG
  1.4.11 as a sole input boundary); placeholder text uses muted.
- Accent: **deep navy `#123047`** (hover `#0D2436`) — used for the wordmark,
  the rule, text links (nav, footer, "about the standard"), focus rings, and
  section labels. Owner-ratified 2026-07-08, superseding deep emerald
  `#0D5C41` (owner-ratified 2026-07-03, which itself superseded forest
  `#1F4232`).
- CTA fill: **wine `#6D1A36`** (hover `#57142B`) — reserved for the single
  filled CTA button only, never for text. This is the one non-accent color on
  the page; it must not spread to links, labels, or the wordmark.
- Wordmark: FORSETI in Source Serif 4, weight 500, uppercase, letter-spacing
  0.22em, accent-colored, accompanied by the 1px accent rule. Never bolder
  than 500, never condensed, never on dark surfaces.
- Type: Source Serif 4 (500) for display/headings; Inter 400/500 for text/UI;
  labels 11.5px tracked caps; max two faces; max weight 500; no italics in UI.
- Optical size (owner-ratified 2026-07-15): the hosted Source Serif 4 woff2 is
  the variable cut with the full opsz axis (8–60). h1 pins the display grade
  (`font-variation-settings:'opsz' 60`); wordmarks stay at auto text grade —
  display grade reads too thin at 19px/13px (owner call).
- Spacing (owner-ratified 2026-07-15): ten-token scale `--sp-1`..`--sp-10` =
  4/8/12/16/24/32/48/64/96/128px. All spacing snaps to the scale — no ad-hoc
  values. Fold bottom breathing is `--sp-10` (128px).
- CTA: always filled with the CTA color, 3px radius, `#FBFAF6` text. No
  outline variant.
- Loudness: measured. Register: grading-house × counsel.

## Behavior kernel

### 1. Authority separation

ForsetiWeb owns repository edits, validation, deployment discipline, public
hygiene, and the site-specific design constraints in this file. The main
Forseti repository owns company architecture, public-claim limits,
positioning, and owner-ratified brand decisions. Its rules apply here only
through an explicit pointer; never copy its overlay or doctrine into this
repository.

Mechanical site work does not require loading the main-repository overlay.
Before changing copy, positioning, claim strength, approval state, or brand,
fresh-read the applicable controlling source in `eric-foo/forseti`. Locate a
configured checkout through the active workspace or project roots; if none is
available, read the repository's current default branch on GitHub. Do not
assume a sibling-directory name. Within that repository, use
`docs/decisions/forseti_company_brand_architecture_v0.md` for architecture and
brand decisions, and
`forseti/product/spines/product_lead/proof_charter/forseti_claim_defense_doctrine_v0.md`
for outward-facing claims. If a required source is missing or conflicts with
this repository's authority, stop and surface the conflict.

### 2. Problem integrity

Before planning or expanding non-trivial work, bind the requested outcome and
its success condition. Context may raise the verification bar, but may not
silently broaden the task: a CTA repair is not a redesign, a form repair is
not provider replacement, and mobile cleanup is not framework authorization.
Stop when the bound outcome is satisfied.

Propose a standing abstraction, automation, framework, or maintenance surface
only when the requested outcome would otherwise remain false or materially
fragile. State that necessity explicitly.

### 3. Act-default on reversible work

Use defensible defaults and proceed on reversible HTML, CSS, accessibility,
link, metadata, and diagnostic work; do not repeatedly ask permission. Owner
confirmation is required for:

- changes to the locked identity kit;
- public-copy approval or material claim strengthening;
- provider or account changes;
- paid services, analytics, tracking, a CMS, backend, or authentication;
- DNS, launch, public promotion, or any change to the dark posture; and
- destructive Git or irreversible external actions.

A tool permission prompt does not substitute for owner approval when no
established guard governs the outward-facing action.

### 4. Traceable, smallest-complete scope

Every changed line must trace to the requested outcome or necessary
verification. Solve that outcome completely with the narrowest sufficient
scope: do not under-fix a coherent repair into fragile micro-slices, and do
not inflate it with speculative structure, opportunistic cleanup, or unrelated
reformatting. Inspect dirty state, preserve unrelated work, review the final
diff for unexplained changes, and surface adjacent improvements separately.

Preserve real failure visibility; never create a fake success path, including
a form that appears to submit when it did not.

### 5. Low-lock-in decisions

Prefer reversible, contained choices that fail loudly and locally. Plain
static HTML/CSS and self-hosted assets remain the default. Do not add a
framework, dependency, package manager, build system, CMS, backend, auth,
analytics, shared multi-site runtime, or automation without a present
requirement. Do not scaffold Aphrodite.

When higher lock-in is necessary, state what the current outcome cannot
achieve without it and surface the tradeoff before proceeding.

### 6. Verification contract

Verify in proportion to the change and report pass, fail, blocked, and not-run
checks honestly. Fresh-read every durable target before making a lifecycle or
completion claim; report observed facts only.

For instruction-only changes, verify that only the authorized file changed,
`git diff --check` passes, the complete diff was reviewed, the durable file was
fresh-read, and all eight behavior areas remain present without contradicting
the hard guards or design locks.

For site-source changes, serve the site locally; confirm expected assets load;
inspect representative desktop and mobile views; check keyboard use, focus,
and obvious accessibility issues; verify honest form behavior; and confirm the
privacy notice remains reachable whenever personal data is collected.

For deployment claims, fresh-read the deployed URL and verify expected content
and assets, dark headers and robots posture, and representative
non-publishable paths. Claim deployment isolation only after fresh negative
checks confirm those paths are unavailable.

### 7. Isolation and lifecycle discipline

Use a branch for solo work from a clean base, a worktree for concurrent work
or a dirty base, and no isolation ceremony for read-only work. Keep change sets
focused. Agents do not push directly to `main`; use a PR and Pages preview when
available. Production landing, DNS, launch, accounts, purchases, and public
promotion remain owner-controlled.

Fresh-read every claimed commit, push, PR, merge, or deployment. Apply these
behaviors directly; do not import Forseti's hook or protected-action
implementation.

### 8. Public-repository hygiene

Treat every tracked file as permanently public. Never track credentials,
tokens, keys, account secrets, customer or waitlist data, private
correspondence, owner deliberations, local handoff packets, copied internal
Forseti documents, logs/screenshots/fixtures containing personal data, or
unintended machine-local or environment details. A form endpoint may appear in
HTML only when intentionally public; credentials may never appear there.

Before any lifecycle action, scan the diff for accidental private context.
Preserve ignore coverage for `*.local.md`. `robots.txt` and `noindex` control
indexing; they are not privacy or access controls.
