# My B.Sc. Study Space

A mobile-first B.Sc. Semester 1 study companion for the Kisan P.G. College (Autonomous), Bahraich syllabus — notes, quick revision, verified videos/PDFs, MCQs and previous-year papers in one fast Next.js app.

[![Live Demo](https://img.shields.io/badge/Live_Demo-bsc--pi.vercel.app-567748?style=for-the-badge)](https://bsc-pi.vercel.app/)
[![Run locally](https://img.shields.io/badge/Run_Locally-npm_run_dev-4A4743?style=for-the-badge)](https://github.com/Tauseef666-ctrl/bsc-companion#60-second-quickstart)
[![Report bug](https://img.shields.io/badge/Report_Bug-open_an_issue-B42318?style=for-the-badge)](https://github.com/Tauseef666-ctrl/bsc-companion/issues/new)

<p align="center">
  <img src="docs/screenshot.png" alt="My B.Sc. Study Space home screen above the fold on the live site" width="320" />
</p>

## Who it's for

- **B.Sc. Semester 1 students** at Kisan P.G. College (Autonomous), Bahraich, and anyone following the same NEP-2020 Semester 1 papers: Chemistry Major (`B020101T`), Environmental Science Major (`B150101T`), Psychology Minor (`A090101T`), Basic Computer Skills Minor (`I170101V`), and Co-curricular Food, Nutrition & Hygiene (`Z010101T`).
- **Self-revisers** who want a private, account-free study dashboard: progress, goals, bookmarks and theme are stored in the browser's `localStorage` only.
- **Contributors** adding verified notes, videos, PDFs, MCQs and previous-year papers to the missing topics.

## 60-second quickstart

Requires Node.js 18.17 or newer (Next.js 14 engine requirement). Uses the scripts defined in `package.json`.

```bash
git clone https://github.com/Tauseef666-ctrl/bsc-companion.git
cd bsc-companion
npm install
npm run dev
```

Open http://localhost:3000.

| Command         | What it does                         |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the Next.js development server |
| `npm run build` | Create an optimized production build |
| `npm run start` | Serve the production build           |
| `npm run lint`  | Run ESLint through `next lint`       |

There is no `typecheck` script in `package.json`; run `npx tsc --noEmit` for a full TypeScript check. Lint, typecheck and build pass on this commit.

## Features

- **Home dashboard** — overall topic progress, a "Continue learning" card, today's focus goals, per-subject progress and quick links to the Practical Notebook and Previous Year Papers.
- **Syllabus browser** — 5 Semester 1 subjects and 81 topics organized unit → chapter → topic, with Complete / Partial / Not built yet badges and per-topic navigation.
- **Chemistry study pack (25 topics complete)** — full notes, exam notes, important points, common mistakes, quick revision, 26 MCQs with explanations, 91 very-short/short/long exam questions, 33 YouTube lecture links (open in YouTube) and 28 notes/PDF links.
- **Environmental Science resources** — 3 open PDF/textbook links attached to the planned Environmental Science topics.
- **Verified PYQ library** — 19 previous-year paper PDF links for Semester 1 and Semester 2 (RMLAU paper family), plus external paper collections; links are dated as verified `2026-09-06` in `src/data/pyqs.ts`.
- **Search and saved topics** — search across topic titles, summaries, keywords, chapters, units, subjects and papers; bookmark topics to the Saved tab.
- **Study goals and progress** — add goals (with an optional subject filter), mark topics done, and see overall and per-subject progress. Everything persists locally in the browser.
- **Dark mode** — light/dark toggle that respects the system preference on first load.
- **Web app metadata** — `public/manifest.json` plus 192px and 512px icons for adding the site to a home screen.

### Current state

Chemistry is fully written. The other 56 topics have a syllabus skeleton (summary, keywords and reading list) and are marked **Not built yet** — the topic page shows empty states until notes are added. The Practical Notebook page is a placeholder awaiting experiment content. The data lives in `src/data/` as typed TypeScript.

## Tech stack

- [Next.js 14](https://nextjs.org/) (App Router) and React 18
- TypeScript 5
- Tailwind CSS 3.4
- `lucide-react` icons

## Contributing

Issues and pull requests are welcome. Start with [docs/GOOD_FIRST_ISSUES.md](docs/GOOD_FIRST_ISSUES.md) for five scoped starter tasks. Before opening a PR, run:

```bash
npm run lint
npx tsc --noEmit
npm run build
```

## Social preview

The 1280×640 repository banner is at [`docs/social-preview.png`](docs/social-preview.png). GitHub has no API for the repository social preview, so the owner needs to upload it manually under **Settings → General → Social preview**.

## If this helped

If this study companion saved you time, please **star the repo** so other students can find it: https://github.com/Tauseef666-ctrl/bsc-companion

## License

MIT — see [LICENSE](LICENSE).
