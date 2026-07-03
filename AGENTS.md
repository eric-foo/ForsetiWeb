# AGENTS.md — Forseti web (forsetihq.com holding page)

This file is the project authority for THIS repository. The Orca repository's
overlay, doctrine, and lane rules do not apply here and must not be imported;
where a rule below points into Orca, the pointer is the rule.

## What this repo is

The static holding page for forsetihq.com, commissioned by Orca ADR D8
(`docs/decisions/forseti_company_brand_architecture_v0.md` in the Orca repo).
Plain static files only: no CMS, no backend, no auth, no analytics at holding
stage. The waitlist form posts to a thin, swappable form-provider endpoint —
changing providers must never require more than changing one URL.

## Hard guards

- **Deploy dark only.** Preview URLs are fine; pointing DNS or otherwise making
  anything public is owner-executed, never agent-executed.
- **No agent-executed purchases or account creations.** Owner executes or attends.
- **Copy discipline.** Every outward-facing line must pass the Orca claim-defense
  doctrine (fresh read at
  `orca/product/spines/product_lead/proof_charter/orca_claim_defense_doctrine_v0.md`
  in the Orca repo before drafting): "built to" wording only; nothing may imply
  customers, demand, validation, readiness, or proof; no feed/dashboard
  vocabulary anywhere on this property, including in negation.
- **Copy state: ALL page copy is placeholder** until the owner-run wording round
  closes. The on-page mock note says so and stays until then. Never present a
  placeholder line as approved.
- **Privacy notice must exist as long as the waitlist form exists** (emails are
  personal data). Its wording is owner-approved copy like everything else.
- **Aphrodite separability.** aphrodite.forsetihq.com will be a separate site
  project later. Never entangle its code, assets, or assumptions here.
- **Page structure is minimal by owner instruction** (fold + one below-fold
  section + footer; reserved future slots: about, the standard). Do not add
  sections without owner word.

## Design system — locked identity kit (owner-ratified 2026-07-03)

- Surface: W3 full parchment `#F5EFE3` (artifact blocks — forms, reports — may
  sit pure white on it). Ink `#2A2620` · muted `#655C4E` · hairline `#E5DCC9`.
- Accent: **deep emerald `#0D5C41`** (hover `#0A4A34`) — the only accent; used
  for the rule, CTA fill, links, focus rings, and section labels. Owner-ratified
  2026-07-03, superseding forest `#1F4232` (same-day owner amendment). Wine
  `#6D1A36` is a named reserve for non-text elements only (seal/band/fill —
  never text). Navy was eliminated. Do not reopen the accent without owner word.
- Wordmark: FORSETI in Source Serif 4, weight 500, uppercase, letter-spacing
  0.22em, accompanied by the 1px accent rule. Never bolder than 500, never
  condensed, never on dark surfaces.
- Type: Source Serif 4 (500) for display/headings; Inter 400/500 for text/UI;
  labels 11.5px tracked caps; max two faces; max weight 500; no italics in UI.
- CTA: always filled with the accent, 3px radius, `#FBFAF6` text. No outline
  variant.
- Loudness: measured. Register: grading-house × counsel.

## Working discipline

- Verify before claiming: fresh-read the durable target (file, commit, deploy)
  and report observed facts; never fabricate success.
- Smallest complete intervention: solve the actual request completely with the
  narrowest sufficient scope; no speculative structure or cleanup.
- Preserve real failure visibility; no fake success paths (e.g. a form that
  pretends to submit).
