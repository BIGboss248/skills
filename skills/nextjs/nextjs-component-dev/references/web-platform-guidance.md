# Modern Web Platform Guidance

Platform-first lookup for components: find the native HTML/CSS/JS pattern before
reaching for a library, then translate it into this skill's React, RSC, and token
rules. Source: [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance),
209 guides stewarded by the Chrome, Edge, Firefox, and MDN teams.

## When the lookup runs

| Component surface | Query |
| :--- | :--- |
| Modal, drawer, sheet, confirm | `light dismiss dialog` |
| Menu, dropdown, tooltip, hovercard | `popover` · `anchor positioning` |
| Accordion, disclosure, tabs, details | `details` · `tabs` |
| Custom select, combobox, slider, switch | `select` · `slider` · `switch` |
| Carousel, snap list, sticky header | `carousel` · `scroll snap` · `sticky` |
| Theme switch, route or hero reveal | `view transitions` · `entry exit animation` |
| Card or section that reflows by width | `container queries` · `responsive design` |
| Any form field | `form` + the field's own guide (`validation`, `autofill`) |
| Above-the-fold image, heavy section | `image priority` · `content visibility` |
| Day/night asset pair | `dark mode` · `color scheme` |

Skip it for pure structure moves, copy edits, prop threading, or anything already
covered by a reference in this skill.

## The two-step lookup

```sh
npx -y modern-web-guidance@latest search "light dismiss dialog"
npx -y modern-web-guidance@latest retrieve "light-dismiss-a-dialog"
```

- On Windows use `npx.cmd`; with pnpm use `pnpx modern-web-guidance@latest <cmd>`.
  Requires Node 22+.
- Query rules: 2–5 words, one capability, no framework, library, or app nouns.
  Name the UI primitive, not the intent ("confirm dialog", not "confirm delete").
- Empty or unrelated results: rephrase once with the concrete primitive
  (`dialog`, `popover`, `table`, `form`), then proceed without a guide.
- Cost ceiling per component: 2 searches, 2 retrieves. A retrieve above ~9.5 KB
  writes a temp file — read that path with the file reader, never `cat` it.

**Offline fallback.** The corpus lives in the installed skill at
`%USERPROFILE%\.agents\skills\modern-web-guidance\guides\`, mirrored in this vault
at `skills/general/modern-web-guidance/guides/`. Grouped by discipline
(`css/`, `forms/`, `html/`, `js/`, `ui-atoms/`, `ui-behaviors/`,
`ui-components/`, `performance/`, `accessibility/`, `visual-design/`, …) with one
file per guide slug. Search the folder, then read the matching file in full. It is
a snapshot: say which version answered if the CLI was unreachable.

## Translating a guide into this skill

| Guide shows | Write instead |
| :--- | :--- |
| `<dialog>` + `showModal()` | `useRef<HTMLDialogElement>` in a `'use client'` leaf, call in the open handler |
| `closedby`, `popover="hint"`, `commandfor`, `switch`, `interestfor` | spread-cast `{...({ closedby: 'any' } as Record<string, unknown>)}` — keep the attribute, never merge `@types/react` |
| `anchor-name: --tip` | per-instance name from `useId()`, applied as `[anchor-name:--tip-<id>]` |
| `:root { … }`, `@starting-style { … }` | top-level `app/globals.css`, never scoped or nested inside a component |
| `window`/`document` listeners | `useEffect` in a client leaf; never touch `window` at module scope |
| Worker, WASM, heavy library | `await import(...)` inside the handler |
| Polyfill | bare dynamic import in an effect; never copy files out of `node_modules` |
| `field-sizing: content` | `[field-sizing:content]` with the `rows` fallback kept |
| `rgba()` / `oklch()` literal | `bg-background`, `text-foreground`, `border-border`, or `color-mix(in oklch, var(--token) 40%, transparent)` |
| `margin-left`, `left: 0` | `ms-*`, `start-0` |
| `fetchpriority` | `fetchPriority` on `next/image`; `priority` on the single LCP asset only |
| Entry animation on first paint | allowed, but the content must still stream server-side — never gate it behind JS to animate |

## Precedence when a guide disagrees with this skill

1. Semantic tokens beat literal colors.
2. Logical properties beat physical ones.
3. Skeleton and streaming rules beat any animation recipe: an entry effect must
   not delay content or shift layout.
4. Accessibility wiring from the guide always survives translation — roles,
   `aria-*`, keyboard handling, focus return.
5. `prefers-reduced-motion` is required for every scroll, parallax, or transition
   recipe.

## Browser support policy

- Default: Baseline **widely available** — ship it without a fallback.
- Not yet Baseline widely available: ship the guide's fallback or drop the
  feature, and record which in the summary.
- A browser policy in `docs/project.json` overrides the default.
- No polyfill heavier than about 20 lines without asking the user first.

## Done

A component that consulted a guide states one line: the guide id and the
translation decision (feature kept or fallback used). Do not paste the guide into
the reply.
