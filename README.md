# Loop Onboarding — Interactive Prototype

A clickable prototype of Loop's end-to-end business-account onboarding flow (Project 4). One self-contained static HTML file, zero build step.

**Live:** https://rebeccasunloop.github.io/loop-onboarding-demo/

| File | What it is |
|---|---|
| [`index.html`](index.html) | The current onboarding prototype (V3.7) |
| [`zxcvbn.js`](zxcvbn.js) | Password-strength library used by the sign-up screen |

## What's inside

- The full flow: eligibility screening → application (business details, related contacts, expected activity, documents, review) → submission → waiting room → approval and account setup, including edge cases and gate screens.
- **Entity-type aware** — a trust is asked for trustees, settlors and beneficiaries; a sole proprietorship for its proprietor. The 25% ownership questions only appear where shares exist, and identity verification follows authority over the account rather than job title.
- **Registry confirmation** — the record found in the registry is shown in full and confirmed field by field; disagreeing with a field keeps both values and flags the difference for review.
- **Ownership chains** — a company owning a company is traced through to the individuals behind it, with the effective percentage calculated down the chain.
- **Hash-routed** — screens are addressable via the URL hash (e.g. `#B2`).
- **Bilingual** — EN/FR toggle.
- **Motion** — directional page transitions, an animated screening progress bar, animated dropdowns, and smooth in-page navigation; all respect `prefers-reduced-motion`.

## Deploy

Plain static HTML — GitHub Pages serves it as-is from **`main` / root**. A `.nojekyll` file keeps Pages from processing the site.

## Source

This is a deployed snapshot. The working prototype is maintained at
`~/loop/projects/Project #4 - Onboarding/Prototype/` (private repo `rebeccasunloop/loop-onboarding-prototype`).
