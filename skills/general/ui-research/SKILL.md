---
name: ui-research
description: >-
  Research and screenshot real UI references for a project screen or component,
  then save the board in the project repository. Use when the user asks for UI
  samples, UI research, design inspiration, or "show me how others do this"
  for a screen.
---

# UI Research

How a request for UI samples becomes a reviewed board of real screenshots that
fit the current project and is committed under `docs/research/ui/<slug>/`. This
skill inspects, interviews, captures, and presents references only — it does
not implement UI.

## Preconditions

- Load `grilling` before asking the user anything.
- Load `browse` before calling browse tools, or `browser` before calling
  browser tools.
- A reference is a real screenshot of a real live page. Never generate or
  synthesize a reference image.

## 1. Inspect first — gather every fact the project already answers

- Read the request, then inspect the relevant route, component, styles, and
  content/data model before asking the user a single question.
- Check `docs/project.json`, design tokens, current components, routes, locale
  and direction (RTL/LTR), theme, breakpoints, existing `docs/research/` or
  `docs/design/` artifacts, and the project's dev command.
- Write down the concrete facts the UI is supposed to show: what the section
  displays, its fields, states, controls, and current layout, with `path:line`
  references.
- If the app can run locally, start it and capture the **current UI** as the
  baseline. Stop the server you started when done.
- Only after that list what is still genuinely unknown.

## 2. Grill the user for what inspection could not answer

- Run `grilling` in adaptive rounds through the `question` tool, never as
  Markdown prose questions. Put the recommended answer first, ending its label
  with `(Recommended)`.
- The **reference count is the user's decision and is a hard gate**. Ask how
  many external references to collect before starting web capture, offering a
  small recommended default (for example 6, with 10 or 12 as alternatives). The
  local current-UI baseline is extra and labelled `Baseline`; do not count it
  toward the limit unless the user says so.
- In the first round also settle anything missing about: target screen or
  component, the data fields it must show, required states, locale/direction,
  viewport and theme, and which references to avoid.
- Ask only the current frontier. Stop asking when nothing is left unknown.

## 3. Search cheaply and capture to disk

- Synthesize search queries from the inspected project facts, the request, and
  the user's answers. Use `websearch` to shortlist candidate URLs first; it is
  text-only and cheap. Do not open pages just to judge whether they match.
- Capture with the lowest-token tool available:
  1. **Bulk script through `shell`** (preferred): one headless Playwright script
     visits the shortlisted URLs, dismisses cookie banners, opens the target
     menu/panel, saves full raw PNGs and focused crops directly to disk, and
     prints only a compact status list. Never print image bytes or full HTML.
  2. **`browse.screenshot` with `path`**: writes the image to disk instead of
     returning it to context. Use `browse.snapshot` for a compact page outline.
  3. **`browser` tools** only for interactive pages where the in-app browser is
     needed, or as the last fallback.
  Use `webfetch` only for static text pages; it is not visual proof.
- Capture both a full-page view and a focused view of the relevant region.
  When a pattern lives in an open menu, drawer, or panel, open it and capture
  that state too.
- Before screenshotting: wait for load, dismiss cookie/consent overlays when
  they cover the target, and verify the intended section is actually visible.
  Retry once if the capture shows a modal, empty skeleton, or wrong page.
- Record for every accepted reference: name, source URL, one-line pattern
  summary, and one-line fit note against the current setup.
- Stop at the agreed reference count. Extra candidates stay out of the final
  board; if a candidate fails, note it and replace it without increasing the
  limit.

## 4. Organize the evidence

Default folder: `docs/research/ui/<slug>/`, unless the project already has a
research location.

```text
docs/research/ui/<slug>/
├── README.md          # takeaway, artifact list, sources
├── raw/               # untouched full captures
├── samples/           # focused crops used on the board
├── index.html         # gallery: image, pattern, fit note, source link
└── contact-sheet.png  # every collected reference visible at once
```

- Write captures directly into `raw/`; never paste base64 or dump page HTML
  into context.
- Crop the filter/component region into `samples/` only where it makes the
  detail readable; keep the raw page.
