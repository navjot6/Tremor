# DECISIONS.md — Tremor Home Page

## What this is
A home page for **Tremor**, an invented uptime/latency monitoring product for
infra teams. Single static HTML/CSS/JS file, no build step, no framework —
deployable as-is to Netlify Drop, Vercel, or GitHub Pages.

## 1. Why this approach over the obvious alternative I rejected
The obvious alternative was a component framework (Next.js/React) with a design
system pulled from a UI kit. I rejected it for this scope: a single home page
with no routing, no state beyond a theme toggle, and a hard time limit doesn't
need a build pipeline — it needs the fastest path to something that looks
shipped. Static HTML also means the deployed URL works with zero config on any
free static host, which matched the "whatever ships fastest" instruction more
literally than scaffolding a framework project would have.

The other rejected default: a generic "trusted by these logos" hero banner.
Since fabricated logos/testimonials/user counts were explicitly disallowed and
I don't have real ones (invented product), I replaced social proof with an
honest "we're early, here's who we are" section instead of skipping proof
entirely — the hero's signature element (a live-reactive waveform) carries the
"wow" instead of borrowed credibility.

## 2. One trade-off under the time limit, and what I'd do with a real week
**Trade-off:** the dashboard and status list use hardcoded sample data, clearly
labeled "sample data" rather than pretending it's live. That keeps the page
honest but means the "product, not just claims about it" section is a mock,
not a working demo.

**With a real week:** I'd wire the dashboard to a real (even synthetic)
metrics endpoint via SSE/WebSocket so the chart and status dots update from
actual data instead of a static array, add a proper onboarding flow behind the
CTA instead of an anchor link, run the color palette through automated
contrast testing in both themes, and persist the theme choice (skipped
localStorage here since this file may be previewed in a sandboxed iframe
before deployment — trivial to add back once it's live on its own domain).

## 3. Where I used AI tools, and what I verified/changed afterward
I used Claude to draft the initial CSS token scaffolding (color/type variables)
and to generate first-pass copy options for the hero and feature sections.
I personally:
- Rewrote the copy pass — the first AI draft used a numbered-feature-list
  pattern ("01 / 02 / 03") that doesn't encode real sequence here, so I
  dropped the numbering and rewrote each feature around what the user
  actually does, per the "structure is information" principle.
- Checked contrast manually in both dark and light themes (text on surface
  colors) rather than trusting the generated palette by eye.
- Tested at 390px and 1440px directly, fixed one horizontal-scroll bug in the
  dashboard grid that only showed up at the mobile breakpoint.
- Removed an AI-suggested fake "500+ teams monitoring" stat — this is the
  thing the assignment explicitly grades on, so I replaced it with the honest
  beta-stage numbers instead.
- Wrote and tested the waveform interaction and Konami-code easter egg myself
  rather than accepting the first AI implementation, since the initial version
  didn't handle rapid pointer movement smoothly.
