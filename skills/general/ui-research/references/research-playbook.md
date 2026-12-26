# UI Research Playbook

Operational detail for `ui-research`. The `SKILL.md` holds the required order;
this file holds checklists and formats.

## 1. Inspection checklist

Read only what the screen needs, but read it all before asking anything:

- [ ] Request: what screen/component, what problem, what output the user wants.
- [ ] Route and page entry (`page.tsx`, layout, route segment).
- [ ] Current component(s): controls, labels, states, breakpoints, theme.
- [ ] Data shape: displayed fields, available values, counts, empty state.
- [ ] Current behavior: URL/query model, actions, filters, sorting, apply step.
- [ ] `docs/project.json`, `docs/design/`, token and stylesheet files.
- [ ] Locale and direction: language, RTL/LTR order, translation keys.
- [ ] Existing research/design artifacts to avoid duplicating.
- [ ] Runtime command and whether the app can start locally.

Record the facts as short bullet points with `path:line` references. These
become the fit criteria for every reference later.

## 2. Grilling round shapes

Ask with the `question` tool, following `grilling`. First-round questions only
cover decisions the repository cannot answer:

- Reference count: "How many external reference screenshots should I collect?"
  Recommended option first (e.g. `6 references (Recommended)`, `10 references`,
  `12 references`).
- Scope: target screen/component if the request does not name it.
- Data and states that must be represented by the samples.
- Locale/direction or platform constraints not already fixed by the project.
- Viewport/theme to use for captures.
- References or patterns to avoid.

Each question states why it matters and puts the recommended answer first.
Wait for answers before the next round; do not blend rounds into one wall of
questions.

## 3. Search and capture recipe

1. Build queries from project facts, for example:
   `<component> UI examples <locale> <direction> <year>`,
   `<industry> <page> filters active chips horizontal toolbar`,
   `Shopify Dawn filters demo`, `<regional storefront> category filters`.
   Use the locale term when the project is RTL so regional references appear.
2. Shortlist candidates with `websearch` first; snippets are cheap. Only open
   URLs that look like real matches.
3. Capture with the lowest-token option:
   - Preferred: a headless Playwright script run through `shell`. Visit the
     shortlist in one script, dismiss cookie banners, open the target state,
     save PNGs to `raw/` and crops to `samples/`, and print only a compact
     status list. If a direct import fails in a pnpm project, resolve
     `playwright` under `node_modules/.pnpm/.../node_modules/playwright`.
   - Or `browse.screenshot` with `path` (saved to disk, no image returned) and
     `browse.snapshot` for a compact outline.
   - Or `browser` tools when the in-app browser is needed for an interactive
     page.
4. Capture full page and target region. Verify cheaply (non-zero size,
   expected dimensions, not blank); retry with another click/wait if the
   target is covered or closed.
5. Accept only candidates that match the confirmed constraints; log the
   source URL and a one-line pattern note per accepted reference.
6. Stop once the accepted count reaches the user's limit.
7. For the local baseline: start the dev server, capture the screen, then stop
   the process you started.

Do not read raw captures into context one by one. Read the final contact
sheet, the gallery preview, and the 3–4 chosen close-ups; inspect a raw file
only when its card looks wrong.

## 4. Image and gallery format

- `raw/<name>.png` — untouched full capture.
- `samples/<nn>-<name>.png` — focused crop, numbered `01`, `02`, ...
- `contact-sheet.png` — **the returned showcase image**: a readable 3-column
  card grid (for example 2400px wide) with a title, a subtitle
  (`<N> captured references · <locales/directions> · <date>`), and a small
  project/area label. Each card shows a cropped screenshot of the reference
  region (not a tiny full-page thumbnail), the source/site name, a short fit
  badge (`Baseline`, `Closest match`, `RTL sidebar`, ...), and a one-line
  pattern summary. Put the current baseline first and include every accepted
  reference; keep cards and text legible at normal width.
- `index.html` — one card per reference containing:
  - screenshot (linked to the sample),
  - site name and pattern summary,
  - fit note referencing the project's actual controls/data,
  - clickable source URL.
- `README.md` — takeaway paragraph, best structural/visual match, artifact
  list, and sources.

Check output files after writing: non-zero size, expected dimensions, readable
capture, no cookie banner or blank frame, and every reference present on the
contact sheet. Inspect the contact sheet and gallery preview visually before
presenting, then embed `contact-sheet.png` first in the reply.

## 5. Persisting the result in the repo

Before replying, save the finished board in the project repository:

1. Confirm the folder uses the project's tracked research location
   (`docs/research/ui/<slug>/` unless the project already has one).
2. Run `git check-ignore -v docs/research/ui/<slug>/`; empty output means git
   can track it. If it is ignored, add a narrow negation for the folder in
   `.gitignore` and include that change in the commit.
3. Confirm `README.md`, `index.html`, `contact-sheet.png`, `samples/`, and
   `raw/` exist and are non-empty.
4. Stage only the research folder (plus `.gitignore` only if changed) and
   commit on the worktree branch, for example:
   `docs(research): add <slug> UI research`.
5. Never leave captures only in `/tmp` or the chat, and never push or merge
   without explicit user approval.

## 6. Final reply shape

- Embed `contact-sheet.png` first as the single image showcasing all collected
  sources, then 3–4 close-ups of the strongest matches.
- Numbered ranking: `<name> — <best fit reason>` plus source URL.
- One short paragraph: what this means for the current screen, citing the
  current component with `path:line`.
- Artifact paths: `index.html`, `contact-sheet.png`, `samples/`, `raw/`.
