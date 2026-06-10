# Loop Onboarding Flow — Interactive Prototypes

Two clickable prototypes of Loop's end-to-end customer onboarding flow (Project 4, Flow Spec v0.2). Static HTML, zero build step — every file is self-contained.

| File | Style |
|---|---|
| [`index.html`](index.html) | Landing page — pick a version |
| [`clean-light.html`](clean-light.html) | Clean light format (Mercury-style): white page, centered column, thin Loop-Green progress bar, semantic colors from the Loop brand palette |
| [`calm-tech.html`](calm-tech.html) | Calm-tech format: dark moss glassmorphism over nature photography, Loop Brand Guidelines 2025 colors |

## What's inside

- **All 37 screens** from the flow spec: happy path A1 → I3 plus every exit, soft-warn, and loop node (bot-blocked, can't-support-yet, registry flag, recapture, manual IDV fallback, more-info loop, declined).
- **Decision screens** (B2, C2 outcome, F2, H1) carry dashed "Prototype" strips to choose which branch to walk.
- **Flow map** — press `M` or use the nav button to jump to any node; visited nodes get checkmarks.
- **Deep links** — every node is hash-routed (`#B1`, `#H1`, `#H2x` …).
- Cross-cutting per spec: persistent progress (R17), save & resume cues (R8), EN/FR toggle (R19), `prefers-reduced-motion` support (R20).

## Deploy

It's plain static HTML — GitHub Pages works as-is:

**Settings → Pages → Deploy from a branch → `main` / root.**

The site will be at `https://<user>.github.io/loop-onboarding-demo/`.

## Review companion

The same flow also exists as a wired Figma prototype (37 frames, 55 click interactions) on the **"▶ Clickable Flow (v0.2)"** page of the *Onboarding Redesign* Figma file — use that for inline comments; use these HTML versions for the full interactive feel (animations, choreography, progress bar).
