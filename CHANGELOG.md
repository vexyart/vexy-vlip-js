<!-- this_file: CHANGELOG.md -->

# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### Documentation site

- The documentation site uses fly-january 0.4.0 or later (remote theme assets) and loads its Fly CSS and JavaScript from the FontLab CDN.
- The documentation build accepts fly-january 0.3.0 or later.
- Site now uses the fly-january 0.2.1 theme (chrome: none).
- **ProperDocs + MaterialX docs** at https://vexy.dev/vexy-vlip-js/, built from `src_docs/md/` (config `src_docs/mkdocs.yml`) into `docs/` by `src_docs/build.sh`. Ten pages: home, installation, quick start, authoring cards, options and attributes, API reference, theming, how playback works, live demos, development. `docs/reference.md` content migrated into them.
- **Demo pages moved** into `src_docs/md/`; the old landing page `docs/index.html` is now `demo.html` (the docs home took over `index.html`). `npm run build:docs` now writes bundles + media into `src_docs/md/`.
- **`.github/workflows/docs.yml`** rebuilds the bundles and the site on push to `main` and commits `docs/`. `./build.sh` accepts `all|docs|package`.
- `scripts/verify-docs.mjs` updated for `demo.html`, the Start CTA, and the 9-cue `playlines.vtt`.

### Maintenance (modernization pass)

- **npm publish workflow** — added `.github/workflows/publish.yml`: publishing a GitHub Release from a `vX.Y.Z` tag stamps the version and runs `npm publish --provenance`. A comment documents the npm trusted-publishing / `NPM_TOKEN` secret setup (`0d83152`).
- **README trimmed to 200 lines** — the full option, JSON-field, and theming tables moved into `docs/reference.md`; README keeps the quick start, methods, and events (`0d83152`). The reference later moved into the documentation site (`f00fabe`).
- Corrected the README test counts to 29 unit and 19 end-to-end checks (`0d83152`).
- **`CLAUDE.md`** added with a source map, build/test/release notes, and gotchas (`0d83152`).
- **Project icon** — `docs/assets/icon.png`, a single-line Steinberg-style illustration (hand tapping a play triangle as cards pop up), shown at the top of the README (238,131 bytes, `0d83152`).
- Updated the changelog and checklist after the build, 29 unit tests and 19 end-to-end checks passed, as recorded in `0d83152:TODO.md`.

### Added

- **Replay CTA** — after the video ends (and `loop` is off), a **Replay ↻** button appears over the dimmed first frame, mirroring the Start screen. Clicking it (or the frame / Space) restarts from the top. New `replayLabel` option / `replay-label` attribute, `replay()` method, and `vexyvlip:replay` event.
- **Video title** (`title` option / `video-title` attribute — `title` also works): shown two ways — (1) on the Start/Replay screen the CTA sits in a **card** with the title above the button; (2) during playback / while cards rest, a small, themeable **top-left title bar** (`titleBar` option to toggle; `titleColor`/`titleBg`/`titleSize` or `--vv-title-*` to style).
- **Prominent Start button in the title card** — when a title is set, **Start** is a filled "primary" (dark ground, light text) to stand out on the white card, configurable via `startBg`/`startFg` (`--vv-start-bg`/`--vv-start-fg`). **Replay** stays a low-key outlined pill (same as the in-card Next button).

### Changed

- **The in-card ← Back button is now hidden by default** and opt-in via the `back` option / `back` attribute (`nav` still controls the footer + Next). Programmatic `prev()` and the keyboard `←` are unaffected.
- Start/Replay buttons no longer carry a drop shadow, and the title card has more breathing room above the button.

### Fixed

- **Keyboard nav after clicking the Start/Replay/× button**: dismissing the CTA hid its button (the focused element), dropping focus to `<body>` so `←`/`→`/Space stopped reaching the player. Focus now moves to the player root (without a focus ring on pointer use). Clicking the video already worked — this makes the button path match.

## [1.0.0] — 2026-06-19

First stable release. A stop-motion redesign so stepped mode reads like a guided, card-based tutorial: white cards, rendered markdown, and in-card navigation over a dimmed video — plus a Start screen, auto-fitting cards, native WebVTT positioning, and a published npm package usable straight from a CDN.

### Packaging

- **Published to npm** as `vexy-vlip-js`, usable directly from JSDelivr / unpkg. The package ships both the ESM source (`src/`, zero-dependency, tree-shakeable) and prebuilt bundles (`dist/vexy-vlip.element.js` ESM web component, `dist/vexy-vlip.global.js` classic-script global). `unpkg`/`jsdelivr` fields point at the global build so a bare CDN URL serves the `<script>` bundle. See the README "Use from a CDN" section for versioned URLs and the JSDelivr-vs-`vexy.dev` guidance (`72c2515`).
- **Cache-busted demo deploy**: `build:docs` stamps a short content hash (`?v=…`) onto the bundle `<script>`/`import` references in `docs/*.html`, so the GitHub-Pages / `vexy.dev` demo always serves the freshly built bundle after `./build.sh` instead of a cached copy. The hash only changes when a bundle changes, so unchanged builds don't churn the HTML (`167009f`).
- Prepared the npm package and changelog for v1.0.0. The checklist records a clean `npm pack --dry-run`, and the release tag points to `167009f`.
- The issue 101 build, 29 unit tests and 14 end-to-end checks passed, as recorded in `167009f:TODO.md`.

