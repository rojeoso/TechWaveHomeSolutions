# Phase 0 Research: Local SEO & Search Marketing Growth Strategy (TechWave Home Solutions)

## 1. How should structured data (LocalBusiness schema) be added to the site?

- **Decision**: A single dedicated `src/components/StructuredData.tsx` component that renders one `<script type="application/ld+json">` tag with a `LocalBusiness` (subtype: `HomeAndConstructionBusiness`) object, mounted once in `App.tsx`. Content sourced from the corrected facts in `spec.md` (services, area, and the confirmed phone number `(254) 624-2076`).
- **Rationale**: Same approach adopted in the sibling Solid Edge Concrete plan — one typed, reviewable source of truth (Constitution Principle II), zero new dependencies (Principle I).
- **Alternatives considered**: Hand-writing the `<script>` tag in `index.html` — rejected, same reasoning as the sibling plan: keeps structured data out of the componentized source of truth and easy to let drift.

## 2. How should `sitemap.xml` and `robots.txt` be produced and kept current?

- **Decision**: Hand-authored static files in `public/`, updated manually as content is added — same decision as the sibling plan, same rationale (single-page anchor-nav site, no route generator, avoids a new dependency for infrequent manual edits).
- **Alternatives considered**: A sitemap-generator plugin — rejected as premature until content (FR-006) grows past a handful of distinct pages.

## 3. How is "two-tap mobile contact" (FR-005 / SC-006) achieved, given it currently fails?

- **Decision**: Add a persistent call/quote action to `Header.tsx`'s mobile view (visible without opening the hamburger), mirroring the pattern already proven in Solid Edge Concrete's `Header.tsx`: a `tel:` link and a "Free Quote" anchor link rendered directly in the header bar (not only inside the collapsible nav), styled via `Header.css`.
- **Rationale**: Currently, TechWave's `Header.tsx` only exposes navigation links (including "Contact") behind the hamburger menu, and `Hero.tsx`'s CTAs scroll to the contact form rather than offering a direct `tel:` link. Neither path lets a mobile visitor reach a call action in 2 taps. Reusing the sibling site's already-validated pattern satisfies Constitution Principle I (shared conventions) at the same time as fixing the gap.
- **Alternatives considered**: A floating action button (FAB) fixed to the viewport — would also satisfy the 2-tap bar, but introduces a new UI pattern not used by either sibling site; rejected in favor of the already-proven header-bar approach unless the user prefers a FAB.

## 4. How is a lead's search-channel source captured without a backend?

- **Decision**: Extend `ContactForm` (`src/types/index.ts`) with an optional `source` field, populated client-side from `utm_source`/`utm_medium` query params or `document.referrer`'s host, included in the existing EmailJS submission payload. Same approach as the sibling plan.
- **Rationale**: Satisfies FR-008 with no new backend/storage, using the existing submission pipeline.
- **Alternatives considered**: A server-side logging endpoint — rejected, conflicts with the Constitution's no-backend constraint.

## 5. Should the `build` script be changed to run a type-check?

- **Decision**: Yes — change `package.json`'s `"build"` script from `"vite build"` to `"tsc && vite build"`, matching Solid Edge Concrete's script exactly.
- **Rationale**: Constitution Principle V states `npm run build` MUST succeed without type errors, and Principle I requires shared tooling parity with the sibling sites. Today, `vite build` alone (esbuild, transpile-only) can produce a working bundle even with type errors present, silently violating both principles. This is a one-line fix that brings an already-adopted rule into actual effect — not new scope, but closing a gap between the constitution and the existing config.
- **Alternatives considered**: Leave as-is and rely on `npm run lint`/editor type-checking only — rejected, since `lint` (ESLint + `@typescript-eslint`) does not perform full type-checking of the kind `tsc` does, and this would leave the constitution's own build gate unenforced.

## 6. How does this plan relate to Solid Edge Concrete LLC's plan?

- **Decision**: This plan is independently scoped to this repository only (per FR-009 and this repo's own Constitution). Shared strategic decisions (Google-only paid ads, Yelp+Google listings, Facebook/Instagram/Nextdoor with light posting cadence, starting-from-zero baseline) were carried over from the joint clarification session recorded in both specs, but all code-level decisions here (component names, the CTA fix, the build-script fix) are local to this repo's actual files.
- **Rationale**: Matches the sibling plan's own stated approach (`../SolidEdgeConcreteLLC/specs/002-seo-growth-strategy/research.md` §5) — no cross-repository task generation, each site's plan stands on its own.

## Outstanding NEEDS CLARIFICATION

None — all Technical Context unknowns above are resolved.
