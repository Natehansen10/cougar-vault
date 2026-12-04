# Cougar Vault

BYU Basketball 1995-2026: a single-page, self-contained season explorer.

**Live site:** https://natehansen10.github.io/cougar-vault/

Example route: https://natehansen10.github.io/cougar-vault/#/season/2025

## Look and feel
- The page is the floor: a maple hardwood background generated in code (no image files), with navy "painted" cards and white court lines.
- The home page hero is a top-down recreation of the current Marriott Center court: navy baseline bands with BRIGHAM YOUNG, painted lanes with the Big 12 mark, the stretch Y in the center oval and the Marriott Center wordmarks. It is built from photos of the floor (2024 to 2026 seasons).
- `assets/marriott-center-floor-4k.png` is the same court as a 4096 x 2148 texture at true scale (94 x 50 ft playing area plus the navy bands, 106.8 x 56 ft total). Made for a future Blender model of the arena.

## How it works
- Everything (data, styles, scripts) lives in `index.html`. No build step.
- Routing uses the URL hash (`#/season/2025`), so it works on GitHub Pages without any server config.
- To update: edit `index.html` and push to `main`. GitHub Pages redeploys automatically.

Fan project, not affiliated with BYU, Marriott or the Big 12.
