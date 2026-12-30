# Web polish notes

Reusable patterns and a vetted library shortlist for making Danny's static sites (SMV, PCCE) feel more alive without adding a build step.

## What the SMV site uses now (no dependencies, redesigned 30 Dec 2026)

Everything lives in `index.html`: tokens at the top of the CSS, one script at the foot.

| Pattern | How it works |
|---|---|
| Tokens | Danny's palette: near-black `--ground` `#0B0B16`, a step lighter `--deep` `#131326`, one off-white `.on-light` band with dark text, and one violet `.on-violet` band (`#6A48F5`, white on it 5.4:1). Cyan `--accent` `#22D3EE` is the only action colour, with `--dark-text` on it (10.8:1). One `--t-*` colour per drug class. Radii: `--r-btn`, `--r-card`, `--r-control`. |
| Type | Headings use Bricolage Grotesque 800 (`--display`, Google Fonts). Everything you press or read at length is Inter. |
| Motion opt-in | A tiny inline script in `<head>` adds `.motion` to `<html>` only when `prefers-reduced-motion` is not set. Every script check and hidden start state depends on it. |
| Posters, not players | `SERIES` renders YouTube covers; no iframe exists until a poster is pressed. If `maxresdefault.jpg` is missing, the page falls back to `hqdefault.jpg`. |
| Film stage | The pressed poster grows into a `<dialog>` with the player in it (400 ms) and shrinks back on Close or Esc. Focus returns to the poster. |
| Film wall | Films run in `SERIES` order with the topic in each caption. `TOPICS` gives each drug class its keyword match and its `art`, so new entries need no extra field; a title that matches nothing is filed under "Other medicines". When the films stop short of the edge, `endCard` stretches the playlist link over the rest of the row, so any number of films ends level. |
| Hero | Six pieces of topic art, drawn no larger than their 320 px files. They are cut-out `.webp` files with clear backgrounds, so they sit on any colour; the teal `.jpg` originals stay beside them. Beside the button sits a 96 px poster of the newest numbered episode; if its cover fails, the poster goes and the button stays. |
| Scroll reveal | The three card grids only: 20 px, 600 ms, 70 ms apart. Never body text or forms. |
| Contact form | `novalidate` is set by script, so without script the browser still checks. Errors sit under the field with `aria-invalid`. It still posts to FormSubmit, whose `_next` brings the sender back to `/?sent=1`, where the page shows the sent message. Offline and no answer after 15 s each have their own message. |
| TikTok | Opens in the film stage, so nothing on the page moves. |
| Shop | Space is held by a skeleton (shown after 300 ms) that blurs into the photos. Listings with the same photo share one card. |
| Pill nav | `.nav-pill` slides to the link of the section you are reading. |

### Rules of thumb
- Animate only `transform` and `opacity` (GPU-cheap); a clip on one picture is fine. Never animate `width`/`top` on scroll.
- One easing everywhere: `cubic-bezier(.2,.8,.2,1)`. Hover 180 ms in and 140 ms out, behind `@media (hover: hover)`. Press 0.97.
- One idle motion per screen, one entrance per page.
- Cyan is too faint for text or focus rings on the off-white band; use `--dark-text` there.
- Always check mobile with `document.documentElement.scrollWidth === innerWidth`. Unwrapped flex rows are the usual cause of overflow.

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
The topic art at 640 px or more (the files are 320 px, so the largest hero piece is soft on Retina screens), TikTok covers (`TIKTOKS`), an app order (`APPS`), App Store addresses for Duo Cover Notes, Duo Tick List and Strike Off Tasks, a photograph for About, and a separate photo for each capsule pot.
