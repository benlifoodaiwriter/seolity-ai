---
title: Introduction to robots.txt: what it does and its limits
lang: en
topic: site-architecture
tags: site-architecture, robots, technical, robots.txt, noindex, crawl-budget
sources: https://developers.google.com/search/docs/crawling-indexing/robots/intro
updated: 2026-12-07
generated: knowledge-builder
---

# Introduction to robots.txt: what it does and its limits

A robots.txt file tells crawlers which URLs they may access, mainly to manage crawl traffic and avoid overloading a site. It is not a way to keep pages out of Google Search, so choosing the right mechanism (noindex, password protection) matters for controlling what appears in results.

## Purpose of robots.txt

- Use robots.txt mainly to manage crawler traffic, for example when your server might be overwhelmed by crawler requests, or to avoid crawling unimportant or similar pages.
- Do not treat robots.txt as a mechanism for keeping a web page out of Google. To keep a page out of Google, block indexing with noindex or password-protect the page.
- On a CMS such as Wix or Blogger, you may not need to or be able to edit robots.txt directly. Look for the CMS's search settings or page visibility options to hide or unhide pages from search engines.

## Web pages and indexing

- Avoid using robots.txt to hide HTML pages, PDFs or other text-based formats from Google Search results, because Google can still index a blocked URL without visiting the page if other pages link to it with descriptive text.
- Expect a page blocked by robots.txt to possibly appear in results as a URL without a description.
- If a blocked page shows up in results and you want that fixed, remove the robots.txt entry that blocks it. If you want it hidden completely, use another method such as noindex or password protection.
- Remember that images, videos, PDFs and other non-HTML files embedded in a blocked page are also excluded from crawling, unless other crawlable pages reference them.

## Media files

- Use robots.txt to manage crawl traffic for image, video and audio files and to prevent them from appearing in Google Search results.
- Do not expect robots.txt to stop other pages or users from linking to your image, video or audio files.

## Resource files (scripts, styles, images)

- Block resource files such as unimportant image, script or style files only if pages loaded without them are not significantly affected.
- Avoid blocking resources that Google's crawler needs to understand a page, because Google will analyze pages that depend on them poorly.

## Limitations to plan for

- Do not rely on robots.txt to secure private information. Crawlers are not forced to obey it, so password-protect private files on your server instead.
- Check the proper syntax for each crawler you address, because different crawlers may interpret rules differently and some may not understand certain instructions.
- Know that a disallowed URL can still be indexed if it is linked from other sites, and the URL and public information such as anchor text may appear in results.
- To properly keep a URL out of Google Search results, password-protect the files, use the noindex meta tag or response header, or remove the page entirely.
- Be careful when combining crawling and indexing rules, because some rules can counteract others. For example, a page blocked from crawling cannot have its noindex read by the crawler.

Source: https://developers.google.com/search/docs/crawling-indexing/robots/intro
