# Quickstart: Validating the SEO & Search Marketing Growth Strategy (TechWave Home Solutions)

See `data-model.md` for entities and `contracts/` for field-level requirements referenced below.

## Prerequisites

- `npm install` already run in this repo.
- Access to: Google Business Profile Manager, Yelp for Business, Facebook/Instagram/Nextdoor business accounts, Google Search Console.

## Part A — On-site (this repo)

1. **Phone number fix** (spec.md FR-016)
   - Confirm `Contact.tsx` and `Footer.tsx` both display `(254) 624-2076` and both `tel:` links point to `tel:+12546242076`.

2. **Mobile two-tap contact fix** (SC-006, research.md §3)
   - In a mobile viewport (≤ the breakpoint where `header__nav` switches to the mobile toggle), from the homepage: confirm a call/quote action is visible in the header bar itself (not only inside the hamburger menu), and tapping it fires a `tel:` link or scrolls to `#contact` in at most 2 taps total.

3. **Structured data** (`contracts/structured-data.md`)
   - `npm run dev`, view page source, confirm one `<script type="application/ld+json">` with `LocalBusiness`/`HomeAndConstructionBusiness` data and the corrected phone number.
   - Paste the deployed URL into Google's Rich Results Test → expect 0 errors.

4. **Sitemap & robots** (`contracts/sitemap-robots.md`)
   - After `npm run build`, confirm `dist/robots.txt` and `dist/sitemap.xml` exist.
   - Once deployed, `curl -I https://techwavehomesolutions.work/sitemap.xml` → expect `200`.
   - Submit in Search Console → expect status "Success".

5. **Lead source tracking** (`contracts/lead-source-tracking.md`)
   - Visit `/?utm_source=google&utm_medium=organic#contact`, submit the form with test data, confirm the received email includes `source: google / organic`.
   - Visit with no query params, submit again, confirm `source: direct`.

6. **Build/lint gates** (Constitution Principle V, research.md §5)
   - `npm run lint` → 0 warnings.
   - `npm run build` (now `tsc && vite build`) → succeeds with no type errors.

## Part B — Off-site playbook

Run through each contract's **Acceptance check** as a checklist:

1. `contracts/google-business-profile.md` — profile "Verified", all required fields complete (phone `(254) 624-2076`), ≥10 real photos.
2. `contracts/yelp-business-page.md` — page "Claimed", all required fields complete, NAP matches Google.
3. `contracts/social-profiles.md` — Facebook, Instagram, and Nextdoor all "complete", NAP matches, 4 consecutive weeks of posts with no gaps.
4. Review cadence — every review across Google/Yelp responded to within 2 business days (SC-009); average rating ≥4.5 on both (SC-005).
5. Monthly review meeting (FR-010) — keyword rankings, organic traffic, and lead volume/source reviewed against `spec.md` Success Criteria.

## Expected end state after 6 months

- SC-001–SC-004: map-pack presence, organic traffic growth, first-page keyword rankings, and lead growth all trending per `spec.md` targets.
- SC-005/SC-009: reviews ≥4.5 average on Google and Yelp, all responded to within 2 business days.
- SC-006/SC-007: mobile contact reachable in 2 taps (fixed by this plan); new content pages indexed within 2 weeks.
- SC-008: sustained weekly social posting across Facebook, Instagram, Nextdoor.

## Relationship to Solid Edge Concrete LLC's plan

This plan and its sibling (`../SolidEdgeConcreteLLC/specs/002-seo-growth-strategy/`) share the same overall strategy and off-site contract shapes, but are implemented and validated independently — each repo's Part A applies only to that repo's own site.
