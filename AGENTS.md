# Instructions for AI assistants

This is a content site built with Astro and `@nichespur/kit`. You edit content and settings, not page code.

- Before writing or editing anything, read `node_modules/@nichespur/kit/docs/content-guide.md` (run `npm install` first if it is missing). It lists every collection, field and rule.
- Content lives in `src/content/`, affiliate links in `src/links.yaml`, settings in `site.config.ts`.
- Before launch, follow the "Before launch" checklist in that guide (read through About, Contact and the legal pages, add a contact address to Contact, and claim hands-on testing only where true).
- After every change, run `npm run build` and fix every error it reports before you finish.
