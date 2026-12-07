---
title: Sitemaps: what they do and when a site needs one
lang: en
topic: site-architecture
tags: site-architecture, sitemap, technical
sources: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
updated: 2026-12-07
generated: knowledge-builder
---

# Sitemaps: what they do and when a site needs one

A sitemap is a file that tells search engines which pages, videos, images and other files on a site you consider important, along with details such as last update and alternate language versions. It helps crawling of larger or more complex sites but does not guarantee crawling or indexing. Knowing when a sitemap is needed helps prioritize technical work.

## What a sitemap does

- Use a sitemap to tell search engines which pages and files you consider important, because search engines such as Google read it to crawl the site more efficiently.
- Include useful metadata in the sitemap, such as when a page was last updated and any alternate language versions of the page, because sitemaps can carry this information.
- Use sitemap entries for specific content types where relevant: video entries (running time, rating, age-appropriateness rating), image entries (location of images on a page) and news entries (article title and publication date).
- Do not expect a sitemap to guarantee that every listed URL is crawled and indexed, because it only helps search engines discover URLs.

## WordPress and CMS sites

- On a CMS such as WordPress, Wix or Blogger, first check whether a sitemap is already being provided to search engines, because it is likely the CMS has already made one available and no extra work is needed.

## When you probably need a sitemap

- Provide a sitemap if the site is large, because on large sites it is harder to ensure every page is linked from at least one other page and Googlebot may miss new pages.
- Provide a sitemap if the site is new and has few external links, because Googlebot discovers pages by following links from previously crawled pages and may not find pages nobody links to.
- Provide a sitemap if the site has a lot of rich media (video, images) or is shown in Google News, because Google can use the additional information from sitemaps for Search.

## When you may not need a sitemap

- Treat a sitemap as optional for a small site of about 500 pages or fewer, counting only pages that should appear in search results, if the site is well linked.
- Treat a sitemap as optional if Googlebot can reach all important pages by following internal links starting from the home page.
- Treat a sitemap as optional if you do not need video, image or news results to appear in Search.
- Even when a sitemap is optional, remember that in most cases a site benefits from having one.

## Linking and indexing control

- Make sure every important page is reachable through some form of navigation, such as the menu or links placed on pages, because proper internal linking lets Google discover most of a site even without a sitemap.
- Do not rely on removing a URL from the sitemap to keep it out of Google Search, because Google may still crawl and index it if it discovers the URL through links from other pages.
- Use a noindex directive to block indexing of a page you want kept out of Google Search.

Source: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
