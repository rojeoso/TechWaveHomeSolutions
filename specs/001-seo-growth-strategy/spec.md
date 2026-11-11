# Feature Specification: Local SEO & Search Marketing Growth Strategy

**Feature Branch**: `001-seo-growth-strategy`

**Created**: 2026-08-05

**Status**: Draft

**Input**: User description: "We have two websites TechWave Home Solutions and Solid Edge Concrete LLC that both need to be promoted and optimized for online marketing in searches. Help me come up with a good strategy to accomplish this. I really need the business to grow on both sides and I need to do everything possible to bring in customers. Provide a detailed plan." (Carried over from the sibling Solid Edge Concrete LLC repository's `002-seo-growth-strategy` feature — same joint strategy, applied here to TechWave Home Solutions' own site and listings.)

## Clarifications

### Session 2026-08-05 (carried over from sibling spec)

The following decisions were made jointly for both businesses during clarification of the sibling `SolidEdgeConcreteLLC` repo's `002-seo-growth-strategy` spec, and apply equally here per that spec's FR-009 (each business independently scoped, same strategy):

- Q: What's the investment level for the marketing approach? → A: Organic (SEO, content, listings, reviews) plus a modest, ongoing Google-only paid-ads budget (Google/Local Services Ads); no paid spend on Yelp or social platforms.
- Q: What's the current baseline? → A: Starting from zero — no claimed Google Business Profile, Yelp Business Page, social profiles, analytics/tracking, or reviews yet.
- Q: Which social platforms? → A: Facebook, Instagram, and Nextdoor.
- Q: How active should the social presence be? → A: Active but light-touch — a recurring, low-effort posting cadence (e.g., weekly project photos/updates) plus review/comment monitoring, not a full content-marketing channel.

One correction made specifically in this repo: the sibling spec's assumption that TechWave offers "general home repair/handyman and remodeling" was an approximation made before this repo's actual content was reviewed. TechWave's real services (per this repo's `README.md` and `Services.tsx`) are: TV mount installation, sound system installation, wireless mesh network setup, Lorex security camera systems, home lighting & fixtures, and kitchen/bathroom/custom remodel services — a veteran-owned home-technology and remodeling business, not general handyman repair. This spec uses the corrected service list throughout.

### Session 2026-08-05 (TechWave-specific)

- Q: The site displays the phone number as +1 (512) 655-3545, but the `tel:` links on `Contact.tsx` and `Footer.tsx` point to a placeholder, +1-555-0123. Which is correct? → A: Neither — the confirmed correct number is (254) 624-2076, the same number already on file for Solid Edge Concrete LLC.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Show up when a local customer searches (Priority: P1)

A homeowner in the Central Texas service area searches Google (or Maps) for a relevant service — e.g. "TV mount installation near me," "home security camera installer Temple TX," or "kitchen remodel Copperas Cove." TechWave needs to appear prominently in the local map results and organic results so the customer finds and contacts them instead of a competitor.

**Why this priority**: Local "near me" and map-pack searches are the single highest-intent, highest-conversion channel for local service businesses. Without local visibility, none of the other marketing work (content, ads, reviews) has anywhere to send traffic.

**Independent Test**: Search the target service + city terms from an incognito browser / phone and verify TechWave appears in the Google Maps 3-pack and/or first page of organic results. Can be validated without any other part of the strategy being in place.

**Acceptance Scenarios**:

1. **Given** a fully claimed and completed Google Business Profile for TechWave, **When** a customer searches "[service] near me" or "[service] in [city]", **Then** TechWave appears in the local map pack results for its service area.
2. **Given** a customer views TechWave's Google Business Profile, **When** they look at the listing, **Then** they see accurate hours, phone number, service area, photos, and a functioning link to the website.

---

### User Story 2 - Find the right page and take action on the website (Priority: P2)

