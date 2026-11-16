---
title: Control your snippets in search results: meta descriptions and snippet directives
lang: en
topic: meta
tags: meta, ctr, serp, snippet, meta description, nosnippet, max-snippet, data-nosnippet, read more
sources: https://developers.google.com/search/docs/appearance/snippet
updated: 2026-11-16
generated: knowledge-builder
---

# Control your snippets in search results: meta descriptions and snippet directives

Google builds snippets mainly from on-page content, but sometimes uses the meta description when it describes the page better. Writing unique, descriptive meta descriptions and using snippet directives properly helps control how pages appear in search results and can improve the quality and quantity of search traffic.

## How snippets are generated

- Make the visible page content clear and descriptive, because Google primarily builds snippets from the page content itself.
- Expect different snippets for different queries: Google emphasizes the part of the page that best relates to the user's search, so do not assume one fixed snippet.
- Write an accurate <meta name="description"> for every important page, because Google sometimes uses it when it describes the page better than the on-page content.
- Do not expect to manually set or change a snippet for a given page; improve the content and meta description quality instead.

## Writing quality meta descriptions

- Write the meta description as a short, relevant summary that works like a pitch convincing the user the page is what they are looking for.
- Summarize the whole page rather than an anecdotal intro; for example, describe what a guide covers instead of opening with a personal story.
- Avoid descriptions that are only a list of keywords, because they do not tell users what the page is about and are less likely to be shown as a snippet.
- Avoid descriptions that are too short (e.g. just a product name); add specific, detailed information such as features, options and offers.
- Do not neglect meta descriptions just because users do not see them on the page; high-quality descriptions can appear in search results and improve the quality and quantity of traffic.
- Do not worry about a strict length limit, since there is none for meta descriptions, but remember snippets are truncated as needed, typically to fit the device width.

## Uniqueness and prioritization

- Create a unique description for each page that accurately describes that specific page; identical or similar descriptions across all pages are not helpful in search results.
- Use site-level descriptions only on the home page or other aggregation pages, and page-level descriptions everywhere else.
- If you cannot write descriptions for every page, prioritize critical URLs such as the home page and popular pages.
- Avoid reusing one generic description across all articles (e.g. the same line for every news story); use a summary taken from the specific article instead.

## Including useful information in descriptions

- Use the meta description to surface key facts that may not otherwise appear in the snippet, such as author, publication date or byline for news and blog posts.
- For product pages, pull together key details scattered across the page (such as price, age or manufacturer) into the description.
- For local or shop pages, include practical details such as what is sold, opening hours and location.
- Keep information clearly labeled and separated within the description so it is easy to read.

## Generating descriptions programmatically

- On large database-driven sites (e.g. product catalogs) where hand-writing is impractical, generate descriptions programmatically; Google encourages this approach.
- Build programmatic descriptions from page-specific data so each one is human-readable and diverse.
- Do not generate descriptions as long strings of keywords, as they give users no clear idea of the page and are less likely to be displayed.
- On news or hand-written content sites, add a one-sentence hand-written description per article, since it takes minimal effort.

## Preventing or limiting snippets

- Use the nosnippet meta tag to prevent Google from showing a snippet for a page.
- Use the max-snippet: [number] meta tag to set the maximum snippet length you want.
- Use the data-nosnippet attribute to keep specific parts of a page out of snippets.
- In a CMS such as WordPress, Wix or Blogger, use the CMS's search engine settings or look up how to modify the page <head> if you cannot edit HTML directly.

## Supporting "Read more" deep links

- Make content immediately visible to users, not hidden behind expandable sections or tabbed interfaces, to increase the likelihood of "Read more" deep links.
- Avoid using JavaScript to control the user's scroll position on page load, such as forcing the scroll to the top of the page.
- If you make history API calls or window.location.hash modifications on page load, do not remove the hash fragment from the URL, because this breaks deep linking.

Source: https://developers.google.com/search/docs/appearance/snippet
