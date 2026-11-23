---
title: Link best practices for Google: crawlable links, anchor text, internal and external links
lang: en
topic: internal-linking
tags: internal-linking, site-architecture, anchor-text, crawlability, nofollow, external-links
sources: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
updated: 2026-11-23
generated: knowledge-builder
---

# Link best practices for Google: crawlable links, anchor text, internal and external links

Google uses links to discover new pages and to judge page relevance. Links must be crawlable <a> elements with an href, and anchor text should be descriptive and concise. Good internal and external linking helps both users and Google understand a site.

## Make links crawlable

- Use <a> elements with an href attribute for every link you want Google to follow, because Google can generally only crawl links in that format.
- Avoid links that depend on script events or non-standard markup, such as <a routerLink="...">, <span href="..."> or <a onclick="goto(...)">, because Google can't reliably extract URLs from them.
- Make sure the href resolves to a real web address Google can request, such as /products or /products.php?id=123.
- Avoid javascript: pseudo-URLs in href (for example href="javascript:goTo('products')") because Google may not resolve them.
- Links inserted dynamically with JavaScript are fine as long as they use the standard <a href> markup.
- Adding extra attributes such as class or onclick to an <a href> link is fine, since Google can still parse it.

## Place anchor text correctly

- Put the anchor text between the opening and closing <a> tags of a crawlable link so it tells people and Google what the target page is about.
- Avoid empty links like <a href="..."></a>, because they give no anchor text.
- Use the title attribute only as a fallback, since Google may use it as anchor text when the <a> element is empty.
- For image links, write descriptive alt text on the img element, because Google uses it as the anchor text. Avoid empty alt text on an image that is the only content of a link.
- If JavaScript inserts anchor text, check with the URL Inspection Tool that it is present in the rendered HTML.

## Write good anchor text

- Write anchor text that is descriptive, reasonably concise, and relevant to both the page it sits on and the page it links to.
- Avoid generic anchors such as "click here", "read more", "website" or "article" because they say nothing about the destination.
- Test anchor text by reading it out of context: if you can't tell what the target page is about, make it more specific.
- Avoid very long anchor text that wraps whole sentences. Link only the key words that describe the target.
- Write naturally and don't cram related keywords into anchors, because keyword stuffing violates Google's spam policies. Ask whether the reader needs those keywords to understand the next page.
- Give each link surrounding context, since the words before and after a link matter.
- Don't chain several links next to each other, because readers can't tell them apart and each link loses its surrounding text.

## Internal linking

- Make sure every page you care about is linked from at least one other page on your site, so people and Google can find it.
- Link to other pages on your site in context when they would help readers understand the current page.
- Use descriptive anchor text on internal links to help people and Google understand your site and discover other pages.
- Don't aim for a fixed number of links per page. There is no ideal number, but if a page feels like it has too many, it probably does.

## External links

- Link out to other sites when it makes sense, for example to cite sources, because this can help establish trustworthiness.
- Give readers context about what they will find at an external link.
- Use nofollow only for sources you don't trust, and not on every external link on your site.
- Qualify paid links with rel="sponsored" or nofollow.
- Add rel="ugc" or nofollow to links that users can insert, such as in forums or Q&A sections.

Source: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
