# jamietreyvaud.com: guide for Claude

Jamie Treyvaud's UX/UI design portfolio. Read this before changing anything.

## How the site goes live

- Hosted on Netlify, deploying from GitHub. **Anything merged into `main` goes live.**
- Never push directly to `main`. Make every change on its own branch and open a pull request.
  Netlify builds a deploy preview for the pull request, so Jamie can check the change before merging.
- Jamie reviews and merges. Don't merge on Jamie's behalf unless asked.

## Stack

- Vite + React 19 + React Router 7, styled with Tailwind CSS 3 (`tailwind.config.js`), dark/light mode via `class`.
- Fonts: Inter (sans), Playfair Display (serif/display), Mozilla Headline (headline).
- Commands: `npm ci`, `npm run dev`, `npm run build` (output in `dist/`), `npm run lint`.
- Run `npm run build` before opening a pull request. A warning about chunks over 500 kB is expected.

## Where content lives

Most updates are text and images, not code.

| What | File |
| --- | --- |
| Hero heading / intro | `public/content/hero-header.md`, `public/content/hero-content.md` |
| About section | `public/content/about.md` |
| Footer links | `public/content/footer.md` |
| Case studies | `public/content/case-studies/<slug>.md` |
| Images | `public/images/` (case study images in `public/images/case-studies/<slug>/`) |
| Résumé | `public/images/Jamie-Treyvaud-Resume.pdf`, page in `src/pages/ResumePage.jsx` |

Case study files start with frontmatter:

```markdown
---
title: Xero Go App
createdAt: 2025-05-26
coverImage: /images/case-studies/xero/cover.png
tileImage: /images/case-studies/xero.png
link: https://www.figma.com/
---
```

The body is markdown, and raw HTML is allowed (rendered with `rehype-raw`).

## Adding or removing a case study

The list of case studies is hard-coded, so a new markdown file alone won't show up. Update all of these:

1. Add `public/content/case-studies/<slug>.md` and its images.
2. Add the slug and file path to the case study lists in `src/pages/HomePage.jsx` (two lists) and `src/pages/WorkCaseStudyPage.jsx`.

## Conventions

- Keep Jamie's voice and Australian spelling in written content.
- Compress images before adding them (see `VIDEO_OPTIMIZATION_GUIDE.md` for video).
- Don't commit `.env.local`; Google Analytics setup is in `GOOGLE_ANALYTICS_SETUP.md`.
