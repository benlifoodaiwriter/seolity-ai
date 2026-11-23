---
title: Google image SEO best practices
lang: en
topic: images
tags: images, accessibility, alt text, image sitemap, structured data, responsive images, filenames
sources: https://developers.google.com/search/docs/appearance/google-images
updated: 2026-11-23
generated: knowledge-builder
---

# Google image SEO best practices

This guidance covers how to make images discoverable and indexable in Google Search, Discover and Google Images, and how to optimize the pages that host them. Proper HTML embedding, descriptive metadata, and fast, high-quality files help images appear for the right queries and improve accessibility.

## Embed images so Google can find them

- Embed images with standard HTML <img> elements and a src attribute, because Google finds images in the src of <img> (even inside <picture>) and does not index CSS background images.
- Do not rely on CSS background-image for content images that should appear in search; use <img> with alt text instead.
- Submit an image sitemap to expose images Google might not otherwise discover. <image:loc> may contain URLs from other domains, so CDN-hosted images are allowed.
- If you host images on a CDN, verify ownership of the CDN domain in Search Console so Google can report crawl errors.
- Use supported formats in the img src: BMP, GIF, JPEG, PNG, WebP, SVG and AVIF, and keep the file extension matching the file type.
- Use Data URI inlining sparingly, because it reduces HTTP requests but can considerably increase page size.

## Responsive images and speed

- When using srcset or <picture>, always include a fallback <img> with a src attribute, because some browsers and crawlers do not understand those attributes.
- Use srcset with sizes to offer different versions of the same image for different screen sizes.
- Use <picture> with <source> elements to serve newer formats (such as WebP or SVG) with graceful degradation, ending with an <img src> fallback.
- Provide sharp, high-quality images, because they appeal more to users in result thumbnails and can increase traffic.
- Apply current image optimization and responsive techniques, since images are often the largest part of page weight and slow pages down. Check performance with PageSpeed Insights.

## Influence the preview image

- Specify your preferred image through schema.org primaryImageOfPage (URL or ImageObject), an image property attached to the main entity via mainEntity/mainEntityOfPage, or the og:image meta tag, because Google's preview image selection is automated and these signals can influence it.
- Choose a preferred image that is relevant and representative of the page, and use high resolution when possible.
- Avoid generic images (such as a site logo), images containing text, or images with extreme aspect ratios as the preferred image.

## Filenames, alt text and surrounding content

- Place images near relevant text on pages relevant to the image subject, because Google uses page content, captions and image titles to understand an image.
- Use short, descriptive filenames (e.g. my-new-black-kitten.jpg) and avoid generic ones such as IMG00023.JPG, image1.jpg, pic.gif or 1.jpg. Consider automating naming for sites with thousands of images.
- When localizing images, translate the filenames too, and follow URL encoding guidelines for non-Latin or special characters.
- Always write alt text; it is the most important image metadata, helps Google understand the image, and improves accessibility for screen reader and low-bandwidth users.
- Write alt text that is useful, information-rich and in context of the page (e.g. 'Dalmatian puppy playing fetch' rather than just 'puppy'). Avoid keyword stuffing alt attributes, since it harms user experience and may be seen as spam.
- When an image is used as a link, remember its alt text acts as anchor text.
- For inline <svg>, provide an accessible name with a <title> element referenced via aria-labelledby.
- Reference the same image with a consistent URL across pages so Google can cache and reuse it, which helps with crawl budget.

## Page-level metadata and structured data

- Follow Google's title link and snippet guidelines for pages hosting images, because title and meta information feed the title link and snippet shown in results.
- Add structured data where applicable so images can appear in rich results with a badge in Google Images.
- Follow general structured data guidelines and those specific to your type, and include the image property, which is required for the badge and rich result eligibility in Google Images.

## Controls and testing

- To opt out of inline linking in Google Images, check the HTTP referrer on image requests and, for requests from a Google domain, reply with a 200 or a 204 with no content. Google will then show a crawl-time thumbnail, and this is not considered cloaking.
- To keep an image out of search results entirely, use the alternative blocking methods Google documents.
- Label pages appropriately for SafeSearch so Google understands the nature of your site and can apply filters when needed.
- Test content with an accessibility audit and a slow network connection emulator.

Source: https://developers.google.com/search/docs/appearance/google-images
