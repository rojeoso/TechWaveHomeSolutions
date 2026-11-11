# Contract: `sitemap.xml` and `robots.txt`

**Consumed by**: Search engine crawlers; submitted manually to Google Search Console and Bing Webmaster Tools.
**Produced by**: Static files in `public/sitemap.xml` and `public/robots.txt` (FR-004).

## `robots.txt`

```text
User-agent: *
Allow: /

Sitemap: https://techwavehomesolutions.work/sitemap.xml
```

## `sitemap.xml`

- MUST list the homepage and every top-level anchor section/page with targeted content (FR-006), covering each service line (TV/AV, networking, security, lighting, remodeling) that gets its own content per `data-model.md`.
- Each `<url>` MUST include `<loc>` and `<lastmod>`, updated whenever that section's content changes materially.

## Acceptance check

- `https://techwavehomesolutions.work/robots.txt` and `/sitemap.xml` both return HTTP 200 in production.
- Google Search Console's Sitemaps report shows the sitemap as "Success" with no errors.
