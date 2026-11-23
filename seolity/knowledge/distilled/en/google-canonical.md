---
title: Specifying canonical URLs with rel="canonical" and other methods
lang: en
topic: cannibalization
tags: cannibalization, site-architecture, canonical, duplicate-content, redirects, sitemap, hreflang
sources: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
updated: 2026-11-23
generated: knowledge-builder
---

# Specifying canonical URLs with rel="canonical" and other methods

Explains how to tell Google which URL is canonical among duplicate or very similar pages, using redirects, rel="canonical" and sitemaps. Consolidating duplicates helps merge signals such as links, simplifies metrics and saves crawl time.

## Choosing and combining canonicalization methods

- Use redirects (strong signal), rel="canonical" annotations (strong signal) and sitemap inclusion (weak signal) to state your preferred canonical URL; the methods stack, so combining them raises the chance your preferred URL is shown.
- Treat canonicalization as optional but useful: if you specify nothing, Google picks the version it judges best, but explicit signals let you control which URL appears in search results.
- Specify a canonical to choose the URL users see (e.g. a clean product URL rather than one with a tracking parameter like ?gclid=), consolidate link signals into one URL, simplify metrics tracking, and avoid wasting crawl time on duplicates.
- On WordPress or other CMSs where you can't edit HTML directly, look for the CMS's SEO settings or a mechanism for modifying the <head> to set the canonical URL.

## Best practices for all methods

- Do include a self-referential rel="canonical" on the canonical page itself.
- Avoid giving conflicting canonical signals for the same page, such as one URL in the sitemap and a different one in rel="canonical".
- Link internally to the canonical URL rather than to duplicates, because consistent linking helps Google understand your preference.
- Don't use robots.txt for canonicalization, because disallowed URLs may still be indexed without their content.
- Don't use the URL removal tool for canonicalization, because it hides all versions of a URL from Search.
- Avoid noindex to pick a canonical within a site, because it blocks the page from Search entirely; use rel="canonical" instead.
- Don't specify a URL fragment as canonical, as Google generally doesn't support fragments.
- With hreflang, point to a canonical page in the same language, or the best available substitute language if none exists.

## Using rel="canonical" link element and HTTP header

- Choose either the HTML link element or the HTTP header and stick with it; using both is more error prone because they could point to different URLs.
- Add <link rel="canonical" href="..." /> inside the <head> of duplicate pages, pointing to the canonical page; it's only accepted in the <head>, so keep at least the <head> valid HTML.
- Use absolute URLs rather than relative paths in rel="canonical" (element or header), because relative paths can cause problems later, e.g. if a testing site is accidentally crawled.
- Use the rel="canonical" HTTP header (Link: <URL>; rel="canonical") for non-HTML files such as PDFs; it doesn't increase page size, and Google supports it for web search results only.
- Don't use rel="canonical" with hreflang, lang, media or type attributes to indicate alternates, as these are not used for canonicalization; use rel="alternate" hreflang for language/country variants.
- If the canonical page has a separate mobile URL, add a rel="alternate" media link pointing to the mobile version, alongside the canonical link.
- Be aware that managing a rel="canonical" mapping can be complex on large sites or sites whose URLs change often.

## JavaScript-rendered sites

- Specify the canonical URL in the HTML source and make sure JavaScript doesn't change the canonical link element.
- If you can't set the canonical in the HTML source, omit it there and set it only with JavaScript, so the canonical information stays as clear as possible.
- If JavaScript adds the canonical link element, inject it properly.

## Sitemaps and redirects

- List only your preferred canonical URL for each page in your sitemap; it's simple to maintain on large sites, but it is a weaker signal than rel="canonical" and Google still determines which pages are duplicates.
- Use permanent redirects when you want to get rid of duplicate pages, sending the other versions (e.g. /home, a subdomain, or www vs non-www) to the one preferred URL.
- Prefer HTTP (server-side) redirects for the quickest effect, as search engines may notice other redirect methods more slowly.
- Use redirects only when deprecating a duplicate page, not when both versions need to remain accessible.

## HTTPS and hreflang signals

- Make HTTPS the canonical version by redirecting HTTP to HTTPS, adding rel="canonical" from HTTP to HTTPS, and/or implementing HSTS.
- Avoid invalid or mismatched SSL/TLS certificates, insecure dependencies (other than images), HTTPS-to-HTTP redirects, and HTTPS pages canonicalized to HTTP, since these make Google prefer HTTP; HSTS can't override this.
- Don't list HTTP URLs instead of HTTPS in your sitemap or hreflang annotations.
- Ensure all localized variants reciprocally reference each other in hreflang, because Google prefers URLs inside hreflang clusters as canonicals and may favor cluster members over a variant left out.

Source: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
