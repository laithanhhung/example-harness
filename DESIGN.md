<!-- SEED: re-run /fk spec once there's code to capture the actual tokens and components. -->
---
name: HESD Attendance
description: A fast, fraud-resistant digital check-in for the HESD workshop — public-service credibility with consumer-grade craft.
---

# Design System: HESD Attendance

## 1. Overview

**Creative North Star: "The Quiet Quad"**

A campus green rendered with transit-grade precision. The system gathers 100–150
students into a shared, trusted moment — the daily check-in — and it should feel like
standing in a well-kept quad: green, open, calm, unmistakably part of the
institution, and quietly proud. But it moves with the precision of a transit
terminal: you arrive, you're recognized, you're through, in seconds. Pastoral
identity, infrastructural reliability.

The personality is **trustworthy, effortless, and human**. It looks official enough
that students believe the record it keeps is real and final, fast enough that nobody
dreads it, and warm enough that a rejection reads as guidance, not accusation. Deep
pine-and-emerald green carries the brand; an editorial serif lends institutional
credibility to the big moments while a clean sans does all the quiet work of labels,
data, and controls.

This system explicitly rejects four things, in equal measure: the **soulless
grey of generic enterprise SaaS**; the **cluttered bureaucracy of a dated
government / school portal**; the **cartoon brightness of a gamified app** (no
badges, confetti, or streaks on an official record); and the **neon-on-black
glassmorphism of crypto / AI hype**. The target sits between all four — credible and
modern, quiet and quick.

**Key Characteristics:**
- Deep pine / emerald green as the single brand identity color.
- Editorial serif for display and hero; humanist sans for all UI and data.
- Drenched at the emotional peaks (student check-in, landing hero); restrained and
  legible everywhere data lives.
- Status is always carried by text + icon, never color alone.
- Responsive motion: fast state feedback (150–250ms), zero choreography.
- Vietnamese-first, bilingual VI/EN, WCAG 2.1 AA, mobile-web first.

## 2. Colors: The Pine Palette

A single deep-green identity, a disciplined neutral ground, and a functionally
separate status set. Exact values are resolved at implementation; the intent below is
normative.

### Primary
- **Pine / Emerald Green** `[hue resolved at implementation — deep green, OKLCH hue ~150–165]`:
  the brand. Full-bleed on the student check-in screen and the landing hero; the
  primary-action and current-selection color everywhere else. Carried as a deep,
  confident shade — never a bright candy green.

### Neutral
- **Ground & ink** `[to be resolved during implementation]`: near-neutral surfaces
  tinted a hair toward the pine hue (0.005–0.015 chroma), with ink dark enough to
  clear AA on every surface. No warm cream/sand defaults; the warmth lives in the
  green and the type, not in a beige background.

### Status (functional, not brand)
A semantic set kept legible against the green identity:
- **Present** — resolves to the brand pine green itself: being checked in *is* the
  positive brand moment. Always paired with a check icon + label.
- **Late** — amber. Icon + label.
- **Absent** — muted neutral, not red. Absence is a state, not an error.
- **Rejected / error** — red, reserved exclusively for failed check-ins (expired QR,
  out-of-range GPS, duplicate scan). Icon + plain-language reason, always.

### Named Rules
**The Drenched Threshold Rule.** The full pine drench belongs to the high-emotion,
single-task surfaces — the student check-in screen and the landing hero — where one
color owning the viewport creates focus and occasion. Data-dense product surfaces
(teacher console, admin reports, tables) pull back to green-on-neutral so information
stays scannable. Drenching a table is forbidden.

**The Two Greens Rule.** Brand green and "present" green are the same hue *family* but
must never be ambiguous: "present" is always reinforced with a check icon and a text
label so a color-blind user or a projected screen reads it unmistakably. Never let
green alone carry the present/absent distinction.

## 3. Typography

**Display Font:** `[serif to be chosen at implementation]` (editorial serif, with a Georgia / serif fallback)
**Body Font:** `[humanist sans to be chosen at implementation]` (with system-ui sans fallback)

