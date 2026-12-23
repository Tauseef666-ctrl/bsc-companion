# Good first issues

Five scoped starter tasks for contributors. Every claim below matches the current code; open an issue (or comment on an existing one) before starting larger content work.

## 1. Replace the video thumbnail `<img>` with `next/image`

- **Where:** `src/app/topic/[slug]/page.tsx`
- **Why:** `npm run lint` passes with one `@next/next/no-img-element` warning for the YouTube thumbnail. `next.config.mjs` already allows `i.ytimg.com` remote images.
- **Task:** Swap the `<img>` in the video card for `next/image` while keeping the 16:9 thumbnail, `alt={v.title}`, `loading="lazy"` behaviour and the play-button overlay.
- **Done when:** `npm run lint` exits with no warnings, `npx tsc --noEmit` and `npm run build` pass, and a Chemistry topic's **Videos & PDFs** tab still renders its thumbnails.

## 2. Add a `typecheck` npm script

- **Where:** `package.json`, `README.md`
- **Why:** The repo documents `npm run lint` and `npm run build`, but type checking currently needs `npx tsc --noEmit` because there is no `typecheck` script.
- **Task:** Add `"typecheck": "tsc --noEmit"` to `scripts` and mention it in the README commands table.
- **Done when:** `npm run typecheck` exits 0 on the current code and the README lists the script.

## 3. Complete one Environmental Science topic

- **Where:** `src/data/env-science/env-science-s1.ts`
- **Why:** 14 Environmental Science topics currently use `status: MISSING` and show "content coming" empty states. Picking one topic is a contained, factual content contribution.
- **Task:** Choose one planned topic, replace `MISSING` with `AVAILABLE` (`COMPLETE` in the data helpers), and add `fullNotes` blocks plus `quickRevision`, `examNotes`, `importantPoints` and `commonMistakes` following the shape used in `src/data/chemistry/chemistry-s1.ts`. Keep every claim tied to the KDC syllabus and add sources for any new links.
- **Done when:** The topic page shows the new notes and revision text with a **Complete** badge, `npx tsc --noEmit` and `npm run build` pass, and no unverified links were added.

## 4. Search inside full notes

- **Where:** `src/data/index.ts` (`searchTopics`)
- **Why:** Search currently matches title, summary, keywords, chapter, unit, subject and paper, but not the text people read in the notes.
- **Task:** Include the text of `fullNotes`, `examNotes`, `quickRevision`, `importantPoints` and `commonMistakes` in the search haystack, keeping the existing 30-result cap and case-insensitive substring matching.
- **Done when:** A query that appears only inside a Chemistry topic's `fullNotes` paragraph returns that topic, existing queries such as `dipole moment` still return the same results, and `npx tsc --noEmit` plus `npm run build` pass.

## 5. Add accessible labels to the bottom nav and search input

- **Where:** `src/components/BottomNav.tsx`, `src/app/search/page.tsx`
- **Why:** The active bottom-nav tab is indicated only visually and the search input relies on its placeholder. Screen-reader users do not get an explicit active-page or field label.
- **Task:** Add `aria-current="page"` to the active tab link, an accessible name for the navigation landmark if needed, and a proper label (for example via `aria-label` or a visually hidden `<label>`) for the search input. Keep the visual design unchanged.
- **Done when:** A browser accessibility snapshot announces the navigation, the current page and the search field, `npm run lint` is clean, and `npx tsc --noEmit` plus `npm run build` pass.
