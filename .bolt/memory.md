# Project memory

## Product intent & audience

- Product: **MinchiHQ** — a business hub app that consolidates business information, helps owners stay connected to their business, understand performance, and get meaningful outcomes.
- Audience: business owners (mobile-first usage is important; responsive behavior explicitly valued).

## Brand personality & voice

- Marketing copy tone: benefit-driven, concise, second-person ("Stay connected to your business…").
- Section pattern: heading + short intro paragraph + numbered steps + CTA buttons.

## Visual design & UX direction

- Landing page with alternating feature sections; each has text content on one side and a product graphic (dashboard mockups, insights graphics) on the other on desktop.
- Product visuals include tablet/phone dashboard mockups, insights graphics, and section graphics: Check Accounts, Explore Insights, Ask Minchi, Document Collection.
- Mobile ordering is a deliberate concern: on mobile, supporting graphics should follow their related text/CTA, not precede them. Established pattern:
  - Hero: dashboard mockup image placed immediately after the intro paragraph, before numbered steps and buttons.
  - Explore Insights section: insights graphic placed after the "Explore MinchiHQ" CTA button.
- Desktop layouts are preserved unchanged when reordering for mobile (image remains on the right side).
- Graphics use entrance animations (e.g., counting balances, fading rows/cards) that loop on a replay cycle (~8s) while on screen; all section graphics should animate consistently.

## Decisions, constraints & rationale

- Framework: **Vite + React**; build and lint verification after changes is the norm.
- Mobile reordering done via responsive classes rather than duplicating content, keeping desktop layout intact.
- Animation replay logic extracted into a shared hook used by Check Accounts, Explore Insights, and Ask Minchi graphics — new graphics should reuse it instead of duplicating replay code.

## Open questions & assumptions

- Assumed all feature sections should follow the same mobile pattern (graphic after CTA/text); not yet confirmed as a global rule.
- No branding guidelines (colors, typography) captured yet — inferred only from current implementation.