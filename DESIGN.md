# DESIGN.md — Yours Clinic

## World
Warm ivory ground (`#F7F1E6`), deep espresso ink (`#241E17`), single committed gold accent (`#C79A46`, `#A97F34` deep). One dark espresso band (`#2B2018`) breaks the page for the closing CTA — the only section that inverts.

## Type
- Display: Cormorant Garamond (serif, italic for emphasis words) — justified by the pinned "Laser and Me" reference direction.
- Body/UI: Manrope.
- Loaded via Google Fonts `<link>` (vanilla HTML/CSS/JS project, no bundler for a `next/font`-style self-host).

## Layout
Asymmetric split hero (55/45), horizontal scroll-snap rail for treatment areas (not a uniform card grid), split image/copy "clinic" section, centered proof block, dark closing CTA band. No eyebrows, no section-number scaffolding except the intentional "01" on the featured Full Body card, no 3-equal-card grid.

## Motion
Single shared ease token `--ease: cubic-bezier(0.16, 1, 0.3, 1)` everywhere. Scroll-reveal via IntersectionObserver (respects `prefers-reduced-motion`), CSS keyframe hero-image entrance (no-JS-safe), staggered treatment-card reveal (50ms/card), all hover effects gated behind `(hover: hover) and (pointer: fine)`.

## Real vs. placeholder data — read before showing this to the client
- **Real**: business name, Nasr City / Cairo location, phone `+20 10 2069 1808`, WhatsApp link built from that number, 4.4-star / 74-review Google rating (from the earlier Maps scrape).
- **Placeholder**: both photos are free-license Pexels stock (`hero-treatment.jpg`, `clinic-interior.jpg`), not real Yours Clinic photos — swap before this goes live. Treatment area list (Face/Underarms/Arms/Legs/Bikini/Full Body) is generic industry-standard categorization, not their real service menu. No pricing is shown anywhere, intentionally, since real prices weren't available — copy invites a WhatsApp message instead of guessing numbers.
- **No fabricated reviews or testimonials** — only the real aggregate rating/count is shown, no invented quotes attributed to named clients.
- **No real backend** — booking buttons link to WhatsApp/tel:, nothing is wired to an actual appointment system.

## Known environment limits during this build
No Node.js or working Python on this machine, so `impeccable`'s scripted direction-roll/decision-page/subagent-reviewer workflow and `media-gen`'s Fal.ai generation script could not run. Design decisions were made by hand-applying the skills' written principles (taste-skill, impeccable's new-work.md/craft-floor.md, improve-animations' AUDIT.md) instead of their tooling.