**Character:** A contrast pairing — a credible editorial serif for the institutional
voice (hero, big headings, landing) against a warm, highly legible humanist sans that
does every functional job in the app. The serif supplies gravitas; the sans supplies
clarity. Vietnamese diacritics must render cleanly in both.

### Hierarchy
- **Display** (serif): landing hero and the single big number/state on the student
  check-in moment. Fixed rem sizing in-app; only the landing hero may use a clamp
  (max ≤ 6rem).
- **Headline** (serif or sans, resolved at implementation): page and section titles.
- **Title** (sans): card, panel, and table-group headers.
- **Body** (sans): instructions, descriptions, prose capped at 65–75ch.
- **Label** (sans): buttons, form labels, table headers, status chips. Sentence case,
  not all-caps tracked eyebrows.
- **Mono** (optional, resolved at implementation): may be introduced for codes,
  session IDs, and timestamps if the engineering-precision signal earns it.

### Named Rules
**The Serif-Stays-Out Rule.** The serif is for display and headlines only. Buttons,
labels, table data, and form controls are always the sans. A serif on a data cell or
a button is forbidden — that's the editorial voice leaking into the machine room.

## 4. Elevation

Flat by default with state-driven depth. The motion energy is **Responsive** —
transitions and feedback (150–250ms), no orchestrated entrances — so elevation works
the same way: surfaces sit flat at rest and lift only in response to state (hover,
active, focus, an open dialog). Depth conveys interactivity and layering, never
decoration. No ambient drop-shadows scattered for "polish."

### Named Rules
**The Flat-By-Default Rule.** Surfaces are flat at rest. A shadow is a response to a
state change (hover, focus, elevation into a dialog/sheet), not a resting style. If a
card has a shadow while nothing is happening to it, the shadow is wrong.

## 5. Components

_Omitted in this seed — no components exist yet. The next `/fk spec` run, once there's
code, will extract the real button / input / nav / table / status-chip primitives and
generate the `.fk-skills/design.json` sidecar. Until then, build components consistent
with the rules above: one button vocabulary, one form-control vocabulary, every
interactive element carrying default / hover / focus / active / disabled / loading /
error states._

## 6. Do's and Don'ts

### Do:
- **Do** anchor the brand in deep pine / emerald green; let it own the student
  check-in screen and the landing hero full-bleed.
- **Do** pair the editorial serif (display/hero only) with a humanist sans (all UI).
- **Do** carry every status through icon + text, not color alone — for color-blind
  users and projected classroom screens.
- **Do** keep motion to fast state feedback (150–250ms) with a
  `prefers-reduced-motion` alternative on every transition.
- **Do** write every rejection (expired QR, out-of-range, duplicate scan) as a
  plain-language reason with a next step.
- **Do** design mobile-web first (iOS 15+ Safari, Android 10+ Chrome), one-handed,
  with clear up-front camera/GPS permission guidance.
- **Do** keep Vietnamese as the default and leave room for longer VI strings and
  diacritics without clipping.

### Don't:
- **Don't** drift toward **generic enterprise SaaS** — no Bootstrap-grey dense
  tables or soulless admin sameness.
- **Don't** look like a **dated government / school portal** — no cluttered,
  bureaucratic, form-heavy institutional web.
- **Don't** go **playful / gamified** — no badges, confetti, streaks, or cartoon
  brightness on an official attendance record.
- **Don't** reach for **crypto / AI hype** — no neon-on-black, no decorative
  glassmorphism, no gradient-drenched dark mode.
- **Don't** drench a data table or admin surface in green; the drench is for
  single-task emotional peaks only (Drenched Threshold Rule).
- **Don't** let green alone signal present vs. absent (Two Greens Rule).
- **Don't** put the serif on buttons, labels, or table data (Serif-Stays-Out Rule).
- **Don't** default the body background to cream / sand / beige; warmth comes from
  the green and the type.
- **Don't** use all-caps tracked eyebrows above every section, or numbered
  01/02/03 section scaffolding.
