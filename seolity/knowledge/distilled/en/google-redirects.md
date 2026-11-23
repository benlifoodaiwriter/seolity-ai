---
title: Redirects and Google Search
lang: en
topic: redirects
tags: redirects, site-architecture, 301, 302, canonical, meta refresh, javascript redirects, site migration
sources: https://developers.google.com/search/docs/crawling-indexing/301-redirects
updated: 2026-11-23
generated: knowledge-builder
---

# Redirects and Google Search

This guidance explains when to use redirects and how Google interprets permanent versus temporary redirect types. Choosing the right type and implementation method determines which URL Google shows in search results and how reliably the redirect is understood.

## When to use redirects

- Use redirects when you move a site to a new domain, so visitors and Google Search are sent to the new location as seamlessly as possible.
- Use redirects when the same page is reachable through several URLs (for example https://example.com/home, http://home.example.com, or https://www.example.com): pick one preferred (canonical) URL and redirect the others to it.
- Use redirects when merging two websites so that links to outdated URLs land on the correct corresponding pages.
- Use a redirect when you remove a page and want to send users to a new page.
- If you use a platform such as Blogger or Shopify, check its help articles first, because the platform may already provide built-in redirect solutions.

## Choose permanent or temporary

- Use a permanent redirect when you are sure it won't be reverted, because Google uses it as a signal that the redirect target should be canonical and shows the new target in search results.
- Use a temporary redirect when the change is short-lived, because Google does not treat it as a canonicalization signal and tends to keep showing the source page in search results.
- Remember that a temporary redirect's target might still be indexed if other canonicalization signals are present.
- Use a temporary redirect to send users to an explanatory page when a service is temporarily unavailable, so the original URL in search results is not compromised.
- Choose the redirect type based on how long it will stay in place and which page you want Google to show.

## Prefer server-side redirects

- Use server-side redirects whenever possible, because they have the highest chance of being interpreted correctly by Google.
- Use HTTP 301 or 308 for permanent moves, and 302, 303 or 307 for temporary ones.
- Implement server-side redirects through server configuration files (for example .htaccess on Apache) or through server-side scripts such as PHP; the method depends on your hosting and server environment.
- In PHP, set the redirect headers with header() before sending any output, send the Location header, and call exit(). Use 'HTTP/1.1 301 Moved Permanently' for permanent and 'HTTP/1.1 302 Found' for temporary redirects.
- On Apache, use mod_alias (Redirect permanent / Redirect temp) for simple redirects and mod_rewrite (RewriteRule with [R=301] or [R]) for more complex ones.
- On NGINX, use return 301 or return 302 for simple redirects and the rewrite directive (permanent or redirect) for complex ones.
- For other web servers, check with your server manager or hoster for guidance.

## Use meta refresh only if server-side isn't possible

- Use a meta refresh redirect as an alternative only when server-side redirects can't be implemented on your platform.
- Set content="0; url=..." for an instant meta refresh, which Google interprets as a permanent redirect.
- Set a delay greater than 0 seconds for a delayed meta refresh, which Google interprets as a temporary redirect, so avoid delays when you intend a permanent move.
- Place the meta refresh in the <head> element of the HTML, or send the equivalent Refresh HTTP header from server-side code.

## Avoid relying on JavaScript and crypto redirects

- Use JavaScript location redirects only if neither server-side nor meta refresh redirects are possible, because Google handles them in the Web Rendering Service after crawling and rendering can fail.
- If rendering fails, Google might never see a JavaScript redirect, so don't depend on it for important moves.
- Set a JavaScript redirect by assigning the target URL to window.location.href in a script block in the HTML head.
- If no other method is possible, add a visible link to the new page with a short explanation (for example "We moved! Find the content on our new site!") so users can find the content.
- Do not rely on such crypto redirects to tell search engines your content moved, because not all search engines recognize them; contact your hosting provider about other redirect types first.

## Expect alternate URL names after redirecting

- Understand that Google tracks both the redirect source and target; one becomes canonical based on signals such as whether the redirect is temporary or permanent, and the other becomes an alternate name.
- Don't be alarmed if old URLs occasionally still appear in results after a domain move, since alternate names may show when a query suggests users trust the old URL more.
- Leave this to resolve naturally: as users get used to the new domain, alternate names fade away without extra action.

Source: https://developers.google.com/search/docs/crawling-indexing/301-redirects
