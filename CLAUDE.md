# Iridesce_Web
Astro static site for iridesce.art, served by GitHub Pages from `docs/`.

- `npm run dev` previews; `npm run build` writes to `docs/` (committed build output, never hand-edit).
- `src/components/`: Header, Footer, Hero, FeaturedGames.
- `src/layouts/wiki_page.astro`: layout for markdown wiki pages (`src/pages/mythos/**`, an Obsidian vault with wiki-links).
- `src/pages/*.astro`: top-level pages. `games.astro` overrides html/body overflow with `!important`.
- `src/styles/`: `main.css` imports `tokens.css` (variables) and `base.css` (reset, body layout).
- Mobile breakpoint: `max-width: 768px`.

## Sticky header
Sticky on desktop only (`min-width: 769px`, in `Header.astro`). There, `body` must not be a scroll container
(no `overflow: hidden/auto`) or have a fixed height, or the header scrolls away.
It is compact when the viewport is 800px tall or less.
