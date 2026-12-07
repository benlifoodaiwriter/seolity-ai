---
title: Google SEO Starter Guide: Core On-Page and Site Organization Practices
lang: en
topic: on-page
tags: on-page, content, site-architecture, internal-linking, meta, images, canonical
sources: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
updated: 2026-12-07
generated: knowledge-builder
---

# Google SEO Starter Guide: Core On-Page and Site Organization Practices

Overview of Google's foundational SEO practices: helping Google find and render content, organizing URLs, writing useful people-first content, shaping title links and snippets, optimizing images and videos, and linking responsibly. It also lists common SEO myths that deserve little attention, so effort goes to what matters.

## Crawling, indexing and visibility checks

- Check whether your site is already indexed with the site: search operator before taking indexing actions, because many sites are found automatically and need no extra work.
- Ensure Google can access the same resources as a user's browser (such as CSS and JavaScript). Blocking them can prevent Google from understanding pages, hurting visibility and rankings.
- Use the URL Inspection Tool in Search Console to verify how Google sees a page.
- If content differs by user location, confirm you are satisfied with what Google sees from its crawler location, which is generally the US.
- Submit a sitemap listing the URLs you care about if you wish; it is optional, and many CMSs generate one automatically. Focus first on making people aware of your site.
- Use the supported methods for blocking crawling or indexing when you do not want specific pages, directories or the whole site in search results.
- Allow several weeks before judging the effect of changes, since some take hours and others months. Iterate if results are unsatisfactory and your business allows it.

## URL structure and site organization

- Use descriptive, human-readable words in URLs (e.g. /pets/cats.html) rather than random identifiers, because URL parts can appear as breadcrumbs and help users judge relevance.
- On large sites (more than a few thousand URLs), group topically similar pages in directories so Google can learn how often each directory changes and crawl it accordingly.
- Do not drop everything to reorganize an existing site: search engines will likely understand your pages as they are, and the structure mainly helps long term.
- For ecommerce sites, which tend to be larger, put extra care into a search-friendly URL structure.

## Duplicate content and canonicalization

- Aim for each piece of content to be reachable through a single URL, because multiple URLs for the same information confuse users and waste crawling resources.
- Redirect non-preferred duplicate URLs to the URL that best represents the content.
- If redirecting is not possible, use the rel="canonical" link element to specify the preferred version.
- Do not fear a duplicate content penalty: duplicate URLs are inefficient but do not cause a manual action. Copying other sites' content is a different matter and should be avoided.

## Content quality and search terms

- Prioritize compelling, useful content, which likely influences search presence more than any other tip in the guide.
- Write text that is easy to read and well organized: use paragraphs, sections and headings, and avoid spelling and grammar mistakes.
- Create unique content from your own knowledge instead of copying or rehashing what others have published.
- Review published content regularly: update it as needed, or delete it if it is no longer relevant.
- Write helpful, reliable, people-first content, and cite expert or experienced sources to show expertise.
- Anticipate the different words beginners and experts use for the same topic (e.g. "charcuterie" vs. "cheese board"), but do not worry about covering every variation since Google's language matching is sophisticated.
- Avoid ads or interstitials that distract users or make the content hard to read or use.

## Links

- Link to relevant pages on your own and other sites, because links are how Google discovers most new pages and can corroborate what you write.
- Write descriptive anchor text so users and search engines understand what the linked page contains before visiting.
- Only link to external resources you trust. If you must link to untrusted content, add nofollow or a similar annotation to avoid being associated with that site.
- Ensure your CMS automatically adds nofollow or a similar annotation to links in user-generated content such as forum posts and comments; this also discourages spammers.

## Title links and snippets

- Write a unique <title> for every page that is clear, concise and accurately describes the page content; Google uses the title element and on-page headings to generate title links.
- Consider including your site or business name, location where relevant, and what the page offers in the title.
- Remember snippets are drawn from the page content itself, so write clear on-page text; Google occasionally uses the meta description instead.
- Write meta descriptions that are short, unique to the page, and contain its most relevant points, typically one or two sentences.

## Images and videos

- Use sharp, high-quality images and place them near text relevant to the image, since surrounding text helps Google understand the image in context.
- Add descriptive alt text via the alt attribute of the img element (or your CMS's image description field) explaining how the image relates to your content.
- For videos, embed them on a standalone page near relevant text, and use high-quality video content.
- Write descriptive video titles and descriptions, applying the same title best practices as for pages.

## Promotion and low-priority myths

- Promote your site through social media, community engagement, advertising, newsletters (with permission) and by listing the URL on offline materials; avoid over-promotion, which can fatigue people and look like manipulation.
- Do not use the keywords meta tag, because Google Search does not use it.
- Avoid keyword stuffing: excessively repeating words, even in variations, tires users and violates Google's spam policies. Write naturally and vary wording.
- Do not choose domain names or URL paths for ranking reasons; keywords there have hardly any effect beyond breadcrumbs, and the TLD matters only for targeting a specific country.
- Do not chase a target word count or heading count: content length alone does not matter for ranking, though excessive headings are a sign of too many.
- Use headings in semantic order for screen readers, though Google Search does not depend on heading order.
- Choose between subdomains and subdirectories based on what suits your business and management needs, not for SEO reasons.
- Do not treat E-E-A-T as a ranking factor, and remember PageRank is only one of many ranking signals.

Source: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
