# Project memory

## Product intent & audience

- wiscoinspections.com is a referral/connecting service for Wisconsin homeowners, not a direct service provider. Site copy must never imply the company performs inspections or employs contractors ("we", "our team" phrasing is disallowed).
- Audience: Wisconsin homeowners seeking local contractors.

## Brand personality & voice

- Compliance-sensitive: no star-rating, review-count, or similar rating claims anywhere (UI, code, or metadata), since the site doesn't perform the work.
- Referral-service framing throughout, including meta description.

## Visual design & UX direction

- Vite + React stack (per framework), Tailwind classes, lucide-react icons, `@/` path alias.
- Testimonials section retains customer quotes but without star icons or numeric ratings; CTA reads "Read More Reviews on Google."
- Site-wide footer on every page discloses: free connection service; contractors are independent; no warranty/guarantee of work; homeowner must verify license/insurance; people in photos/videos are actors/models.

## Decisions, constraints & rationale

- Removed all rating/review-count claims (4.9, 87 Google Reviews, star rows, per-reviewer counts, "Read All 87 Reviews" button) from header, homepage, About page, and data — required before the site could be relisted/approved.
- Referral-service footer (five points) already live site-wide; preserved as-is.
- Both fixes verified live (reviewer check at 2:07 AM CT confirmed page text, footer, and meta description).
- Final sweep completed: no rating figures, star rows, or review-count claims remain in pages, code, or initial-load document. Structured data on each page contains only business name, phone, address, and map links — no rating markup for search engines. Remaining "review" wording is ordinary text (quotes without numbers/stars, phrases like "review the findings"), which is compliant.
- Site is considered ready for approval; no further changes planned.

## Open questions & assumptions

- None currently — both reviewer-requested fixes are live and the final sweep found nothing outstanding.
- On any future SEO work, keep verifying no rating/review schema is reintroduced.