# LASUMSA Research &amp; Journal Club

Publication platform for the LASUMSA Research &amp; Journal Club, Lagos State
University College of Medicine.

Built as a scholarly archive rather than a student-association site. Content
lives in MDX files; there is no database and no admin panel.


## Stack

| | |
|---|---|
| Framework | Next.js 16 (App Router, TypeScript) |
| Styling | Tailwind CSS 4 (CSS-first `@theme`) |
| Content | MDX via `next-mdx-remote/rsc`, validated by Zod |
| Fonts | Newsreader + Inter, self-hosted at build time via `next/font` |
| Email | Resend, via a server action |
| Hosting | Vercel (or any Node host — `output: "standalone"`) |

## Commands

```bash
npm run dev        # dev server
npm run build      # production build — fails on invalid content
npm start          # serve the production build
npm run lint       # eslint
npm run typecheck  # tsc --noEmit
```

Two verification scripts, run against a live server:

```bash
node scripts/measure-js.mjs   # gzipped JS per route
node scripts/audit.mjs        # heading outline, alt text, labels, lang
```

## Publishing an article

Create `content/articles/2026-10-your-topic.mdx`, fill in the frontmatter, push.
That is the whole workflow. Full field reference and house style:
[`content/README.md`](content/README.md).

An invalid article **fails the build** with the file path and every problem
listed, so a broken article can never ship.

##
**

## Structure

```
app/
  page.tsx                     home
  journal-club/
    page.tsx                   full archive
    year/[year]/               per-year archive (static)
    [slug]/                    article — the main template
  annual-journal/
    page.tsx                   all volumes
    [year]/                    one issue: cover, contents, editorial
  research/ resources/ about/ contact/
  sitemap.ts robots.ts opengraph-image.tsx
content/
  articles/*.mdx               monthly appraisals
  journal/<year>/              annual volumes
  schema.ts                    Zod contracts
lib/
  site.ts                      name, nav, pillars, process
  content.ts                   loaders
  research.ts                  research records
components/
  site-header.tsx site-footer.tsx mobile-nav.tsx
  editorial.tsx article-row.tsx mdx.tsx hero-figure.tsx wordmark.tsx
```
