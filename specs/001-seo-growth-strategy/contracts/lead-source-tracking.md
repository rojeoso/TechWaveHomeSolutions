# Contract: Lead Source Tracking

**Type**: On-site code contract — FR-008.
**Produced by**: Extension to `src/types/index.ts` (`ContactForm.source`) and the existing `Contact.tsx` submission flow.

## Behavior

1. On page load, `Contact.tsx` reads `utm_source`/`utm_medium` query params if present, else falls back to `document.referrer`'s host (e.g., `google.com`, `yelp.com`, `facebook.com`), else `"direct"`.
2. That value is stored as `ContactForm.source` and included in the existing EmailJS submission payload — no new network call, no backend.
3. Monthly (FR-010), the business owner tallies `source` values from received emails against Search Console/GBP insights/Yelp lead metrics to approximate SC-004.

## Non-goals

- No dashboard or automated report is built — this is a data-capture contract only.

## Acceptance check

- Submitting the contact form with `?utm_source=google&utm_medium=organic` in the URL results in an email containing `source: google / organic`.
- Submitting with no query params and no referrer results in `source: direct`.
