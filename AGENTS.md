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
- CTA: always filled with the CTA color, 3px radius, `#FBFAF6` text. No
  outline variant.
- Loudness: measured. Register: grading-house × counsel.

## Working discipline

- Verify before claiming: fresh-read the durable target (file, commit, deploy)
  and report observed facts; never fabricate success.
- Smallest complete intervention: solve the actual request completely with the
  narrowest sufficient scope; no speculative structure or cleanup.
- Preserve real failure visibility; no fake success paths (e.g. a form that
  pretends to submit).
