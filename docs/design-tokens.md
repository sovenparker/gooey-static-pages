# Design tokens

The design system is **GAIDS**, in Figma (file `7wRztN1MVtGDdox6PfctVs`). It is the source of truth for every value;
`GAIDS guidelines.md`, at the root of this repo, says how to use it. `src/styles/tokens.css` carries it for these pages:

- **Primitives** are GAIDS's full colour ramps (`--gooey-teal-50` to `-950`, and so on). Use one directly only in
  artwork: SVG shapes, chart and illustration fills.
- **Semantic tokens** (`--gooey-ink`, `--gooey-brand-teal`) are for all text and UI. Each points at a primitive and
  never holds a hex of its own.
- **Names:** a token that gooey-server (the main Gooey.AI app) also has keeps the server's name, so it means the same in
  both repos. Anything newer takes its GAIDS name. A full rename to GAIDS's names waits for gooey-server.

How to write CSS with them is in AGENTS.md, section 7, and `scripts/check_tokens.py` enforces it on every page built
with Astro. The decisions behind the values, with the old ones, are in `design-handoff/token-decisions.md`
(2026-12-17).

## Where gooey-server is behind GAIDS

These pages have GAIDS's value; gooey-server's `master` doesn't yet. "Sync" is its unmerged Figma sync (commit
`df90cf77`, GooeyAI/gooey-server#1258).

| Token | GAIDS, and here | gooey-server `master` | In the sync |
|---|---|---|---|
| `--gooey-ink-muted` | `#565a66` | `#4b587a` | yes |
| `--gooey-line-soft` | `#e0e1e5` | `#e6e6e6` | yes |
| `--gooey-line-default` | `#d1d3d9` | `#d9d9d9` | yes |
| `--gooey-radius-sm`, `--gooey-radius-md` | 12px, 16px | 10px, 12px | yes |
| `--gooey-ok-wash` | `#e6f2f0` | `#eaf6ee` | yes |
| `--gooey-text-tertiary`, `--gooey-shadow-overlay` | `#717580`, `0 1px 5px` at 10% black | none | yes |
| `--gooey-line-strong` | `#8c8f99` | `#b9b9b9` | **no** |
| `--gooey-danger` | `#c11417` | `#c0392b` | **no** |
| `--gooey-warn` | `#a36100` | `#f0a020` | **no** |
| `--gooey-scrim` | ink at 50% | ink at 30% | **no** |
| `--gooey-control-height` | 36px | 40px | **no** |
| Brand teal | `--gooey-brand-teal` `#00665c` | `--gooey-brand` `#027d70` | **no** |
| Hover tint | `--gooey-bg-hover` `#f0eeeb`, warm | `--gooey-surface-200` `#f1f2f4`, cool | **no** |
| Primitive ramps; `--gooey-brand-blue`, `--gooey-bg-input`, `--gooey-text-inverse`, `--gooey-run-error-bg`, `--gooey-run-error-line`, `--gooey-space-half`, `--gooey-text-h3`, `-h1`, `-display`, `--gooey-tracking-display` | in GAIDS | none | **no** |

## Values that stay literals

GAIDS's space scale stops at 24px (space/6) on purpose, and larger values stay literals. Each is listed, with its
reason, in `EXCEPTIONS` in `scripts/check_tokens.py`:

| Where | Value | Why |
|---|---|---|
| MegaMenu | 32px after the logo, 32px panel padding, 0.06em eyebrow tracking | as drawn in Figma |
| Footer | `padding: 54px var(--pad-x) 64px`, `margin-top: 32px`, `padding-top: 22px` | sovereignty's footer spacing |
| digital-public-good | `gap: 32px` (stacked columns on tablets) | past the top of the scale |
| lokalibrary, language-evaluation, ecocost, research | hero top padding `80px` | the hero starts 80px from the page top on every ported page (decided 2026-12-16) |
| language-evaluation | theory timeline: indent 64/48px, line at 19/15px, icons at -64/-48px | icon, line and indent must line up (decided 2026-12-16) |
| language-evaluation | lightbox close button at `-18px`/`-14px` | it sits on the image's corner (decided 2026-12-16) |

## Not on tokens yet

- **The hand-written pages (sovereignty, rural-journalism) and the generated paper pages** keep their own `:root` copy
  of the primitives and semantic tokens they use, with the same values, and raw values beside them, such as title
  sizes above Display. `check_tokens.py` covers each as it moves to Astro.
- **The language and model pages:** `language/assets/language-page.css` redefines ink, ink-muted, ink-soft,
  line-default, line-soft, surface-50/100/200, blue and blue-soft with its own Figma frame's values, and has mint, yellow
  and lilac of its own. Its `--gooey-teal` is GAIDS's brand teal. The rest moves to the shared values in Phase 7
  (docs/astro-migration.md, Phase 2 decision 3).
- **The older header** (`scripts/site_header.py`): 26px padding, 14px and 15px text, a 12px radius, a translucent
  background. It is pasted into pages that don't load `tokens.css`; each page leaves it for the MegaMenu, which is on
  tokens, when it moves to Astro.

## The MegaMenu

The MegaMenu (`src/components/Header.astro`, `src/components/MegaLink.astro`) has Figma's value for every colour, size,
space, radius and shadow. Two names to know when reading the Figma file: its text/secondary is `--gooey-ink-muted`, and
its bg/selected is `--gooey-row-selected`. The dimmed page behind an open panel is `--gooey-scrim` at 35%.

Also different from the Figma frames, and why:

- **Phone layout below 1080px**, not Figma's 992: the desktop bar needs about 1052px, and Figma draws only 1440 and 390.
- **Signed in**, the Login button shows "Hi, <name>", as on the older header: the proxy swaps the button's exact text
  "Login" (so not Figma's "Log in"). Figma's account menu, phone account sheet and signed-in drawer card are left out
  (decided 2026-12-16). The button is in the phone bar too, since the proxy swaps only one "Login" per page, so the
  phone drawer ends with Book a demo alone. Book a demo stays visible when signed in.
- **Left out**: "Model pages" and "Model leaderboards" (no live page yet). "Language pages" links to
  `/language-evaluation/` until its page exists.
- **Links**: Agent Builder goes to `gooey.ai/agent/`, where Figma's `/copilot` redirects. Community is gooey.ai's
  Discord invite, "Talk to the research team" is the contact page; Figma gives no URL for either. The offices are
  addresses, not links.
- **Figma's own inconsistency**, followed as drawn: phone group rows are 60px (the component note says 56).
- **The phone menu alternatives** on the "Mobile options" page (drill-in, in place) are undecided; this is the
  accordion from the "Mega menu" page.

## Keeping in step

Nothing syncs Figma, gooey-server and this repo. When GAIDS changes, change the primitive or the pointer in
`src/styles/tokens.css`, and the copies in `public/sovereignty/index.html`, `public/rural-journalism/index.html` and
`scripts/build_papers.py` (then rebuild the papers). When gooey-server catches up on a row above, delete the row. Then
run `python3 scripts/check_tokens.py`.