### Added

- **Stepped-mode dimming overlay** (`overlay` option / attribute, default on): while resting on a card the video is dimmed behind a `--vv-overlay-bg` layer and paused. The dim is customizable via the `dim` option (a `0..1` opacity, or any CSS color) and `--vv-overlay-bg` (default `rgba(0,0,0,0.7)`).
- **In-card step navigation** (`nav` option, default on): each card carries a footer with a **Back** (`←`) button that jumps to the previous subtitle and an outlined-pill **Next →** button. The whole card is also clickable to advance. Labels are customizable via `nextLabel` / `prevLabel`. The footer never wraps — the **Next** button stays on one line.
- **Start screen** (`startLabel` option / `start-label` attribute): before playback begins, both modes show the dimmed first frame with a prominent, centered **Start →** button placed directly on the frame (no card), styled like **Next** but 20% larger. Clicking it — or the frame, or pressing Space — begins (stepped advances to the first card; continuous clears the dim and plays). Skipped when `autoplay` (continuous) or `startSegment` is set. The first frame is force-painted under the button (a tiny seek + `requestVideoFrameCallback`) so Safari/iOS show the real frame instead of a blank slate.
- Chrome showed the first frame at 0.042 s in both playback modes. A Safari window capture confirmed that the frame was visible under Start (`167009f:TODO.md`).
- **Reactive labels** — `start-label` / `next-label` / `prev-label` are observed attributes on `<vexy-vlip>`, so changing them live updates the button text. The Chrome check exercised live label changes and the Start-to-card flow (`167009f:TODO.md`).
- **In-card close button** (`closable` option, default on): a **×** in the card's top-right dismisses the cards and drops to a plain video player — switches to continuous mode and resumes playback, so cards then appear only for their cue duration with no dimming. Emits `vexyvlip:close`; exposed as a `close()` method.
- **Auto-fit / auto-scale** (`autoFit`, default on): cards grow up to `maxWidth` (default 72% of the player) to fit the subtitle, then — if the content still overflows the space the anchor leaves toward the edges — the whole card (text and buttons together) scales down to fit, no smaller than `minScale` (default 0.4). Pivots on the card's anchor so placement is preserved, and re-runs on container resize / fullscreen via a `ResizeObserver`.
- **Optional step counter** (`counter` option): the `n/total` counter is now **off by default** and opt-in.
- **Native WebVTT positioning** — `position`/`line` now accept the standard `position-align` / `line-align` sub-values (e.g. `position:82%,line-right line:22%,end`), resolved to the nine-point anchor. The whole anchor vocabulary is now expressible in pure WebVTT, so `testdata/playlines.vtt` (and `scripts/capture-playlines.mjs`) no longer emit JSON — JSON is reserved for per-cue styling. (Side effect: native cue-setting cards now honour their alignment instead of always anchoring bottom — e.g. `sample.vtt`'s "top-left" card now actually sits top-left.)
- **Fuller markdown rendering** in cards: headings, ordered/unordered lists, horizontal rules, and paragraphs, on top of the existing inline `**bold**`, `*italic*`, `` `code` ``, plus new `~~strike~~` and `[links](url)`. Still HTML-escaped first (XSS-safe), and `javascript:`/`data:` link targets are neutralised.
- **Theme options** mapped to CSS custom properties so colors and font are configurable without a stylesheet: `cardBg`, `cardFg`, `nextBg`, `nextFg`, `nextBorder`, `font`, `dim` (and matching kebab-case web-component attributes). New properties: `--vv-next-bg`, `--vv-next-fg`, `--vv-next-border`, `--vv-close-fg`, `--vv-dot`, `--vv-dot-active`.
- **`dots` option** (default on) to show/hide the step-dots bar.

### Changed

- **Cards are white by default** (`--vv-card-bg: #ffffff`, `--vv-card-fg: #1d2430`), in both continuous and stepped modes, with a softer shadow, roomier padding (`20px 24px`), a 16px radius, and a wider default max-width (72%).
- **The Next button is an outlined pill by default** (white ground, dark hairline border, dark bold text) per the reference design — set `--vv-next-bg` / `--vv-next-border` (or the `nextBg` / `nextBorder` options) for a filled look. The Start CTA reuses the same `--vv-next-*` theme.
- **The close (×) button is smaller** and more subtle.
- **Stepped-mode control bar reduced to the step dots only** — play, prev/next, time, mute, and fullscreen are hidden (keyboard shortcuts still work); the dots stay visible for jumping between steps.

### Removed

- **The floating "Click to continue" hint** (and the `hint` option / `--vv-hint-bg` / `--vv-hint-fg`) — superseded by the in-card **Next →** button.

## [0.1.0] — 2026-06

### Added

- **Zero-dependency core player** (`src/player.js`): wraps a native `<video>`, fetches and parses a WebVTT track, and drives two playback modes with no runtime npm dependencies.
- **WebVTT parser** (`src/vtt.js`): plain-text cues with a markdown subset (`**bold**`, `*italic*`, `` `code` ``, line breaks) and JSON cue payloads detected by a leading `{`; JSON parse failure falls back to plain text so no cue is ever silently blank.
- **Native cue-setting placement**: `position`, `line`, `size`, and `align` WebVTT cue settings map to card horizontal/vertical anchors and width; JSON cards additionally accept `x`, `y`, `w`, and `anchor` fields with a full nine-point anchor vocabulary (`top-left` … `bottom-right`, `center`, etc.).
- **Continuous mode**: normal `video.play()` with a frame watcher (rVFC → rAF fallback) that swaps the active card as cues enter and exit.
- **Stepped (stop-motion) mode**: plays to each cue's `start` time, snaps `currentTime`, shows the card, and waits for a click / Space / `next()` call to advance; a drift-guard (`currentTime + EPS >= target`) prevents overshoot on coarse `timeupdate`.
- **Optional eased segment playback**: when `easing` is not `"linear"`, a `requestAnimationFrame` loop advances `currentTime` through a cubic ease curve (smoothstep for `ease-in-out`); audio is muted during travel and restored at the stop point.
- **Custom-styled positioned cards** (`src/cards.js`): absolutely positioned HTML panels rendered in an overlay layer (`pointer-events: none` on the layer; individual cards re-enable pointer events); placement math translates a nine-point anchor to `left`/`top` + `translate()`, decoupled from the enter/exit animation via a wrapper + inner body element.
- **CSS custom-property theming** (`src/styles.js`): ten `--vv-*` properties cover card background, foreground, font, padding, radius, border, shadow, max-width, accent color, and controls background; the web component scopes them in Shadow DOM; the class build injects a single `<style>` into `<head>` (idempotent).
- **Card transitions**: `fade` (default), `slide-up`, `slide-down`, `none`; per-card override via JSON `enter`/`exit` fields; all transitions suppressed under `prefers-reduced-motion`.
- **ESM build** (`src/index.js`): side-effect-free; exports `VexyVlip`, `DEFAULTS`, VTT parser helpers, segment helpers, and style utilities.
- **Web Component** (`src/element.js`): `<vexy-vlip>` auto-registers on import; maps kebab-case attributes to options; `src`, `track`, `vtt`, and `controls` changes rebuild the player while `mode`, `easing`, `muted`, `loop`, and `poster` apply live; Shadow DOM scoped styles; delegated methods and getters on the host element.
- **IIFE global build** (`src/global.js`): sets `window.VexyVlip` (class, with `.Element` and `.version`) and auto-registers `<vexy-vlip>`; single `<script>` tag usage.
- **Two-pass Vite library build** (`vite.config.js`, `build.sh`): `VEXY_BUILD=element` → `dist/vexy-vlip.element.js`; `VEXY_BUILD=global` → `dist/vexy-vlip.global.js`.
- **Minimal control bar**: prev / play-pause / next buttons, segment dot indicators (clickable), time readout (`m:ss / m:ss`), mute toggle, fullscreen button; auto-hides on hover-out in playing state.
- **Keyboard and accessibility**: Space/Enter advances or toggles, `→`/`←` navigate segments, `F` toggles fullscreen, `M` toggles mute; cards layer is `aria-live="polite"`; cards have `role="note"`; tap target has an accessible label; `prefers-reduced-motion` disables transitions.
- **24 `node --test` unit tests** covering the VTT parser (plain text, JSON, fallback, markdown, cue settings) and segment/stop-point logic (pure functions, no DOM).
- **8 Playwright-library e2e checks** (`tests/e2e/run-e2e.mjs`): ready/segment count, stepped pause-at-first-cue with card shown, advancing twice, continuous card-on-play, control-bar dot count, `prev()` navigation, a cue at `00:00` not being skipped, and `destroy()` removing all chrome; the runner uses the Playwright library API directly (not `@playwright/test`) to avoid ESM loader issues under Node 26.
- **GitHub Pages demo site** (`docs/`): landing page with live demo, plus `demo-module.html`, `demo-component.html`, and `demo-library.html`; deployed to GitHub Pages from `main`/`docs` on push, with a CI workflow running unit + e2e checks.
- **Reference testdata** (`testdata/`): Vexy Playlines screen recording captured via Playwright video, transcoded to faststart MP4, with an authored `playlines.vtt` tracking the meaningful interaction moments; `sample.vtt` mixing plain-text and JSON cues for unit tests and manual demos.

## 2026-10-18: documentation plugins

- Use MaterialX search, inherited metadata and a topic index; keep ordered navigation in awesome-nav.
- The documentation wrapper installs the plugins required by this site.
- Strict documentation build and rendered output checks passed.
