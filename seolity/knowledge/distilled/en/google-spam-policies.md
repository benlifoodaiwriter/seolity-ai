---
title: Google spam policies: what to avoid on WordPress and WooCommerce sites
lang: en
topic: content
tags: content, spam, eeat, cloaking, link-spam, scaled-content, affiliate, redirects, security
sources: https://developers.google.com/search/docs/essentials/spam-policies
updated: 2026-12-07
generated: knowledge-builder
---

# Google spam policies: what to avoid on WordPress and WooCommerce sites

Google's spam policies list deceptive or manipulative practices that can lower rankings or remove a site from search results. Knowing them helps keep WordPress and WooCommerce sites eligible to appear and protects users. The guidance below covers what to avoid and the legitimate alternatives.

## Content shown to users and search engines

- Avoid cloaking: always serve the same content to users and to search engines. Showing different pages or inserting text only for search-engine user agents can lead to lower rankings or removal from results.
- If JavaScript or images make content hard for search engines to access, follow Google's recommendations for making it accessible instead of serving different content to crawlers.
- For paywalls or gated content, make sure Google can see the full gated content just as a person with access can, and follow Google's Flexible Sampling guidance. This is not considered cloaking.
- Avoid hidden text and links: do not use white text on a white background, text behind images, off-screen CSS positioning, font size or opacity of 0, or links hidden in a single small character.
- Accordions, tabs, sliders, tooltips and screen-reader-only text that improve user experience are allowed and do not violate the policy.
- Avoid keyword stuffing: do not add lists of phone numbers, blocks of cities or regions you want to rank for, or unnaturally repeated words and phrases. Write naturally and in context.

## Scaled, scraped and thin content

- Avoid scaled content abuse: do not generate many pages primarily to manipulate rankings, however they are created (including generative AI). Every page must add real value for users.
- Do not scrape or republish other sites' content, or lightly alter it with synonyms, translation or automated transformations. Avoid stitching together content from other pages without adding value.
- Do not build sites or pages that only embed or compile videos, images or feeds from elsewhere without substantial added value.
- If you host scaled or low-value content on your site, exclude it from Search (for example with noindex).
- Avoid thin affiliation: do not copy manufacturer or merchant product descriptions and reviews without original content, and avoid cookie-cutter affiliate templates repeated across a site, domains or languages.
- Make affiliate and WooCommerce product pages valuable by adding price information, original reviews, rigorous testing and ratings, product or category navigation, and product comparisons.
- Avoid creating many near-identical pages for similar queries or locations (doorway abuse). Prefer a clearly defined, browseable hierarchy of useful pages.

## Links and third-party content

- Do not buy or sell links for ranking purposes, including exchanging money, goods or services, or free products for links. Avoid excessive link exchanges and automated link creation.
- Qualify paid, sponsored or advertising links with rel="sponsored" or rel="nofollow" on the <a> tag. Buying and selling links for advertising is allowed when they are qualified.
- Avoid optimized-anchor links in advertorials, guest posts or press releases distributed on other sites, and avoid keyword-rich links in widgets, footers or templates distributed across sites.
- Avoid low-quality directory or bookmark links and forum or comment links with optimized anchor text in posts or signatures.
- Do not require a link in terms of service or contracts without letting the third party qualify the outbound link.
- Avoid site reputation abuse: do not publish third-party content on your site mainly to benefit from its established ranking signals. Third-party content is acceptable when it is genuinely integrated with the site.
- To keep third-party content integrated, provide editorial oversight, consistent design and UX, clear authorship and responsibility, disclosure of commercial content, quality matching the main site, and navigation to it from the main site.
- Avoid publishing the same or near-identical third-party content that also appears on multiple other sites.
- Legitimate cases include syndicated news, press release services, user-generated content such as forums and comments, editorial columns, and affiliate links or ad units that are treated appropriately.

## Redirects and deceptive behavior

- Avoid sneaky redirects: do not send search engines one thing and users another, or send mobile or search-referred visitors to different or spammy destinations.
- Use redirects only for legitimate purposes such as moving a site to a new address, consolidating several pages into one, or sending logged-in users to an internal page.
- Avoid misleading functionality: do not claim tools or services (such as generators, PDF merging or dictionaries) that you do not actually provide, or that lead users to deceptive ads.
- Avoid back button hijacking: do not manipulate browser history or navigation so users cannot return immediately to the previous page. Check code imported from advertising platforms for this behavior.
- Do not host malware or unwanted software, and check that downloadable files on your site are not considered malicious.
- Do not engage in scams or fraud, such as impersonating a business, faking official support pages, or showing false contact information.

## Security and user-generated spam

- Monitor your site for hacked content: code injection, injected pages, hidden links or text, and redirects that depend on referrer, user agent or device. Fix hacks promptly and follow security guidance.
- Because hackers often use cloaking and hidden content to avoid detection, check pages as both a visitor arriving from search and a direct visitor.
- Prevent user-generated spam by moderating comments, forum posts, user accounts and uploaded files in public areas of your site. Owners are often unaware of this spam.
- Be careful when buying an expired domain: do not repurpose it mainly to host low-value content that exploits its past reputation.

## Staying compliant and handling enforcement

- Do not use automated queries or scrape Google results for rank checking without express permission, because this machine-generated traffic violates the spam policies and the Terms of Service.
- Do not try to bypass the policies by creating new subdomains, subdirectories or sites to continue violating them. Circumvention can remove eligibility for features such as Top Stories and Discover, or lead to broader removals.
- Expect that policy violations can result in lower rankings or removal from results, detected by automated systems or human review leading to a manual action.
- If a manual action is applied, review the Manual actions report and Search Console messages, fix the problem and submit a reconsideration request.
- A significant volume of valid copyright removal requests and other legal or personal information removals against a site can lead to demotion of other content on that site.

Source: https://developers.google.com/search/docs/essentials/spam-policies
