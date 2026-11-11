# Contract: LocalBusiness Structured Data

**Consumed by**: Search engine crawlers (Google, Bing) via `application/ld+json`.
**Produced by**: `src/components/StructuredData.tsx`, mounted once in `App.tsx`.

## Required fields (schema.org/LocalBusiness, subtype HomeAndConstructionBusiness)

| Field | Source of truth | Example |
|---|---|---|
| `@type` | fixed | `"HomeAndConstructionBusiness"` |
| `name` | Business.name | `"TechWave Home Solutions"` |
| `description` | corrected service list, spec.md FR-012 | veteran-owned home technology & remodeling business... |
| `areaServed` | spec.md service area | Temple, Copperas Cove, TX and surrounding Central Texas |
| `telephone` | **corrected** value | `+1-254-624-2076` — NOT the current `+1 (512) 655-3545` text or `+1-555-0123` link |
| `url` | deployed site URL | `https://techwavehomesolutions.work` |
| `image` | existing logo asset (absolute URL) | |

## Rules

- MUST NOT include fields not confirmed by the business (Constitution Principle IV) — no fabricated `aggregateRating`, `priceRange`, or founding date beyond the confirmed "40+ years combined experience" framing already used in `About.tsx`.
- MUST use the corrected phone number — this is the first place the wrong number could leak into a search-facing surface if not fixed first (see `spec.md` FR-016).
- MUST validate with Google's Rich Results Test with zero errors before being considered done (see `quickstart.md`).
