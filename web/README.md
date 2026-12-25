# bryan.dev — Milestone 1 design preview

Run from this directory:

```sh
npm install
npm run dev
```

Open the local URL printed by Astro. `npm run build` generates `dist/`; `npm run preview` serves that output.

The current implementation is a local design draft, with home, project listing, two case-study drafts, notes, résumé placeholder, and 404 pages. Content has not been approved for publication. All pages carry a preview notice and noindex metadata. The résumé PDF and deployment are still pending.

Project cards and detail pages share `../content/projects.json`. Layout and appearance live in `src/layouts/Layout.astro` and `src/styles/global.css`. Theme defaults to the operating system; an explicit appearance selection is saved locally. The site remains readable without JavaScript, using the light palette. Web fonts use Google Fonts with local system fallbacks.

Do not copy `.local/` into the public build or deployment. Public content should consist only of reviewed exports. No private career evidence is imported by this frontend.
