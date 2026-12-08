# zyqelan — self-building portfolio

> 18 named cursors swarm in and build this page live: wireframe → structure → typing → theme → polish — then hundreds of mini-cursors spell **ZYQELAN** over the CTA and melt into a heart.
> One HTML file. Zero dependencies. No build step.

**Live:** https://zyqelith.github.io/portfolio/

![the finished page](docs/screenshot.png)

## The build sequence (~11s at 1x)

1. **Wireframe (0–2s)** — 18 cursors (raghu, dylan, sanjay, ingrid…) swarm in from the edges and draw blue Figma-style selection boxes with live dimension labels over the nav, hero, avatar, bench column and stats.
2. **Structure (2–4.5s)** — each box solidifies with a click ripple; the HUD ticks `12 → 48 / 108 layers`; everything below the fold (about, cards, stack, CTA) is assembled off-screen.
3. **Typing (4.5–8.5s)** — cursors park next to text blocks while the camera glides down the page: *Hello, I'm* → **ZYQELAN.** → tagline → bio → bench → stats count-up (`02 / 03 / 2026`) → two about paragraphs → card titles → CTA line.
4. **Theme (9–10s)** — a theme popover with six swatches opens next to the name block, an agent clicks the acid-yellow swatch, and the grayscale page floods with `#E8FF1E`: glowing DEVELOPER outline, yellow name block, yellow buttons, outlined stat numerals, yellow timeline years.
5. **Polish + finale (10–17s)** — the remaining boxes clear, elements settle, and the swarm condenses into blocky cursor-letters spelling **ZYQELAN** above *GOT SOMETHING TO BUILD?*, dissolves, then re-forms as a heart before dispersing.

## Controls

| Key | Action |
| --- | --- |
| `R` / `⏎` | replay the whole build |
| `A` / `Space` | slow-glide mode (0.4×) |
| `Esc` | jump straight to the finished page |
| HUD | status dot, 18 agents, `0 / 108 layers` progress, `1x / 2x / auto` speed, replay |

## Page sections

- **Hero** — full-bleed outlined **DEVELOPER** display word, **ZYQELAN.** highlight block, tagline, bio, two CTAs, circular avatar (*Builds in public*), the **On the bench right now** project column with status chips, and a stats strip with outlined numerals.
- **How I got here** — two paragraphs, a yellow-bar quote, and a timeline with year labels.
- **Things I've shipped** — treemerge, Aoba-Client and utility mods: line-art icon panels, category chips, tech tags.
- **What I build with** — Software / Domains / Tools chip rows with highlighted leads.
- **Got something to build?** — big CTA, social links, and the footnote: *This page was assembled live by 18 cursors.*

## Content

All copy is a real snapshot of GitHub data (December 2026):

- [zyqelith/treemerge](https://github.com/zyqelith/treemerge) — AST-aware semantic Git merge driver powered by Tree-sitter
- [zyqelan/Aoba-Client](https://github.com/zyqelan/Aoba-Client) — fork of a free open-source utility client for Minecraft built on Fabric (↑295★)
- links straight from the profile: [Discord](https://discord.gg/zyqelan) · [YouTube](https://youtube.com/@zyqelan) · [Telegram](https://t.me/zyqelan)

## Tech

- one `index.html` — inline CSS + JS, no frameworks, no external requests (the avatar is an embedded base64 illustration)
- a `requestAnimationFrame` timeline engine (virtual clock) with `1x / 2x / auto / glide` speeds
- 18 spring-interpolated agent cursors + up to 288 mini-cursors for the word/heart finale
- responsive down to 375px (the finale spells **ZYQ** on narrow screens), respects `prefers-reduced-motion`

## License

[MIT](LICENSE) — © 2026 zyqelan
