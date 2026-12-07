---
title: Welcome to your new site
description: This sample article explains how your site is organised and how to replace the starter content with your own reviews and guides.
author: editorial-team
publishedAt: 2026-12-05
category: Getting started
sample: true
---

This is sample content. Because it is marked `sample: true`, it carries `noindex`, it is left out of the sitemap and RSS feed, and it shows a "Sample content" banner. The build also prints a warning while any sample content is left.

## How your content is organised

Everything you publish lives in `src/content/`:

- `articles/` for guides and how-tos, published at `/<slug>/`
- `reviews/` for single-product reviews, at `/reviews/<slug>/`
- `comparisons/` for head-to-head comparisons, at `/compare/<slug>/`
- `roundups/` for "best of" lists, at `/best/<slug>/`
- `products/` for the products your reviews, comparisons and roundups refer to
- `authors/` for author profiles
- `pages/` for about, contact and legal pages

Affiliate links go in `src/links.yaml`, and site-wide settings such as the name, theme and accent colour are in `site.config.ts`.

## Replacing the starter content

1. Edit the author in `src/content/authors/` so it describes you.
2. Add your real products to `src/content/products/` and their affiliate links to `src/links.yaml`.
3. Write your first review, comparison or roundup.
4. Delete this article, the sample review and the sample product.
5. Read through the about, contact and legal pages and make them yours.

If you write with an AI assistant, point it at `AGENTS.md`. It links to the full content guide, which lists every field and rule.

## Checking your work

Run `npm run build`. If a file has a missing or wrong field, the build stops and names the file and the field to fix.
