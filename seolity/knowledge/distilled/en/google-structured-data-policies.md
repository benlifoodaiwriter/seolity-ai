---
title: General structured data guidelines for rich results
lang: en
topic: schema
tags: schema, rich-results, structured-data, json-ld, guidelines
sources: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
updated: 2026-11-16
generated: knowledge-builder
---

# General structured data guidelines for rich results

These are Google's general technical and quality guidelines that all structured data must follow to be eligible for rich results. Following them avoids manual actions and keeps markup accurate, relevant and complete, though rich results are never guaranteed.

## Eligibility and expectations

- Follow Google's Content policies for Google Search (including the spam policies) and the general structured data guidelines, because structured data that violates them is not eligible for rich results.
- Do not expect guaranteed rich results even when the Rich Results Test passes, because structured data only enables a feature and Google may show a different feature or a plain text result depending on user history, location and device.
- Avoid structured data issues because they can trigger a structured data manual action, which removes rich result eligibility for the page but does not affect its ranking in web search.
- Check the Manual Actions report in Search Console to see whether a manual action applies to your site.

## Technical requirements

- Mark up pages using JSON-LD (recommended), Microdata or RDFa, because these are the only supported formats for rich results.
- Do not block pages with structured data from Googlebot using robots.txt, noindex or other access controls, because Google must be able to access them.
- Validate markup with the Rich Results Test and the URL Inspection tool to catch most technical errors, and remember that they cannot catch every quality problem.

## Content quality and honesty

- Mark up only content that is visible to readers of the page; for example, if JSON-LD describes a performer, the HTML body must describe that same performer.
- Avoid marking up irrelevant or misleading content, such as fake reviews or content unrelated to the focus of the page.
- Never use structured data to deceive users, impersonate a person or organization, or misrepresent ownership, affiliation or primary purpose.
- Provide original content that you or your users generated, and keep information up to date, because Google won't show rich results for time-sensitive content that is no longer relevant.
- Follow the additional content policies of the specific feature guide (for example, job posting content policies for JobPosting).

## Relevance and specificity

- Make structured data a true representation of the page content; for example, do not label live streams as local events or woodworking instructions as recipes.
- Use the most specific applicable schema.org types and property names.
- Follow all additional guidelines in the documentation for the specific rich result type you target.
- Make sure any image in a structured data property is relevant to the page, such as a NewsArticle image relating to that article.

## Completeness and placement

- Include all required properties for the rich result type, because items missing required properties are not eligible for rich results.
- Add as many recommended properties as you can, because they improve result quality for users (for example, explicit salaries in job postings or genuine user reviews and ratings in recipes).
- Do not supply reviews or ratings that are not from actual users, because this may lead to a manual action.
- Put structured data on the page it describes, unless the documentation says otherwise.
- If duplicate pages exist for the same content, place the same structured data on all duplicates, not only the canonical page.
- Ensure all image URLs in structured data are crawlable and indexable, and check them with the URL Inspection tool.

## Multiple items on a page

- Mark up every distinct, user-visible item on a page (for example a recipe, its video and its breadcrumbs), because this gives Google a fuller picture and can enable more search features.
- Use nesting when there is one main item with related items grouped under it, such as a Recipe containing aggregateRating and video.
- Use separate individual items when each is its own block (for example Recipe and BreadcrumbList), and link related items with @id so Google knows, for example, that a video is about the recipe.
- Include the main structured data type that reflects the page's primary focus; a recipe page with only Video markup would not be understood well enough to be eligible for recipe rich results.
- Keep markup complete relative to visible content; if you mark up reviews, include all reviews visible on the page, because partial markup can mislead users.

Source: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