A customer who found TechWave through search lands on the website and needs to quickly confirm TechWave offers what they need (e.g., TV mounting vs. security cameras vs. remodeling), trusts the veteran-owned business, and can easily request a quote or call.

**Why this priority**: Search visibility only pays off if the resulting traffic converts into leads. A visitor who can't quickly find relevant services, proof of credibility, or a way to make contact will bounce back to search results and choose a competitor.

**Independent Test**: Land on any key service page from a search-style entry point and complete a contact/quote-request action in a small number of steps, without needing any other part of the strategy (ads, review campaigns) to be running.

**Acceptance Scenarios**:

1. **Given** a visitor lands on a service-specific page or section from a search result, **When** they read the content, **Then** it clearly matches the search intent (specific service, location, process expectations) within the first screen of content.
2. **Given** a visitor on any page of the site on a mobile device, **When** they want to make contact, **Then** they can reach a call, message, or quote-request action in no more than two taps.
3. **Given** a visitor is deciding between businesses, **When** they view the site, **Then** they see credibility signals (reviews, veteran-owned/40+ years combined experience messaging, completed work, service area).

---

### User Story 3 - Build a steady stream of organic search authority (Priority: P3)

Beyond the core service sections, TechWave publishes and maintains content (service-specific pages, FAQs, project gallery, blog/guides) that targets the range of searches real customers use — across its distinct service lines (TV/AV, networking, security cameras, lighting, remodeling) — so search engines rank the site for more terms over time instead of only the homepage.

**Why this priority**: Local pack presence and a converting homepage cover the highest-intent searches, but sustained growth in the number of customers found through search depends on ranking for the long tail of related searches (specific services, neighborhoods, common questions) — this compounds over months rather than being a one-time setup task.

**Independent Test**: Publish a new targeted page or post and confirm it gets indexed by search engines and begins receiving impressions/clicks in search console-style reporting, independent of paid campaigns or review generation.

**Acceptance Scenarios**:

1. **Given** a new service-area or topic page is published, **When** search engines crawl the site, **Then** the page is indexed and appears in search results for its target queries within a reasonable timeframe.
2. **Given** an existing library of content, **When** a customer searches a specific question related to a service (e.g., "how much does whole-home WiFi installation cost" or "how much does a security camera system cost"), **Then** a page on TechWave's site is positioned to answer it.

---

### User Story 4 - Earn and manage customer reviews (Priority: P3)

After a job is completed, TechWave has a repeatable way to request a review from the customer, and a way to monitor and respond to reviews as they come in.

**Why this priority**: Review count and rating directly influence both local map ranking and a searching customer's decision to click and convert; this is a lower-effort, high-leverage activity but depends on jobs already being completed, so it is sequenced after visibility and conversion basics are in place.

**Independent Test**: Complete the review-request flow for a single finished job and confirm a review appears on TechWave's profile, independent of any content or advertising work.

**Acceptance Scenarios**:

1. **Given** a completed job, **When** TechWave follows the review-request process, **Then** the customer receives a direct, low-friction way to leave a review.
2. **Given** a new review is posted (positive or negative), **When** TechWave checks their listing, **Then** they have a documented process for responding within a defined timeframe.

---

### Edge Cases

