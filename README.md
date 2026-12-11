# jeremyloreau.com scripts

Custom scripts for [jeremyloreau.com](https://www.jeremyloreau.com/) (Webflow), maintained by [Bolk Studio](https://bolk.studio/) and served through [jsDelivr](https://www.jsdelivr.com/) from this public repository.

## Scripts

| Script | What it does | Where to load it |
|---|---|---|
| [`wistia-facade.js`](wistia-facade.js) | Wistia, YouTube, Vimeo and Loom videos (Rich Text and Webflow Video elements) only load when they come near the screen, with the site's original player and rendering. Optional click-to-play thumbnail mode (Core Web Vitals). | Site settings > Custom code > **Head code, very top** |
| [`jl-global.js`](jl-global.js) | Jérémy's global scripts (cookie labels, media focus, nav timing, deferred sliders, `JLDirectVideo`, Wistia native frames), moved out of the first `global-styles` embed unchanged. | Same place, sync: first embed of the `global-styles` component |
| [`jl-ascii.js`](jl-ascii.js) | Jérémy's ASCII system (image previews, media feedback, fade, click text, page loader, silhouette, progressive reveal), moved out of the three ASCII embeds unchanged. Needs `jl-content-boot-v2` (inline, Head). | Same place, sync: first ASCII embed of `global-styles` |
| [`jl-pages.js`](jl-pages.js) | Scripts that wait for DOMContentLoaded (programmes, Hyvor, tables, account form, library focus, summaries, scroll lock, card helpers). Page-specific ones only run where their target exists. | Footer code, `defer` |
| [`jl-footer.js`](jl-footer.js) | Only the Footer code scripts (programmes, cookie link EN, summaries, scroll lock, card helpers), for when the `global-styles` scripts stay inline. Do not load together with `jl-pages.js`. | Footer code, `defer` |

## Usage with jsDelivr

jsDelivr serves any file of this repo, and minifies it on the fly when you request `.min.js`:

```html
<script src="https://cdn.jsdelivr.net/gh/bolkstudio/jeremyloreau-scripts@v1.6.1/wistia-facade.min.js"></script>
```

Rules:
- **Always pin a tag** (`@v1.1.0`), never `@main` or `@latest`: branch URLs are cached for up to 7 days and can change under the live site. New version = new tag + update the URL in Webflow (staging first).
- After pushing a tag, open the URL once in a browser to check it resolves before pasting it in Webflow.
- Need to refresh a cached file anyway: `https://purge.jsdelivr.net/gh/bolkstudio/jeremyloreau-scripts@<tag>/<file>`.

### wistia-facade.js

- Load it as a classic script: no `async`, no `defer`, no `type="module"`. It must run before the Rich Text iframes are parsed, otherwise the videos start loading before it can stop them.
- Targets Embedly, Wistia, YouTube, Vimeo and Loom iframes in `figure.w-richtext-figure-type-video` (Rich Text) and in Webflow Video elements (`.w-video`, e.g. `video_bg_video`, `vimeo_iframe`).
- Default "lazy" mode (Wistia, Vimeo, Loom): the iframe stays in the DOM with an empty `srcdoc` (other site scripts can still read and rewrite its `src`), and `srcdoc` is removed when the video is within 1.5 screen heights of the viewport, but never before the page has loaded (window `load` + idle time, at most 8 s after the script starts). The still thumbnail (Embedly `image`) is an `<img class="jl-wistia-poster">` over the iframe, in the page: it stays while the player loads underneath and fades out (600 ms) when the player reports playback (Wistia `_trigger` messages `play` / `timechange`, Vimeo `playing`), at most 8 s after the player has loaded (autoplay blocked). The player's own loading states (blurred swatch, blank frame) never show (v1.6). The original player loads unchanged: Wistia autoplay loops, animated video thumbnails, controls. Videos in hidden containers (closed accordions) load when shown.
- "click" mode, default for YouTube (`data-jl-wistia-facade="lazy"` on an ancestor keeps a YouTube video lazy), opt-in for the others with `data-jl-wistia-facade="click"` on an ancestor: thumbnail + play button, the player loads on click only. Rich Text iframes are replaced by a new player iframe on click; Video element iframes keep their `srcdoc` until the click.
- Skipped: popups (`[cd-popup-wrap]`, `[cd-popup-root]`, `[data-jl-video-preview]`) and stages built by the site (`[data-media-stage]`).
- YouTube plays from `youtube-nocookie.com`.
- Opt-out on a page or section: `data-jl-wistia-facade="off"` on any ancestor.
- Works alongside the site's `jl-wistia-native-frames` script (same player URL shape, no reload).

### jl-global.js, jl-ascii.js, jl-pages.js

- Generated from the published inline code (26 November 2026), not edited: each original script is wrapped in its own `try/catch` so one error does not stop the others, as with separate inline scripts.
- Why: inline code is downloaded again with every page; external files are cached after the first page (HTML -67 KB gzip per page, main-thread blocking -0.5 to -0.7 s from the second page in lab tests).
- `jl-global.js` and `jl-ascii.js` must stay synchronous and at the same position (other inline code reads `JLDirectVideo`, `__jlSliders` and the ASCII engine during parsing). Preload both from the Head.
- Kept inline on purpose: `jl-content-boot-v2`, `jl-image-dimensions-v1`, `jl-alternative-sort`, the lightbox scripts (must run before first paint or before page code), the Relkit counters (must run before BolkLab).

## Slater files (`slater/`)

[`slater/jl-global.js`](slater/jl-global.js) and [`slater/jl-pages.js`](slater/jl-pages.js) are pasted into Slater (project Jeremy Loreau), which runs them as ES modules after DOMContentLoaded. They hold the scripts that can run that late without any visible change; the rest stays in Webflow (see the procedure in Bolk's notes). Each original script runs in its own `try/catch`. Two adaptations: the footer year runs immediately, and the Hyvor script also checks once at start. Do not wrap them in a DOMContentLoaded listener.

[`slater/zoom-images.js`](slater/zoom-images.js) is the Slater file `0.ZoomImages.js` (zoom and pan in image popups). Since v2.1, GSAP Draggable and InertiaPlugin are loaded once the page is idle after `load`, or as soon as an image popup opens, instead of on every page load.

## Versions

| Tag | Date | Notes |
|---|---|---|
| (commit `dbad517`) | 2026-11-26 | `jl-global.js`, `jl-ascii.js`, `jl-pages.js` v1.0.0 added. |
| v1.6.1 | 2026-12-11 | wistia-facade v1.6.1: the thumbnail really fades out (the site's image CSS overrode its transition, so it vanished at once); 600 ms fade. Wistia thumbnails are responsive (`srcset` 320 to 960, `sizes="auto"`): 480 px instead of 960 px on desktop cards. |
| v1.6.0 | 2026-12-11 | wistia-facade v1.6.0: the lazy thumbnail is an `<img>` over the iframe instead of a `srcdoc` inside it, kept until the player reports playback (max 8 s after load). Removes the thumbnail, blurred swatch, blank frame, video sequence on testimonial cards. |
| v1.5.0 | 2026-11-26 | wistia-facade v1.5.0: no lazy player starts before the page has loaded (window `load` + idle time, at most 8 s); until then, videos on screen show their still thumbnail inside the empty iframe. YouTube embeds are click-to-play by default (`data-jl-wistia-facade="lazy"` to keep one lazy). |
| v1.3.0 | 2026-11-26 | Default mode is now "lazy": videos load near the viewport with the original player, no visual change (keeps Wistia autoplay and animated thumbnails). The click-to-play thumbnail becomes opt-in (`data-jl-wistia-facade="click"`). Loom embeds covered. |
| v1.2.0 | 2026-11-25 | Also covers Webflow Video elements outside Rich Text (method, testimonials, exercises) and YouTube / Vimeo embeds. Video element iframes are neutralised with `srcdoc` instead of being removed. |
| v1.1.1 | 2026-11-25 | Clicking the thumbnail opened the site's image lightbox instead of the video: thumbnail excluded from the lightbox (`cd-lightbox-exclude`, `pointer-events: none` on the image). |
| v1.1.0 | 2026-11-25 | wistia-facade, first public version (CSS injected by the script, observer stops at DOMContentLoaded). |