- Build `contact-sheet.png` as the **showcase image** returned to the user:
  a 3-column card grid with a title and subtitle
  (`<N> captured references · <locales/directions> · <date>`). Each card shows
  a readable cropped screenshot, the source/site name, a short fit badge
  (`Baseline`, `Closest match`, `RTL sidebar`, ...), and a one-line pattern
  summary. Include the baseline first and **every** accepted reference; no
  source may be missing or unreadable. Keep full URLs in `index.html` and the
  reply, since a PNG is not clickable.
- Build `index.html` with one card per reference: screenshot, name, pattern
  summary, fit note, and clickable source URL.
- Verify capture files cheaply with a script (non-zero size, expected
  dimensions, no blank frame). Then read only `contact-sheet.png`, the gallery
  preview, and 3–4 key crops yourself before presenting. Read a raw capture
  only when a card looks wrong; a file that is blank, broken, or shows a cookie
  wall is not evidence.
- Keep the user's original wording and locale in the fit notes (for example
  RTL layout order).

## 5. Save the result in the repo

- Keep every artifact in the project's research folder
  (`docs/research/ui/<slug>/` by default), never only in `/tmp` or the chat.
- Check that git tracks the folder:
  `git check-ignore -v docs/research/ui/<slug>/` must print nothing. If it is
  ignored, add a narrow negation for that folder to `.gitignore` so the
  research is saved instead of silently dropped.
- Confirm `README.md`, `index.html`, `contact-sheet.png`, `samples/`, and
  `raw/` exist and are non-empty, then stage only the research folder (plus
  `.gitignore` if changed) and commit on the worktree branch with a
  Conventional Commit such as `docs(research): add <slug> UI research`.
- Do not push or merge without the user's explicit approval; stop after the
  commit and report its hash.

## 6. Show the user all collected references

- Return `contact-sheet.png` in the reply as the **first embedded image**, so
  one image showcases every collected source at once. Then embed 3–4 close-ups
  of the closest matches.
- Rank the references by fit to the current setup in plain language, and state
  the strongest structural and visual match. Name what to borrow and what to
  avoid.
- Link the source URL for each ranked reference, and give the paths to
  `index.html`, `contact-sheet.png`, `samples/`, and `raw/`.
- Keep the reply short; details live in the gallery and README.

## Definition of Done

- [ ] Project was inspected before any question was asked, with facts cited.
- [ ] Missing decisions were grilled through the `question` tool, in rounds.
- [ ] The reference count was chosen by the user.
- [ ] Exactly that many accepted external references were captured, plus the
      baseline if available.
- [ ] Every reference has a real screenshot, source URL, pattern note, and fit
      note.
- [ ] `raw/`, `samples/`, `index.html`, `contact-sheet.png`, and `README.md`
      exist and were inspected.
- [ ] Artifacts are saved in the repo under `docs/research/ui/<slug>/`, not
      gitignored, and committed on the worktree branch.
- [ ] `contact-sheet.png` showcases every collected source in a readable card
      grid and is embedded first in the final reply.
- [ ] The final reply embeds the showcase image and key close-ups and ranks
      the best fits.

## Edge Cases & Common Mistakes

- **Asking before looking**: never ask data, routes, or locale questions the
  repository already answers.
- **Skipping the count**: without a confirmed limit the research sprawls. Ask
  the count and stop at it.
- **Search results as samples**: screenshot the real destination page, not a
  search-results list or an AI-generated mock.
- **Cookie wall or closed menu**: wait, dismiss, open the needed state, then
  re-shoot and inspect.
- **Generic gallery**: a pile of screenshots without fit notes and sources does
  not answer the user's setup.
- **Synthetic references**: never generate images for references; only capture
  existing live UI.
- **Image-heavy capture**: returning every raw screenshot to context burns
  tokens. Save captures to disk and only read the final board and key crops.
- **Unverified output**: inspect the contact sheet, gallery preview, and key
  crops before showing them.
- **Untracked evidence**: a finished board left untracked, only in `/tmp`, or
  hidden by `.gitignore` is not saved. Add a narrow ignore exception and commit
  the research folder on the worktree branch.
- **Incomplete showcase image**: the returned board must include every
  collected source, legible crops, source names, and pattern notes — not tiny
  unreadable full-page thumbnails or a partial selection.
- **Leftover processes**: stop any dev server you started and close browser
  tabs you no longer need.

## References

- [Research playbook](./references/research-playbook.md) — inspection
  checklist, question shapes, capture recipe, and gallery format.