- What happens when a customer searches a service TechWave offers that overlaps in wording with Solid Edge Concrete's services (e.g., "remodel")? TechWave's search presence must be scoped to its actual services (home technology + remodeling); content must not borrow Solid Edge Concrete's concrete/paver/fencing keywords, and no shared listing exists between the two businesses.
- How does the plan handle a negative review? A documented, calm, non-defensive response process must exist so a single bad review doesn't undermine the map-pack ranking or a searching customer's trust.
- What happens if a targeted keyword/page produces no measurable search traffic after a reasonable period? The plan must include a periodic review step to retire or revise underperforming content rather than accumulating unmaintained pages indefinitely.
- How is duplicate or thin content avoided across TechWave's own service pages (TV/AV vs. networking vs. security vs. lighting vs. remodeling)? Each service line must have distinct, specific content rather than templated/interchangeable text, since they are meaningfully different services with different customer intents.
- What happens if a business fact shown in one place conflicts with another? Resolved for the phone number: the confirmed correct number is `(254) 624-2076` (the same number on file for Solid Edge Concrete LLC); both the displayed text `+1 (512) 655-3545` and the `tel:+1-555-0123` links in `Contact.tsx`/`Footer.tsx` are wrong and must be corrected to `(254) 624-2076` before this number is propagated into any listing or structured data — a wrong `tel:` link directly loses phone leads.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: TechWave MUST have a fully claimed, verified, and completed Google Business Profile (accurate name, address/service area, phone, hours, categories, services, and photos).
- **FR-001a**: TechWave MUST also have a fully claimed, verified, and completed Yelp Business Page, kept consistent with its Google Business Profile.
- **FR-002**: TechWave's website MUST implement complete on-page SEO fundamentals on every page: a unique descriptive title, meta description, a single clear heading hierarchy, and descriptive image alt text.
- **FR-003**: TechWave's website MUST publish machine-readable local business information (structured data) so search engines can associate the site with the correct business name, service area, and services.
- **FR-004**: TechWave's website MUST provide a machine-readable sitemap and crawling instructions, and both MUST be submitted to the major search engines' webmaster tools.
- **FR-005**: TechWave's website MUST expose a clear, low-friction path (visible within two interactions) for a visitor to call, message, or request a quote from any page, including on mobile devices.
- **FR-006**: TechWave MUST maintain a content plan that produces new or updated service/location/FAQ pages on a recurring cadence targeting locally-relevant search terms across its actual service lines (TV/AV, networking, security, lighting, remodeling).
- **FR-007**: TechWave MUST have a repeatable process to request reviews from customers after job completion, directing them to Google and/or Yelp, and to monitor and respond to new reviews on both platforms.
- **FR-008**: The strategy MUST include a way to measure results — organic search traffic, keyword ranking movement, and lead volume/source — attributable to TechWave, so progress can be tracked over time.
- **FR-009**: The strategy MUST keep TechWave's search presence, content, and listings independently scoped and accurate to TechWave — content, keywords, or claims MUST NOT be shared, duplicated, or cross-attributed with Solid Edge Concrete LLC.
- **FR-010**: The strategy MUST define a recurring review cadence (e.g., monthly) at which keyword rankings, traffic, and lead metrics are checked against goals and the plan is adjusted.
- **FR-011**: The marketing approach MUST combine organic search work (SEO, content, listings, reviews) with a modest, ongoing paid-advertising budget spent exclusively on Google (e.g., Google/Local Services Ads) used to accelerate visibility while organic rankings build; Yelp, Facebook, Instagram, and Nextdoor presence MUST remain organic/free (no paid spend on those platforms).
- **FR-012**: The content and local-listing strategy MUST target TechWave's actual services — TV mount installation, sound system installation, wireless mesh networks, Lorex security camera systems, home lighting & fixtures, and kitchen/bathroom/custom remodel services — and its actual service area, Central Texas (Temple, Copperas Cove, TX and surrounding areas).
- **FR-013**: The initial phase of the plan MUST assume TechWave is starting from zero: no claimed Google Business Profile, Yelp Business Page, social profiles, installed search/analytics tracking, or existing customer reviews yet, so full initial setup is in scope.
- **FR-014**: TechWave MUST maintain a claimed, accurate business profile on Facebook, Instagram, and Nextdoor (in addition to its Google Business Profile), each linked back to the website and kept consistent with TechWave's actual services and service area.
- **FR-015**: TechWave MUST publish a recurring, low-effort cadence of social media posts (e.g., weekly project photos/updates) across its Facebook, Instagram, and Nextdoor profiles, and MUST monitor and respond to comments/messages/reviews on those platforms.
- **FR-016**: The site's phone number MUST be corrected to the confirmed value `(254) 624-2076` everywhere it appears (displayed text and `tel:` links in `Contact.tsx` and `Footer.tsx`) before that number is published to any new listing, social profile, or structured data.

