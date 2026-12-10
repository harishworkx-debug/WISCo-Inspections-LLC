# Project memory

## Product intent & audience

- wiscoinspections.com is a referral/connecting service for Wisconsin homeowners, not a direct service provider. Site copy must never imply the company performs inspections or employs contractors ("we", "our team" phrasing is disallowed).
- Audience: Wisconsin homeowners seeking local contractors.

## Brand personality & voice

- Compliance-sensitive: no star-rating, review-count, or similar rating claims anywhere (UI or code), since the site doesn't perform the work.
- Referral-service framing throughout, including meta description.

## Visual design & UX direction

- Vite + React stack (per framework), Tailwind classes, lucide-react icons, `@/` path alias.
- Testimonials section retains customer quotes but without star icons or numeric ratings; CTA reads "Read More Reviews on Google."
- Site-wide footer on every page discloses: free connection service; contractors are independent; no warranty/guarantee of work; homeowner must verify license/insurance; people in photos/videos are actors/models.

## Decisions, constraints & rationale

- Removed all rating/review-count claims (4.9, 87 Google Reviews, star rows, per-reviewer counts, "Read All 87 Reviews" button) from header, homepage, About page, and data — required before the site can be relisted/approved.
- Referral-service footer (five points) already live site-wide; preserved as-is.
- Build verified passing after removals.

## Open questions & assumptions

- Awaiting re-review of the live site to confirm both fixes satisfy the reviewer.
- Assumed no structured data / schema rating markup remains — worth a final check on any SEO snippets.