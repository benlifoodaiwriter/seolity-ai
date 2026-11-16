---
title: Introduction to Product structured data
lang: en
topic: product
tags: product, schema, ecommerce, merchant-listings, product-snippets, merchant center
sources: https://developers.google.com/search/docs/appearance/structured-data/product
updated: 2026-11-16
generated: knowledge-builder
---

# Introduction to Product structured data

Product structured data lets Google show richer product information such as price, availability, ratings, shipping and returns in Search, Google Images and Google Lens. Choosing the right markup type and providing as much accurate product data as possible increases eligibility for these enhancements.

## Choosing the right markup type

- Use product snippets markup on product pages where people can't directly purchase the product (for example, editorial product review pages), because it offers more options for review information such as pros and cons.
- Use merchant listings markup on pages where customers can purchase products from you, because it supports detailed product information such as apparel sizing, shipping details and return policy information.
- Review both features before deciding on markup. They overlap, and each has its own enhancements; the more properties you can add, the more enhancements your page can be eligible for.
- Add the required merchant listing properties on purchasable product pages, because this generally makes the pages eligible for product snippets as well.

## Product variants

- If you offer variants of a product, add product variant structured data so Google can understand which products are variations of the same parent product.
- Apply variant markup with either product snippets or merchant listings, since both support product variants.

## Business-level policy markup

- Add structured data describing your ecommerce business policies, nested under Organization markup, in addition to markup for individual products.
- Use merchant return policy markup to specify the return policy (or policies) for your business.
- Use Loyalty Program markup to specify the loyalty program you offer.

## Maximizing rich result enhancements

- Provide as much rich product information as you have, without worrying about which exact experience will use it, because enhancements are shown at the discretion of each experience and may change over time.
- Include customer reviews and ratings to enhance the appearance of your search result.
- Identify pros and cons in the product review description so they can be highlighted in search results.
- Share shipping costs, especially free shipping, so shoppers understand the total cost.
- Provide availability data so customers know when a product is in stock.
- Share return information such as the return policy, fees involved in returns and the number of days customers have to return a product.
- Do not rely on price drop display: Google computes price drops by observing price changes over time and does not guarantee they are shown.

## Supplying product data to Google

- Provide product data through Product structured data on your pages, through Google Merchant Center feeds with free listings opted in, or both.
- Use both on-page structured data and a Merchant Center feed where possible, because this maximizes eligibility for experiences and helps Google understand and verify your data.
- Keep feed and page data consistent, since some experiences combine both sources; for example, product snippets may use feed pricing when price is missing from on-page structured data.
- Consult the Google Merchant Center feed documentation for additional feed attribute recommendations and requirements, and its data and eligibility requirements for the Google Shopping tab.

Source: https://developers.google.com/search/docs/appearance/structured-data/product
