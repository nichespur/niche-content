# Your NicheSpur content site

A review and buying-guide site built with [Astro](https://astro.build) and `@nichespur/kit`. NicheSpur created this repository for you and deploys it to your own Cloudflare account.

## What to edit

- `site.config.ts`: site name, address, theme, accent colour and fonts.
- `src/content/`: your articles, reviews, comparisons, roundups, products, authors and pages.
- `src/links.yaml`: your affiliate links. Content links to them as `/go/<id>`.
- `public/`: images and other static files (the kit generates a favicon; add `public/favicon.svg` to use your own). A file at `public/images/photo.jpg` is used as `/images/photo.jpg`.

The pages, sitemap, robots.txt, RSS feed and structured data all come from the kit, so there is no page code to maintain.

The full content guide, with every field and rule, is in `node_modules/@nichespur/kit/docs/content-guide.md` after `npm install`. If you write with an AI assistant, it will find it through `AGENTS.md`.

## Starter content

The welcome article, the example review and the example product are samples. Samples are hidden from search engines and the build warns while any are left. Replace or delete them before you launch, and read through the about, contact and legal pages.

## Working locally (optional)

You need Node.js 22.23.4 or later.

```sh
npm install
npm run dev     # preview at http://localhost:4321
npm run build   # checks every content file; fix any error it prints
```

## Publishing

- Every push to `main` is deployed to your live site after NicheSpur checks it.
- Every pull request gets its own preview address, posted as a comment on the PR. **Preview addresses are public** and are never indexed by search engines. Do not put anything private in a preview.
- You do not need to set any Cloudflare secrets: NicheSpur has added them to the repository. The deploy workflow reads NicheSpur's address from the repository variable `NICHESPUR_URL`; do not delete it.
