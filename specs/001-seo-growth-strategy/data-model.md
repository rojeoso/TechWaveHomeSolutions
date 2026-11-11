# Phase 1 Data Model: Local SEO & Search Marketing Growth Strategy (TechWave Home Solutions)

These are conceptual/content entities (no database — static site, no backend). Each maps to either static content in this repo, a field on the existing `ContactForm` type, or a record the business owner tracks off-site. Mirrors the structure in the sibling Solid Edge Concrete plan's `data-model.md`, adapted to this repo's actual types and facts.

## Business

| Field | Value / Type | Notes |
|---|---|---|
| name | "TechWave Home Solutions" | |
| services | TV mount installation, sound system installation, wireless mesh networks, Lorex security camera systems, home lighting & fixtures, kitchen/bathroom/custom remodel services | Corrected list per `spec.md` FR-012 |
| serviceArea | Central Texas — Temple, Copperas Cove, TX and surrounding areas | No dedicated `ServiceAreaInfo` type exists yet in this repo (unlike Solid Edge Concrete); see Key Entities note below |
| phone | `(254) 624-2076` | Confirmed correct value (spec.md Clarifications); MUST replace both the displayed `+1 (512) 655-3545` and the `tel:+1-555-0123` links |
| websiteRepo | this repository | |

## Search Listing

| Field | Type | Notes |
|---|---|---|
| platform | "Google Business Profile" \| "Yelp Business Page" | FR-001, FR-001a |
| status | "unclaimed" \| "claimed" \| "verified" \| "complete" | starts "unclaimed" per FR-013 |
| napFields | { name, address, phone, hours, categories } | phone MUST be `(254) 624-2076`; must match across all listings/profiles |

## Social Media Profile

| Field | Type | Notes |
|---|---|---|
| platform | "Facebook" \| "Instagram" \| "Nextdoor" | FR-014 |
| status | "unclaimed" \| "claimed" \| "complete" | starts "unclaimed" per FR-013 |
| postCadence | "weekly" (minimum) | FR-015 / SC-008 |

## Website Page

| Field | Type | Notes |
|---|---|---|
| url | string | anchor sections on the current single page (`#services`, `#gallery`, etc.) plus any new content pages from FR-006 |
| serviceLine | "TV/AV" \| "networking" \| "security" \| "lighting" \| "remodeling" | distinct intents per Edge Cases — content must not be interchangeable across lines |
| targetKeyword | Keyword | |
| indexedStatus | "not submitted" \| "submitted" \| "indexed" | SC-007 target: indexed within 2 weeks |

## Review

| Field | Type | Notes |
|---|---|---|
| platform | "Google" \| "Yelp" | FR-007 |
| rating | 1–5 | SC-005 target: average ≥4.5 per platform |
| responseStatus | "unresponded" \| "responded" | SC-009 target: within 2 business days |

## Lead

Maps to the existing `ContactForm` type in `src/types/index.ts`, extended with one new optional field:

```ts
export interface ContactForm {
  name: string;
  email: string;
  phone?: string;
  message: string;
  source?: string; // NEW — populated from UTM params/referrer, see research.md §4
}
```

| Field | Type | Notes |
|---|---|---|
| source | string (optional) | e.g. `"google / organic"`, `"yelp"`, `"facebook"`, `"direct"` |
| channel | derived from `source` | "organic-search" \| "google-ads" \| "yelp" \| "social" \| "direct" \| "unknown" |

## Keyword / Search Term

| Field | Type | Notes |
|---|---|---|
| term | string | e.g., "whole home wifi installer Temple TX", "security camera installation Copperas Cove" |
| serviceLine | see Website Page | |
| intent | "informational" \| "ready-to-hire" | |
| priority | "P1" \| "P2" \| "P3" | mirrors spec user-story priorities |

## Relationships

```text
Business 1──* Search Listing
Business 1──* Social Media Profile
Business 1──* Website Page ──* Keyword
Business 1──* Review
Business 1──* Lead
```

## Note on `ServiceAreaInfo`

Unlike Solid Edge Concrete's repo, this codebase has no existing `ServiceAreaInfo`-equivalent type — service-area facts currently live only as prose in `Reviews.tsx` customer locations and general "Central Texas" copy. If FR-006's location-targeted content pages are implemented, introducing a small typed `ServiceAreaInfo`-style constant (matching the sibling site's pattern, per Constitution Principle I) is recommended at the tasks stage rather than scattering city names as string literals.