### Key Entities

- **Business**: TechWave Home Solutions — has a name, service area (Central Texas), list of services offered (TV/AV, networking, security, lighting, remodeling), and its own website, listing, and review presence. Sibling business Solid Edge Concrete LLC is referenced only to keep the two independently scoped (FR-009).
- **Search Listing**: TechWave's presence on a search/maps platform (Google Business Profile or Yelp Business Page) — includes profile completeness, category, photos, and status (claimed/verified).
- **Social Media Profile**: TechWave's presence on Facebook, Instagram, or Nextdoor — includes profile completeness, linked website, and status.
- **Website Page**: A page or section on TechWave's site — has a target search intent/keyword, content, and measurable search performance (impressions, clicks, ranking).
- **Review**: A customer-submitted rating/comment tied to TechWave and a specific job/platform, with a rating, text, and business response status.
- **Lead**: A customer inquiry (call, message, form submission) tied to TechWave and, where determinable, to the search channel or page that produced it.
- **Keyword/Search Term**: A search query being targeted, tied to a specific service line, search intent (informational vs. ready-to-hire), and priority.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: TechWave appears in Google's local map-pack (top 3 map results) for at least 5 of its primary service + city search terms within 6 months of starting the plan.
- **SC-002**: TechWave's website organic (non-paid) search traffic increases measurably quarter-over-quarter, with a target of at least 25% growth within 6 months of baseline measurement.
- **SC-003**: TechWave ranks on the first page of organic search results for at least 10 targeted local keywords within 6 months.
- **SC-004**: The number of monthly customer leads (calls, messages, quote requests) attributable to organic/local search increases by at least 25% within 6 months versus the pre-plan baseline.
- **SC-005**: TechWave's average review rating stays at or above 4.5 out of 5 stars on both Google and Yelp, with the total review count on each platform growing month over month.
- **SC-006**: 95% of mobile visitors can locate a way to contact TechWave within two taps of landing on any page, verified through usability review.
- **SC-007**: Every published content page is indexed by search engines within 2 weeks of publication.
- **SC-008**: TechWave maintains complete, active profiles on Facebook, Instagram, and Nextdoor with at least one post per week per platform, sustained for 6 consecutive months.
- **SC-009**: 100% of customer comments, messages, and reviews on Facebook, Instagram, Nextdoor, and Yelp receive a response within 2 business days.

## Assumptions

- TechWave Home Solutions is a legitimate, currently-operating veteran-owned local service business with a real service area, and all facts used in listings/content (hours, service area, credentials, "40+ years combined experience") will be confirmed by the business owner rather than invented, consistent with this project's content-accuracy standard.
- "Search marketing growth" for this plan means organic/local search visibility, on-site conversion, content, and reputation management, combined with a modest ongoing paid-ads budget spent on Google only (FR-011) — not organic-only and not a full agency-scale program.
- TechWave's service area overlaps with Solid Edge Concrete LLC's (Central Texas / Temple / Copperas Cove and surrounding areas), but the two businesses offer non-overlapping services, so their search terms are not expected to compete with each other, simplifying the "keep presence independently scoped" requirement (FR-009).
- TechWave is starting from zero on search and social presence (no claimed Google Business Profile, Yelp Business Page, or social profiles, no analytics/tracking, no reviews) per FR-013; the plan assumes tools with free tiers (Google Business Profile, Yelp for Business, Facebook/Instagram/Nextdoor for Business, Google Search Console) are available at minimum, plus a modest recurring paid-ads budget spent on Google only.
- This repository is the implementation surface for TechWave's own site; Solid Edge Concrete LLC's website lives in a separate repository with its own equivalent plan already in place.
