# Product

## Register

product

> Primary surface is the product (teacher session console, student check-in, admin
> reporting). A secondary **brand** surface — a public landing/intro page for the
> school — is in scope; treat that one page in the brand register when it's built,
> but the system default is product.

## Users

**Students / attendees (100–150 per session)** — the highest-volume users. Each
session they open the system in their phone browser (no native app), scan a QR code
that rotates every 30 seconds, and pass a GPS + identity check to be marked present.
They also view their own attendance history. Context: seated in a classroom, under
time pressure (a ~10-minute check-in window, a 30-second token lifetime), often
slightly anxious about being wrongly marked absent, on a small screen, one-handed,
needing to grant camera and location permissions.

**Teachers / facilitators** — the primary power users. They create and open a
session, project the rotating QR to the room, watch check-ins arrive in real time,
correct exceptions by hand, and export per-class/per-subject attendance. Context:
at the front of a live class, splitting attention between teaching and running the
session; need zero-training, glanceable operation.

**Training department (admin / Phòng Đào Tạo)** — system-wide administration.
Configure attendance policy (absence thresholds and handling), manage teacher and
student accounts, and export attendance data into existing academic systems (CSV).
Context: back office, periodic, audit-minded.

**IT department (Phòng CNTT)** — runs the infrastructure (uptime, scaling, school
IT integration). Not a direct user of the attendance flows; intervenes on incidents
and upgrades.

## Product Purpose

A digital attendance system for the **Harness Engineering for Software Development
(HESD)** workshop, replacing manual roll-call for 100–150 students per recurring
session. Manual check-in today costs 15–30 minutes of class time and has no identity
verification, which lets students check in for each other and corrupts the
attendance record.

The system replaces that with a fast, fraud-resistant digital check-in. Its core
mechanism layers four defenses so proxy check-in and location spoofing become
impractical without punishing honest students: a **QR code that rotates every 30
seconds**, **GPS proximity** to the room, **one-time-use tokens** per account, and
**account authentication** (one successful check-in per student per session).

Success looks like: full-room check-in in **under 5 minutes**, **≥99%** check-in
accuracy, **zero downtime** during a live session, and attendance reports out within
**10 minutes** of a session ending — with a manual-check-in fallback so no honest
student is ever stranded by a dead battery, denied permission, or weak signal.

## Brand Personality

**Trustworthy. Effortless. Human.**

This is a system of record for a school, so it must read as legitimate, secure
infrastructure — not a hacked-together side tool. But it lives inside live, rushed
moments, so it must also be the fastest, calmest thing in the room. The four traits
the team chose reinforce one identity rather than compete:

- **Trustworthy & institutional** — looks official and credible; users believe the
  attendance it records is real and final.
- **Fast & frictionless** — the fastest path is the default path; scan and go.
- **Calm & confident** — never makes anyone panic when the QR rotates or a check
  runs; status is always legible.
- **Friendly & student-first** — speaks to students as people, not records;
  rejections read as guidance, not accusations.

Voice: plain, direct, reassuring. Vietnamese-first, bilingual VI/EN. No jargon, no
hype, no scolding. Warmth comes from clarity and tone, never from ornament.

## Anti-references

Avoid all four of these, in equal measure:

- **Generic enterprise SaaS** — Bootstrap-grey dense tables, corporate-dashboard
  sameness, a soulless admin panel.
- **Dated government / school portal** — cluttered, bureaucratic, form-heavy,
  early-2010s institutional web.
- **Playful gamified app** — bright cartoon UI, badges, confetti, streaks; too
  unserious for an official record.
- **Crypto / AI hype** — neon-on-black, decorative glassmorphism, gradient-drenched
  dark mode; the wrong trust signal for a school.

The negative space is deliberate: not corporate, not bureaucratic, not toy-like, not
hype. The target sits between them — credible and modern, quiet and quick.

## Design Principles

1. **Speed is a trust signal.** Every check-in interaction is designed around the
   30-second token window; the fastest path is the default path. Latency, extra taps,
   or ambiguity read as the system failing, not as polish.
2. **Make fairness visible.** The anti-fraud machinery (GPS, rotating one-time
   tokens, one-scan-per-account) should feel like it protects honest students, not
   like it suspects them. Every rejection is explained in human terms and offers a
   next step.
3. **Status over decoration.** At every moment — student mid-scan, teacher mid-class,
   admin mid-audit — the user must know exactly what state they're in. The interface
   earns trust by being unambiguous, not by being flashy.
4. **Respect the room.** Students are rushed, on small screens, one-handed; teachers
   are presenting to a class. Design for one-handed mobile, a QR that's glanceable
   when projected, and operation that needs no training.
5. **Quietly institutional.** This is a record of truth. It should feel official and
   secure without feeling cold or bureaucratic; restraint is the brand, warmth is the
   tone.

## Accessibility & Inclusion

- **WCAG 2.1 AA** across all surfaces: AA contrast for text and UI, full keyboard
  operability, screen-reader labelling, visible focus.
- **Bilingual Vietnamese / English** from day one; Vietnamese is the default. Build
  for i18n: dynamic text length (Vietnamese diacritics and longer strings must not
  clip or overflow), no text baked into images.
- **Cross-platform mobile web** is the primary channel — iOS 15+ Safari and
  Android 10+ Chrome. Camera and GPS permission flows need clear up-front guidance
  and graceful denied/unavailable states that route to the teacher manual-check-in
  fallback. No native-only APIs.
- **Status is never carried by color alone.** Present / late / absent / rejected must
  also read through text and icon for color-blind users and projected screens.
- **Reduced motion** is honored everywhere (`prefers-reduced-motion`); the rotating
  QR and any live updates must remain legible and non-distracting.
- **Data consent (NĐ 13/2023).** Consent for location is surfaced clearly before
  collection; GPS use is minimized and not persisted beyond verification.
