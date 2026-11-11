<!--
Sync Impact Report
==================
Version change: [TEMPLATE] → 1.0.0
Rationale: Initial ratification. Project had only an unfilled template; this is the
first concrete constitution, so MAJOR version 1.0.0 (per template guidance for
initial adoption).

Modified principles: N/A (first fill of template placeholders)
Added sections:
  - Core Principles I-V (Shared Framework Parity, Component-Per-Section Architecture,
    Mobile-First & Accessible Design, Accurate Local Business Content, Type Safety &
    Lint Discipline)
  - Technology & Delivery Constraints (Section 2)
  - Development Workflow (Section 3)
  - Governance

Removed sections: none

Deferred / TODO placeholders: none — all bracketed tokens resolved.

Templates checked for alignment (not modified, per scope guard):
  - .specify/templates/plan-template.md — generic, no principle-specific text to sync
  - .specify/templates/spec-template.md — generic, no principle-specific text to sync
  - .specify/templates/tasks-template.md — generic, no principle-specific text to sync
  - .specify/templates/checklist-template.md — generic, no principle-specific text to sync

Non-governance intents deferred to Next Actions section below.
-->

# TechWaveHomeSolutions.work Constitution

## Core Principles

### I. Shared Framework Parity
This site MUST be built on the same stack and structural conventions already
proven in the sibling business sites `VidanaElectric.com` and
`SolidEdgeConcreteLLC.com`: React 18 + TypeScript, bundled with Vite, using
`@emailjs/browser` for the contact form, and ESLint (`eslint:recommended` +
`@typescript-eslint/recommended` + `react-hooks`) for linting. New patterns
MUST NOT be introduced (state management libraries, alternate bundlers,
server frameworks, CSS-in-JS libraries, etc.) unless a sibling site adopts
them first or the user explicitly approves a deviation.
Rationale: The three sites are maintained as one family of projects. Shared
tooling means fixes, lint rules, and lessons learned on one site transfer
directly to the others without relearning a new stack each time.

### II. Component-Per-Section Architecture
The page MUST be decomposed into one React component per visual section
(Header, Hero, About, Services, Gallery, Reviews, Contact, Footer, etc.),
living under `src/components/`, with matching per-component stylesheets
under `src/styles/` and shared types under `src/types/`. Global theme values
(colors, spacing) MUST be defined once as CSS custom properties and
referenced everywhere else — no hard-coded hex values scattered across
component stylesheets.
Rationale: This mirrors the structure already used by both reference sites,
keeps each section independently reviewable, and makes rebranding (colors,
spacing) a single-file change.

### III. Mobile-First & Accessible Design (NON-NEGOTIABLE)
Every section MUST be designed mobile-first with defined breakpoints for
tablet and desktop, and MUST meet WCAG 2.1 AA basics: semantic HTML
landmarks, accessible names on interactive elements, sufficient color
contrast, and full keyboard navigability. A section that only works at
desktop width, or that relies on a mouse-only interaction with no
keyboard/touch equivalent, is not complete.
Rationale: Prospective home-technology and remodeling customers
overwhelmingly find local contractors from a phone; a broken mobile
experience or an inaccessible contact form directly costs the business
leads.

### IV. Accurate Local Business Content
All business facts rendered on the site — service area (Central Texas,
including Temple and Copperas Cove, TX and named surrounding areas),
services actually offered (TV mount installation, sound system installation,
wireless mesh networks, Lorex security camera systems, home lighting &
fixtures, and kitchen/bathroom/custom remodel services), phone/email
contacts, and any claims of veteran ownership, experience, or credentials —
MUST come from information the user has provided or explicitly confirmed
(currently documented in this repo's `README.md` and existing components).
Content MUST NOT be invented, embellished, or copied from a competitor's
claims (e.g. fabricated years-in-business, awards, or certifications). When
a needed fact is missing or two sources disagree (e.g., a phone number shown
in text differs from its `tel:` link), the gap MUST be flagged to the user
rather than silently guessed or silently "fixed" without confirmation.
Rationale: This is a real, currently-operating local business; incorrect
contact information, a wrong `tel:` link, or fabricated credentials create
real-world lost-lead and trust risk, not just a cosmetic bug.

### V. Type Safety & Lint Discipline
TypeScript strict-mode settings already enabled in `tsconfig.json` MUST stay
enabled. `npm run lint` MUST pass with zero warnings (`--max-warnings 0`)
before any change is considered done. `npm run build` MUST succeed without
type errors.
Rationale: Matches the bar already enforced in `VidanaElectric` and
`SolidEdgeConcreteLLC`; catching type and lint errors before they reach
production is cheaper than debugging a live static site.

## Technology & Delivery Constraints

- **Stack**: React 18, TypeScript 5, Vite 5, `@emailjs/browser` for the
  contact form. No backend server is introduced — this remains a static
  site built to a `dist/` folder.
- **Styling**: Plain CSS3 with CSS custom properties for theming
  (no Tailwind, no CSS-in-JS, no Sass) unless a sibling site migrates first.
- **Assets**: Photos and business facts already present in `Images/`,
  `README.md`, and the existing components are the source of truth; do not
  fabricate or AI-generate photos of "completed work" that wasn't actually
  done by this business.
- **Deployment target**: static hosting serving the built `dist/` output
  (mirrors the sibling sites); confirm the specific host with the user
  before wiring up or changing deploy automation — do not assume a
  particular platform from incidental local tooling artifacts.
- **SEO**: semantic HTML, descriptive `<title>`/meta tags, and the domain
  `TechWaveHomeSolutions.work` used consistently in any canonical/OG tags.

## Development Workflow

- Evolve the app under `src/` following the structure in Principle II
  (`components/`, `styles/`, `types/`, `App.tsx`, `main.tsx`).
- Run `npm run dev` for local iteration, `npm run lint` and `npm run build`
  before treating any feature as complete.
- Feature work in this repo follows the Spec Kit flow: `/speckit-specify` →
  `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`, so that each
  section of the site (Hero, Services, Contact, etc.) is planned before code
  is written.

## Governance

This constitution supersedes ad-hoc conventions for this repository. Any pull
request or generated plan that conflicts with a principle above must either
be brought into compliance or must justify the deviation explicitly in the
plan's Complexity Tracking section before proceeding.

Amendments: propose the change via `/speckit-constitution` with the specific
principle text to add, remove, or reword. Version bumps follow semantic
versioning: MAJOR for removing/redefining a principle, MINOR for adding a
principle or materially expanding guidance, PATCH for wording/clarification
only. On every amendment, update `Last Amended` below and record the change
in a Sync Impact Report comment at the top of this file.

Compliance review: before `/speckit-implement` executes tasks for a given
feature, re-check the feature's plan against these principles; if a task
violates Principle III or V in particular (accessibility, type/lint
discipline), it must be fixed, not merged with a known violation.

**Version**: 1.0.0 | **Ratified**: 2026-08-05 | **Last Amended**: 2026-08-05
