# Web polish notes

Reusable patterns and a vetted library shortlist for making Danny's static sites (SMV, PCCE) feel more alive without adding a build step.

## What the SMV site uses now (no dependencies, redesigned 30 Dec 2026)

Everything lives in `index.html`: tokens at the top of the CSS, one script at the foot.

| Pattern | How it works |
|---|---|
| Tokens | Ocean teal ground (`--bg` `#073B44`, `--bg-alt` `#084650`), coral `--accent` `#FF7A59` as the only action colour with `--dark-text` on it (6.1:1), one `--t-*` colour per drug class. Three radii: `--r-control`, `--r-card`, `--r-sheet`. Shadows and dimming use the deep teal `rgba(3,28,33,...)`, never black. |
| Motion opt-in | A tiny inline script in `<head>` adds `.motion` to `<html>` only when `prefers-reduced-motion` is not set. Every script check and hidden start state depends on it. |
| Posters, not players | `SERIES` renders YouTube covers; no iframe exists until a poster is pressed. If `maxresdefault.jpg` is missing, the page falls back to `hqdefault.jpg`. |
| Film stage | The pressed poster grows into a `<dialog>` with the player in it (400 ms) and shrinks back on Close or Esc. Focus returns to the poster. |
| Topic groups | `TOPICS` gives each drug class its keyword match and its `art` from `images/topics/`. Films are grouped from their titles, so new `SERIES` entries need no extra field. |
| Hero film | Always the newest numbered episode in `SERIES.medications`. `HERO_STILL` swaps in a dedicated picture. It opens once like a shutter (900 ms) while the picture settles (1300 ms). |
| Hero pills | Five, the only idle motion on the page. The script measures the text and film as zones and hides any pill that enters one, or has no room. |
| Scroll reveal | The three card grids only: 20 px, 600 ms, 70 ms apart. Never body text or forms. |
| Stacked sections | Hero, Medications, Leadership and Shop, on screens over 900 px. Ids sit on the slot around each section. |
| Shop | Space is held by a skeleton (shown after 300 ms) that blurs into the photos. Listings with the same photo share one card. |
| Pill nav | `.nav-pill` slides to the link of the section you are reading. |

### Rules of thumb
- Animate only `transform` and `opacity` (GPU-cheap); a clip on one picture is fine. Never animate `width`/`top` on scroll.
- One easing everywhere: `cubic-bezier(.2,.8,.2,1)`. Hover 180 ms in and 140 ms out, behind `@media (hover: hover)`. Press 0.97.
- One idle motion per screen, one entrance per page.
- Coral as text on `--bg-alt` is only 4.1:1: use it for large text and icons, not body copy.
- Always check mobile with `document.documentElement.scrollWidth === innerWidth`. Unwrapped flex rows are the usual cause of overflow.
- `body` uses `overflow-x: clip`. `hidden` would stop the stacked sections sticking.

## Library shortlist (licences checked on GitHub, 30 Oct 2026)

| Library | Licence | Good for | Verdict |
|---|---|---|---|
| [Motion](https://github.com/motiondivision/motion) (motiondivision/motion) | MIT | `animate()`, `inView()`, `scroll()` and springs in about 3–5 kB of vanilla JS from a CDN | **First choice** if we outgrow hand-rolled CSS. |
| [GSAP](https://github.com/greensock/GSAP) | Standard "no charge" licence (free, including commercial use and all plugins since the Webflow deal). **Not OSI/MIT.** | Timelines, ScrollTrigger pinning, SplitText headline reveals | Best-in-class power. Fine to *use* via CDN, but can't be copied into an open-source repo as MIT code. |
| [Lenis](https://github.com/darkroomengineering/lenis) | MIT | Buttery smooth scrolling, pairs with GSAP/Motion | Nice-to-have. Test with embedded iframes first. |
| [AOS](https://github.com/michalsnik/aos) | MIT | `data-aos="fade-up"` attribute reveals, zero JS knowledge needed | Simple, but unmaintained since 2024. Our observer does the same in 20 lines. |
| [AutoAnimate](https://github.com/formkit/auto-animate) | MIT | One-line animated add/remove/reorder of list items | **Great fit** for the filter grid if we want cards to glide into new positions. |
| [anime.js](https://github.com/juliangarnier/anime) | MIT | Lightweight timelines, SVG line-drawing, stagger helpers | Good for animated molecule/receptor SVGs. |
| [Open Props](https://github.com/argyleink/open-props) | MIT | CSS custom-property tokens: easings, shadows, keyframes | **Borrow the easing and animation tokens.** Pure CSS, no build. |
| [Uiverse](https://github.com/uiverse-io/galaxy) | MIT | 3,000+ copy-paste HTML/CSS buttons, toggles, loaders and cards | Mine for one-off micro-interactions. Credit the author in a comment. |
| [Magic UI](https://github.com/magicuidesign/magicui) | MIT | Marquee, number ticker, shimmer button, bento grid (React/Tailwind) | Inspiration and recipes. Port ideas to vanilla. |
| [Animata](https://github.com/codse/animata) | MIT | Hand-picked animated components (React/Tailwind) | Same as Magic UI. |
| Aceternity UI (ui.aceternity.com) | No public repo or licence found | Spotlight cards, beams, 3D card effects | **Inspiration only.** Don't copy code. |

**Attribution rule:** when borrowing MIT code, keep the copyright line in a comment next to it, e.g. `/* Adapted from Uiverse.io by @author (MIT) */`.

## Waiting for content from Danny
A still from the newest film for the hero (`HERO_STILL`) and the share picture (`assets/share.jpg`), TikTok covers (`TIKTOKS`), app icons and order (`APPS`), a photograph for About, and a separate photo for each capsule pot.
