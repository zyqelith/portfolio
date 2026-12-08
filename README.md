# zyqelan — self-building portfolio

> 18 Figma-style agents swarm in and build this page live: wireframe → structure → typing → color → polish → a mini-cursor swarm that spells **FOLLOW**.
> One HTML file. Zero dependencies. No build step.

**Live:** https://zyqelith.github.io/portfolio/

![the finished page](docs/screenshot.png)

## The build sequence (~14s at 1x)

1. **Wireframe (0–3s)** — all 18 cursors swarm in from the edges and draw Figma-style selection boxes with live dimension labels (`1120 × 420`).
2. **Structure (3–5.5s)** — the blue boxes solidify into the navbar, cards, pills, stats strip and footer. The HUD counter ticks `12 → 48 / 108 layers`.
3. **Typing (5.5–9s)** — `type`, `copy` and friends park next to text blocks; the tagline, heading, bio, stats and card titles type themselves out, character by character.
4. **Color (9–11s)** — a color-picker popover opens above the hero button, an agent clicks the cobalt swatch, and the grayscale wireframe floods with the brand accent and glows.
5. **Polish + finale (11–13.5s)** — remaining bounding boxes are removed, elements settle into place, and 57 mini-cursors glide in to spell **FOLLOW** above the HUD before gently idling.

## Controls

| Key | Action |
| --- | --- |
| `R` | replay the whole build |
| `A` / `Space` | slow-glide mode (0.4×) |
| `Esc` | skip straight to the finished page |
| HUD | status dot, agent count, `0 / 108 layers` progress, `1x / 2x / auto` speed, replay |

## Content

All copy is a real snapshot of GitHub data (December 2026):

- [@zyqelith/treemerge](https://github.com/zyqelith/treemerge) — AST-aware semantic Git merge driver powered by Tree-sitter
- [@zyqelan/Aoba-Client](https://github.com/zyqelan/Aoba-Client) — fork of Cocolots/Aoba-Client, a free open-source utility client for Minecraft built on Fabric
- links straight from the profile: [Discord](https://discord.gg/zyqelan) · [YouTube](https://youtube.com/@zyqelan) · [Telegram](https://t.me/zyqelan)

## Tech

- one `index.html` — inline CSS + JS, no frameworks, no external requests
- a `requestAnimationFrame` timeline engine (virtual clock) with `1x / 2x / auto / glide` speeds
- 18 spring-interpolated agent cursors + 57 mini-cursors for the finale
- responsive down to 375px, respects `prefers-reduced-motion`

## License

[MIT](LICENSE) — © 2026 zyqelan
