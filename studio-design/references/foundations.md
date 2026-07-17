# Studio foundations

Full token tables behind the summary in SKILL.md. Everything here is already encoded as CSS variables in `assets/studio.css` — read this when you need exact values for custom work.

## Color

| Role | Value |
|---|---|
| Canvas (page background) | `#f5f5f5` |
| Card / raised surface | `#ffffff` (hover `#f9f9f9`) |
| Pressed / wells | `#e2e2e2` |
| Tinted hover (on white) | `rgba(0,0,0,.08)` → press `.12` |
| Text primary | `#121212` |
| Text secondary | `#656565` |
| Text tertiary / meta | `#818181` |
| Text disabled | `rgba(18,18,18,.35)` or `opacity: .4` on the control |
| Border | `#dedede` · hairline `rgba(18,18,18,.08)` · strong `rgba(18,18,18,.16)` |
| **Accent (mint)** | `#19e68c` · tint `rgba(25,230,140,.16)` |
| Link | `#159542`, underlined (decoration at 50% alpha, solid on hover) |
| Success text | `#107434` |
| Danger | `#e91429` (text `#c91123`) |
| Warning | `#bf6d00` (text `#955500`) |
| Info | `#0d72ea` |
| Modal scrim | `rgba(101,101,101,.2)` + `backdrop-filter: blur(11px)` |

Rules that keep it Studio:

- **Mint is a status color, not a theme.** Focus rings, an 8px live dot with a `rgba(25,230,140,.6)` halo, a spinner's leading edge, a "Running" badge, a 2px active-tab underline. More than a few small mint moments per view is too many.
- **Never Spotify green `#1ed760`.** Studio's mint is deliberately its own.
- Primary actions are black, secondary outlined, tertiary plain text. Green buttons read as wrong.
- Semantic colors carry meaning only (errors, warnings), always paired with text.

## Elevation & shape

The signature shadow is **directional — down and to the right** — like light from the top-left:

| Surface | Shadow |
|---|---|
| Card, user bubble, composer | `0 0 4px rgba(0,0,0,.04), 8px 18px 20px -12px rgba(0,0,0,.16)` |
| Card hover (lift) | `0 0 4px rgba(0,0,0,.05), 8px 22px 24px -12px rgba(0,0,0,.17)` + `scale(1.01)` |
| Modal | `0 0 4px rgba(0,0,0,.04), 8px 18px 20px 0 rgba(0,0,0,.16)` |
| Menu / popover | `0 4px 16px rgba(0,0,0,.12), 0 1px 4px rgba(0,0,0,.08)` |
| Black CTA | `0 21px 20px -17px rgba(0,0,0,.45)` (hover: alpha `.8`) |
| Composer extra | adds an upward cast `0 -2px 8px rgba(0,0,0,.08)` |

Radii: **16** cards/modals/composer · **12** menus/popups · **8** nested containers, code blocks · **6** menu items, small art · **4** chips, badges, inline code · **999** pills, avatars, dots. Don't invent in-between values.

## Layout

- Centered reading column: `max-width: 780px; margin-inline: auto; padding-inline: 32px` (16px on small screens).
- Gray canvas below, white cards above; no cards-within-cards beyond one level.
- Spacing on the 4px grid: 8px related items, 16px groups, 24–32px sections. Card padding 16px (feature cards 20–24px).
- Machine/ambient content can sit chromeless on the canvas; things the user made or must act on get a card. (Studio's chat: assistant text chromeless, user messages and permission prompts carded.)

## Typography

Studio itself uses proprietary `SpotifyMixUI` / `SpotifyMixUITitle` (bold, slightly condensed titles via a variable width axis). Artifacts can't ship them, so the stack is `"Instrument Sans", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`:

- **Instrument Sans** (Google Fonts, variable: `wdth` 75–100, `wght` 400–700) is the closest free match to Spotify Mix — crucially it has a real width axis, so titles reproduce Studio's condensed cut with `font-stretch: 96%` (tiny chips: `86%`) instead of faking it. Load it when the artifact can use web fonts:
  `<link href="https://fonts.googleapis.com/css2?family=Instrument+Sans:wdth,wght@75..100,400..700&display=swap" rel="stylesheet">`
  It costs nothing offline — the stack degrades cleanly to system-ui.
- Weights cap at **700** — never ask for 800 (browsers synthesize an ugly faux-bold). Hierarchy comes from size + width + tracking.
- Echo the condensed titles with negative tracking: −0.02em on large titles, −0.01em on section titles. Never track body text.

| Role | Spec |
|---|---|
| Page title | 32px / 700, `font-stretch: 96%`, −0.02em, `text-wrap: balance` |
| Section title | 20px / 700, −0.01em |
| Card title | 16px / 700 |
| Body | 16px / 400 / 1.5 |
| Secondary & UI | 14px (buttons 14–16px / 600–700) |
| Meta | 12px `#656565` |
| Fine print | 11px `#818181` |
| Badges | 10.5px / 600 / line-height 1 |
| Code | monospace 0.85em on `rgba(0,0,0,.07)` |

Inside long prose, headings stay modest (h1 ≈ 1.15em — bold does the work); the big scale is for page/app chrome. Line-height: 1.5 reading, 1.3 compact UI, 1 badges. Antialiased (`-webkit-font-smoothing: antialiased`).

## Dark variant (opt-in)

Studio the app is light-only; the dark variant exists for artifacts whose users ask for dark (or whose context demands it — e.g. a media viewer). It's derived from Studio's real dark surfaces (the `#1f1f1f` chat popup, `#282828` menus/tooltips, the black first-run overlay) plus Spotify's dark token set. Activate with `class="theme-dark"` on `<html>` — everything in `studio.css` flips via variables.

| Role | Dark value |
|---|---|
| Canvas | `#121212` |
| Card | `#1f1f1f`, no border — tone and shadow do the separation · hover `#242424` |
| Pressed / wells | `#2a2a2a` |
| Text | `#ffffff` / `#b3b3b3` / `#8a8a8a` |
| Border | `#292929` · hairline `rgba(255,255,255,.08)` · strong `rgba(255,255,255,.16)` |
| Accent | `#19e68c` — unchanged; it's the constant across themes |
| Link | `#19e68c` (light-theme's `#159542` fails contrast on `#121212`) |
| Danger / warning text | `#f96057` / `#f1c153` |
| Hero CTA | **inverts to white** (`#fff` → hover `#f2f2f2`, press `#dedede`); sheen off |
| Scrim | `rgba(0,0,0,.5)` + same 11px blur |
| Shadows | same directional geometry, deeper alphas (`.3` ambient / `.6` drop) |

Rules: light remains the default — never auto-switch or default dark; on dark there are no gradients and no outlined surfaces (flat tonal layers + shadow only — colored fog and white strokes on near-black are the AI-slop tells); skeleton/shimmer/spinner tones flip automatically (white-based); `badge-neutral` inverts to white-on-dark; mint usage rules are identical.

## Motion scale

| Tier | Duration | Use |
|---|---|---|
| Fast | 150ms | hover color/bg |
| Standard | 200–250ms | movement, modals, entrances |
| Deliberate | 300–500ms | choreography, springs |
| Ambient | 1.2–3s | spinners, shimmer, pulse loops |

Easings: `cubic-bezier(0.3,0,0,1)` productive UI movement · `ease-out` entrances/fades · `cubic-bezier(0.22,1,0.36,1)` soft popup landing · `cubic-bezier(0.34,1.56,0.64,1)` the spring, once per view. Full keyframe library: `references/motion.md`.
