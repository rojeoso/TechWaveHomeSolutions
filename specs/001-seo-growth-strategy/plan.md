# Implementation Plan: Local SEO & Search Marketing Growth Strategy

**Branch**: `001-seo-growth-strategy` | **Date**: 2026-08-05 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-seo-growth-strategy/spec.md`

## Summary

Grow inbound customer volume for TechWave Home Solutions through local search and social visibility: complete and accurate listings on Google Business Profile and Yelp, a light recurring presence on Facebook/Instagram/Nextdoor, on-site technical SEO (structured data, sitemap, meta tags, fast/accessible mobile pages), a recurring content cadence targeting each of TechWave's distinct service lines, a review-generation/response process, a modest Google-only paid-ads budget, and a monthly measurement cadence tying traffic and leads back to the business. This mirrors the equivalent plan already built for the sibling business, Solid Edge Concrete LLC (`../SolidEdgeConcreteLLC/specs/002-seo-growth-strategy/`), adapted to this repo's actual codebase and content.

This repository can directly implement the **on-site technical SEO** portion (static React/Vite site — structured data, sitemap.xml, robots.txt, content pages, mobile CTA fix, lead-source tracking, and correcting the phone-number conflict identified in `spec.md`). The **off-site operational** portion (claiming/completing GBP, Yelp, and social profiles; requesting and responding to reviews; posting cadence; paid-ads setup) has no code surface and is delivered as a checkable playbook.

Unlike Solid Edge Concrete's site, this repo has two real technical gaps this plan must close rather than just verify: (1) mobile visitors currently cannot reach a call/contact action within 2 taps — there is no persistent call/quote button in the header, only nav links revealed behind the hamburger menu that scroll to the contact form; and (2) the displayed phone number and the `tel:` links disagree, and neither matches the confirmed-correct number.

## Technical Context

**Language/Version**: TypeScript 5.2 / React 18 (existing stack — no change)

**Primary Dependencies**: `@emailjs/browser` (existing, for the contact form). No new npm dependencies are introduced — sitemap/robots/structured data are hand-authored static assets, per Constitution Principle I.

**Storage**: N/A — static site, no database. Lead records flow through the existing EmailJS-based `ContactForm` (`src/types/index.ts`); no new storage is introduced for lead tracking.

**Testing**: No automated test framework exists in this repo today. Validation is manual, via `npm run lint` / `npm run build` plus the scenario checks in `quickstart.md`.

**Target Platform**: Static web hosting serving the built `dist/` output; specific host to be confirmed with the user before any deploy-automation change (Constitution: don't assume a platform from incidental local tooling, e.g. the empty `.wrangler/tmp` directory found in this repo).

**Project Type**: Single static frontend project (existing structure — no backend, no second app).

**Performance/SEO Goals**: Every page indexable within 2 weeks of publish (SC-007); mobile contact reachable within 2 taps (SC-006 — currently NOT met, see Summary; this plan closes that gap); Core Web Vitals within Google's "Good" thresholds.

**Constraints**: No backend/server may be introduced. Off-site channels (GBP, Yelp, Facebook, Instagram, Nextdoor, Google Ads) are operated directly by the business owner, outside this repo. Solid Edge Concrete LLC's site is a separate repository and out of scope for file changes here.

**Scale/Scope**: One static marketing site (8 existing section components) gaining: 1 structured-data component, 2 static SEO files (`robots.txt`, `sitemap.xml`), a header/hero contact-CTA fix, a phone-number correction across `Contact.tsx`/`Footer.tsx`, an incremental content set per service line (FR-006), and lightweight lead-source tagging on the existing contact form — plus the off-site playbook covering 5 external platforms.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | Notes |
|---|---|---|
| I. Shared Framework Parity | PASS | No new libraries, bundler, or state-management tooling introduced. Sitemap/robots are static files; structured data renders via a plain React component, matching the pattern used in Solid Edge Concrete's plan. |
| II. Component-Per-Section Architecture | PASS | New structured-data output is one dedicated component; the header CTA fix extends the existing `Header.tsx` rather than introducing a parallel pattern; any new content (FAQ, service-line pages) follows the existing one-component-per-section layout under `src/components/` + `src/styles/`. |
| III. Mobile-First & Accessible Design | CONDITIONAL — active gap, closed by this plan | Currently fails SC-006 (no 2-tap mobile contact path). Plan includes a task-level fix: add a persistent, accessible call/quote action visible without opening the hamburger menu (mirroring the pattern already proven in Solid Edge Concrete's `Header.tsx`/`Header.css`). |
| IV. Accurate Local Business Content | CONDITIONAL — active gap, closed by this plan | The phone number is currently wrong/inconsistent (`spec.md` Edge Cases, FR-016). This plan corrects it to the confirmed value `(254) 624-2076` everywhere it appears before it's used in any listing or structured data. Services/area content added here uses only the corrected list from `spec.md` FR-012. |
| V. Type Safety & Lint Discipline | CONDITIONAL — build-script gap noted | `package.json`'s `build` script is `vite build` only (no `tsc` step), unlike the sibling Solid Edge Concrete site's `tsc && vite build`. This means type errors could currently reach a production build undetected. Recommended fix (see `research.md` §5): align the script to `tsc && vite build` to actually enforce the constitution's "build MUST succeed without type errors," consistent with Principle I's shared tooling. |

No unjustified violations — both CONDITIONAL rows above are pre-existing gaps this plan explicitly closes, not new violations introduced by it. Complexity Tracking table is omitted.

*Post-Phase 1 re-check*: `data-model.md` and `contracts/` introduce no new dependency, no new project, no backend, and no fabricated business content — the three CONDITIONAL rows resolve to PASS once their listed tasks are implemented (tracked in `/speckit-tasks`), not through any new violation.

## Project Structure

### Documentation (this feature)

```text
specs/001-seo-growth-strategy/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md         # Phase 1 output (/speckit-plan command)
├── quickstart.md         # Phase 1 output (/speckit-plan command)
├── contracts/            # Phase 1 output (/speckit-plan command)
│   ├── structured-data.md
│   ├── sitemap-robots.md
│   ├── google-business-profile.md
│   ├── yelp-business-page.md
│   ├── social-profiles.md
│   └── lead-source-tracking.md
└── tasks.md              # Phase 2 output (/speckit-tasks command — NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
# Existing structure — single static frontend project, extended in place
src/
├── components/
│   ├── Header.tsx     # MODIFIED — add persistent, accessible call/quote CTA for mobile (closes SC-006 gap)
│   ├── Hero.tsx, About.tsx, Services.tsx, Gallery.tsx,
│   │   Reviews.tsx, Contact.tsx, Footer.tsx           # existing; Contact.tsx/Footer.tsx MODIFIED to fix phone number
│   ├── StructuredData.tsx    # NEW — renders LocalBusiness JSON-LD (Principle II)
│   └── Faq.tsx                # NEW — targets FR-006 long-tail content, optional per tasks phase
├── styles/
│   ├── Header.css              # MODIFIED — styles for the new mobile CTA
│   └── Faq.css                 # NEW — matches new Faq.tsx (Principle II co-location)
├── types/
│   └── index.ts                # MODIFIED — add optional `source` field to ContactForm (see data-model.md)
└── App.tsx, main.tsx            # existing — mounts StructuredData once, unchanged otherwise

public/
├── robots.txt            # NEW — crawl directives (FR-004)
├── sitemap.xml            # NEW — hand-authored, updated when pages are added (FR-004)
└── (existing assets unchanged)

package.json               # MODIFIED — build script aligned to `tsc && vite build` (research.md §5)
```

**Structure Decision**: Extend the existing single-project static site in place — no new project, package, or directory root. New SEO surface area (structured data, sitemap, robots.txt, optional FAQ content) is added following the same `components/` + `styles/` + `types/` layout already established. Two pre-existing defects blocking Constitution/spec compliance (mobile CTA reachability, phone-number accuracy) are fixed as part of this plan rather than deferred, since they directly block SC-006 and FR-016. The off-site playbook has no source-code footprint and lives only in this feature's `contracts/` and `quickstart.md`.

## Complexity Tracking

*No violations — table intentionally omitted. The three CONDITIONAL Constitution Check rows are pre-existing gaps this plan closes, not new complexity being introduced.*
