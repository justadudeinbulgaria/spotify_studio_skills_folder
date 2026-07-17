# Studio component recipes

Exact styling lifted from the Studio app. Values are concrete — use them as-is. Everything assumes the base tokens from `assets/studio.css` (`--accent: #19e68c`, canvas `#f5f5f5`, card shadow, etc.).

Contents: [Buttons](#buttons) · [Chat surface](#chat-surface) · [Composer](#composer-message-input) · [Rich cards](#rich-cards) · [Chips, badges, dots](#chips-badges-dots) · [Modals, menus, tooltips](#modals-menus-tooltips) · [Tab bar](#tab-bar-with-sliding-underline) · [Forms](#forms) · [Prose & markdown](#prose--markdown) · [Loading](#loading-states) · [Empty states](#empty-states) · [Misc](#misc-details)

## Buttons

Studio's hierarchy: **black glossy pill** (primary) → **outlined pill** (secondary) → **plain text** (tertiary). All pills: `border-radius: 999px`, bold label, hover `scale(1.02–1.04)`, active back to `scale(1)`, disabled `opacity: .3; cursor: not-allowed`. Medium: min-height 48px, padding 8px 24px, 16px/700. Small: min-height 32px, padding 4px 16px, 14px/700.

```css
/* Hero black CTA — the signature button */
.cta {
  position: relative; overflow: hidden;
  background: #000; color: #fff;
  border: 0; border-radius: 999px;
  min-height: 48px; padding: 8px 24px;
  font-size: 16px; font-weight: 700;
  box-shadow: 0 21px 20px -17px rgba(0,0,0,.45);
  transition: transform .3s ease-out, background-color .15s ease, box-shadow .3s ease-out;
}
.cta::after { /* glass sheen across the top half */
  content: ""; position: absolute; inset: 0; border-radius: inherit;
  background: linear-gradient(to bottom, rgba(255,255,255,.2), rgba(255,255,255,0) 50%);
  pointer-events: none; transition: opacity .3s ease-out;
}
.cta:hover { background: #141414; transform: scale(1.02);
  box-shadow: 0 21px 20px -17px rgba(0,0,0,.8); }
.cta:hover::after { opacity: .5; }
.cta:active { background: #343434; transform: scale(1); }
```

- Secondary: transparent, `border: 1px solid rgba(18,18,18,.16)`, text `#121212`; hover border `.24` + bg `rgba(18,18,18,.04)`; small circular variants may lift `translateY(-1px)` at 120ms.
- Tertiary: transparent, no border, `#656565` → hover `#121212`; active `opacity: .7`. Used for "Not now" / cancel.
- Icon buttons: 24–32px square, radius 4–8 (or circular), transparent → hover `rgba(18,18,18,.08)`; disabled `opacity: .45`.
- Dark pill variant (e.g. install buttons): bg `#1f1f1f` → hover `#2b2b2b`, radius 20px, shadow `0 6px 18px rgba(18,18,18,.18)`.
- Icons inside CTAs: 20×20.

## Chat surface

The defining asymmetry: **user content gets a card, machine content is chromeless.**

- Message column: max-width 780px centered, `padding-inline: 32px`, gap 8px between rows, 16px extra before a speaker change, 24px bottom padding.
- **User bubble**: right-aligned, `max-width: 86%`, bg `#fff`, `border-radius: 16px 4px 16px 16px` (the top-right corner is "notched"; consecutive messages go full 16px), `padding: 12px 16px`, the signature card shadow, 16px/1.5 text.
- **Assistant message**: completely chromeless — transparent, no border, no bubble, body text directly on the canvas.
- Sender row: 16px round avatar + 14px/400 `#656565` name.
- Tool/status rows: 14px, line-height 1.2, `#818181`; active = shimmer text (see motion reference); finished = an inline summary pill with a 12px chevron that rotates 0.2s when expanded.
- Expanded tool steps: a stepper with a 12px icon column and a 1px `#dedede` vertical connector line; error details in a `#e2e2e2` radius-8 block, monospace 11px/1.5, max-height 200px scroll.
- Streaming indicator: three trailing dots blinking in sequence, `steps(1,end)` over 1.2s.

## Composer (message input)

```css
.composer {
  background: #fff; border: 1px solid transparent; border-radius: 16px;
  padding: 12px 8px 8px 12px;
  box-shadow: 0 0 4px rgba(0,0,0,.04), 8px 18px 20px -12px rgba(0,0,0,.16),
              0 -2px 8px rgba(0,0,0,.08); /* extra upward cast — it floats above content */
  transition: border-color .15s ease, box-shadow .15s ease;
}
.composer:focus-within {
  border-color: #dedede;
  box-shadow: 0 0 4px rgba(0,0,0,.06), 8px 18px 20px -12px rgba(0,0,0,.2);
}
```

- Textarea: transparent, no outline, 16px/1.5, grows with content (max-height 100px), placeholder `#656565`. No focus ring — the card border + shadow deepen instead.
- Bottom row: 24px icon buttons (radius 8, hover `rgba(0,0,0,.08)`) + a 32px circular send button: bg `#e2e2e2`, black arrow icon 16px, hover `filter: brightness(.94)`. While streaming, the icon swaps to a stop (X) in the same circle.
- Keyboard hint: 14px subdued text + `<kbd>` styled with `box-shadow: 0 1px 0 rgba(255,255,255,.7), inset 0 0 0 1px rgba(18,18,18,.08)`, radius 4.
- Attachment chips: `padding: 3px 4px; border: 1px solid #818181; border-radius: 4px; background: #f5f5f5`; image previews 80px, radius 8.

## Rich cards

All share the white card shell: bg `#fff` (or `rgba(255,255,255,.96)`), radius 16, the signature shadow, `border: 1px solid transparent`.

**Action/permission card** (something needing user approval — right-aligned like user content):

```css
.permission-card {
  align-self: flex-end; width: 100%; max-width: 600px; margin-block: 8px;
  background: #fff; border-radius: 16px; padding: 16px;
  box-shadow: 0 0 4px rgba(0,0,0,.04), 8px 18px 20px -12px rgba(0,0,0,.16);
}
.permission-card .title { font-size: 16px; font-weight: 600; margin-bottom: 8px; }
.permission-card .label { font-size: 14px; color: #656565; line-height: 1.5; }
.permission-card .command { font-family: monospace; font-size: 13px;
  background: #f5f5f5; padding: 1px 5px; border-radius: 4px; }
.permission-card .actions { display: flex; justify-content: flex-end; gap: 12px; }
/* actions = tertiary "Not now" + black CTA "Allow" */
.permission-card.exiting { opacity: 0; transform: scale(.95);
  transition: all .6s cubic-bezier(.36, 0, .66, -.56); } /* anticipation exit */
```

**List/task card**: header `padding: 12px 16px` with bold truncated title + status badge; hover bg `#f9f9f9` + `border-color: rgba(18,18,18,.1)` over 160ms. Muted/done variant: bg `#f5f5f5`, `border: 1px solid #dedede`, **no shadow**, hover `#eee`.

**Featured card with ambient glow** (Studio's biggest color moment): duplicate the card's artwork (or a vivid gradient) as an underlay — centered, `width/height: 280%`, `filter: blur(55px) saturate(1.4); opacity: .55` — beneath a white veil `::after`: `linear-gradient(to bottom, rgba(255,255,255,.9), rgba(255,255,255,.3))` plus an inner ring `inset 0 0 0 1px rgba(255,255,255,.5)`. Content on top (`position: relative; z-index: 1`). Hover: `scale(1.01)`, deepen shadow to `8px 22px 24px -12px rgba(0,0,0,.17)`, brighten the veil's top stop to 100% — all 160ms ease-out. Padding 20px 24px; title 20px/700.

**Media/artwork card**: solid dominant-color background with white text (`opacity: .7` subtitle), square art radius 6, hover `filter: brightness(1.1); transform: scale(1.02)` at 150ms.

## Identity header (profiles, bylines)

The name is the hero — display type does the work. **An initials avatar beside the full name is redundant** (it repeats the name); use a real image or nothing. When an avatar earns its place: small (40–56px), sitting *above* the name as a byline aligned to the text's left edge — never a large circle floating beside display type, which fights the name for attention and centers awkwardly against multi-line text. Status dots attach to the avatar's edge (bottom-right, 25% overlap), not to the name. Stats and actions (followers, a single pill button) sit in one quiet row *below* the name at label scale. And **an avatar is never the page's oversized object anchor** — initials never scale beyond 56px, at any size. If the page wants a big object moment, blow up *content* (artwork, a disc, a capsule, a number) — never identity chrome. Scale amplifies whatever it touches; amplified initials are amplified redundancy.

## Chips, badges, dots

- Status badges: min-height 17px, `padding: 2px 5px`, radius 4, **10.5px/600**, nowrap. Running: bg `#19e68c`, text `#121212`. Success: `color-mix(in srgb, #19e68c 18%, white)` bg, `color-mix(in srgb, #19e68c 55%, black)` text. Warning: bg `rgba(255,210,11,.3)`, text `rgba(0,0,0,.5)`. Neutral: `#121212`/white. Inactive: `#e6e6e6`/`#121212`.
- Info chip: bg `rgba(0,0,0,.08)`, `padding: 2px 8px`, radius 4, 11–12px `#656565`.
- Live dot: 8px circle `#19e68c` with a halo `border: 1.5px solid rgba(25,230,140,.6)`; offline swaps to gray. Presence dots can breathe: a ghost ring scaling to 1.8 at opacity .24 over 3s.
- Fancy pill (e.g. a "Preview" tag): 16px tall, radius 27px, 9px/530 text `#595959`, subtle navy wash `linear-gradient(173deg, rgba(7,8,74,0) 8%, rgba(7,8,74,.1) 124%)`, inset highlights `inset 1px 1px 2px #fff, inset 0 -0.5px 3px rgba(0,0,0,.08)`, and a 1px gradient ring drawn with a masked `::before` (`padding: 1px; mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0); mask-composite: exclude`).

## Modals, menus, tooltips

- **Scrim** (all overlays): `background: rgba(101,101,101,.2); backdrop-filter: blur(11px)`. The blur appears instantly; only the dialog animates.
- **Modal**: white, radius 16, width 520px (max `calc(100% - 66px)`), `padding: clamp(24px, 4vh, 40px)`, `gap: clamp(16px, 3vh, 32px)`, `max-height: calc(100vh - 80px)`, shadow `0 0 4px rgba(0,0,0,.04), 8px 18px 20px 0 rgba(0,0,0,.16)`. Enter/exit: opacity + `scale(.95 ↔ 1)` at 200ms ease-out.
- **Context menu**: white, `border: 1px solid #dedede`, radius 12, `box-shadow: 0 4px 16px rgba(0,0,0,.12), 0 1px 4px rgba(0,0,0,.08)`, padding `4px`, min-width 220–260px. Items: radius 6, padding 8px, 14px, hover/focus `#f5f5f5`, active `rgba(0,0,0,.12)`. Divider: 1px `#dedede` inset 12px. A highlighted row (e.g. "Update available") tints `rgba(25,230,140,.2)`.
- **Tooltip**: dark even in the light app — bg `#282828`, white 14px text, `padding: 4px 8px`, radius 4, `box-shadow: 0 16px 24px rgba(0,0,0,.3), 0 6px 8px rgba(0,0,0,.2)`, fade-in 0.2s.
- **Dropdown/select menu**: trigger is 12px subdued text (radius 6, hover `#f5f5f5`); menu white radius 8, min-width 240px, options 14px radius 4.

## Tab bar with sliding underline

Tabs: 14px/700, min-height 48px, `padding: 6px 12px`, transparent backgrounds always; inactive text `#656565`, selected `#000`, disabled `#000` at opacity .3. Instead of per-tab underlines, one shared **slider**: `height: 2px; border-radius: 2px; background: #19e68c; position: absolute; bottom: 0`, moved/resized to match the active tab's *text* width via JS, `transition: transform 240ms cubic-bezier(.3,0,0,1), width 240ms cubic-bezier(.3,0,0,1)`. A 1px `#dedede` separator line runs under the whole bar, inset 16px from each side.

## Forms

- **Toggle**: 28×16px pill track; unchecked `#dedede`, checked `#19e68c`; 12px white knob inset 2px sliding to the far side; disabled opacity .3.
- **Checkbox**: radius 6, border `rgba(18,18,18,.22)`, checked fill `#19e68c`; check mark drawn with `stroke: currentColor; stroke-width: 2.5; stroke-linecap: round`.
- **Text fields**: white (or `rgba(255,255,255,.72)` on gray), border 1px `#dedede`, radius 4–8; focus swaps border to `#19e68c`, no outline. Monospace 12px/1.45 for code-ish input (prompts, config).
- **Grouped rows**: stack white rows inside a `#f5f5f5` group with **1px gaps as dividers**; group radius 16 (only first/last rows rounded).
- **Destructive reveal**: a 32px icon circle that grows into a ~96px red `#e91429` pill with a white label on row hover, 150ms.

## Prose & markdown

For rendered text content (chat replies, articles, descriptions):

- Paragraphs `margin: .4em 0`. Headings all bold, barely larger than body: h1 `1.15em`, h2 `1.05em`, h3 `1em`, `margin: .6em 0 .3em`.
- Lists: `padding-inline-start: 1.4em`, items `margin: .15em 0`.
- Inline code: monospace `0.85em`, bg `rgba(0,0,0,.07)`, radius 4, `padding: 2px 4px`. Code blocks: same bg, radius 8, `padding: 6px 10px`, scroll-x.
- Links: `#159542`, underlined with 50%-alpha decoration → solid on hover (0.15s).
- Tables: wrapped in a `rgba(0,0,0,.07)` radius-8 container with x-scroll; table `0.85em`; `th` 600 with a faint bottom border; cells `padding: 4px 10px`; even rows `rgba(255,255,255,.25)`.

## Loading states

- **Skeleton**: `linear-gradient(90deg, rgba(18,18,18,.06) 25%, rgba(18,18,18,.12) 50%, rgba(18,18,18,.06) 75%)`, `background-size: 200% 100%`, shimmer 1.5s ease-in-out infinite. Shapes: 40px circles, 12px-tall lines radius 6 at varied widths (60%, 40%), 1px hairline dividers.
- **Shimmer text** for "working on it" (see `studio.css` `.shimmer-text`) — prefer this over spinner+label.
- **Spinners**: 16px ring, `border: 2px solid rgba(18,18,18,.14); border-top-color: #121212`, spin 1.2s linear. Mint variant for brand moments: track `rgba(25,230,140,.28)`, edge `#19e68c`.

## Empty states

- Centered column, gap 8px, padding 32px; title 14–16px/700 `#656565`, body 13–14px `#656565`, optional max-width ~400px.
- Placeholder zones (nothing here yet): `border: 1px dashed #dedede; border-radius: 16px; min-height: 56px`, centered subdued text.

## Misc details

- **Scroll-to-bottom button**: 32px white circle, `border: 1px solid #dedede`, signature shadow, chevron icon only, hover `scale(1.04)` / active `scale(.96)`.
- **Notification banner**: mint-tinted — bg `#c9f2e0`, `border: 1px solid #3be477`, text 13px `#007134`, radius `16px 16px 0 0` when docked to an edge; springs in with the overshoot easing.
- **Header scroll fade**: content dissolving under chrome via `linear-gradient(180deg, rgba(255,255,255,.88), transparent)`.
- **Queued/pending rows**: white, radius 12, lighter shadow `0 1px 4px rgba(0,0,0,.08), 0 4px 12px -4px rgba(0,0,0,.1)`, single-line 14px.
- Icons: filled (not stroked), `fill: currentColor`, 12–16px in UI (24px+ only for hero moments). **Never emoji** — not as icons, avatars, list markers, or decoration.
- **Decorative tile without emoji** (artist/item cards that would tempt an emoji): a 40–48px circle of `rgba(0,0,0,.05)` holding either a simple geometric filled SVG (`fill: #656565`, 16–20px) or a typographic mark — rank (`#1`, 12px/700 `#818181`), initials (14px/700 `#121212`), or a count. Text marks beat bad icons every time; when in doubt, use the rank or initials.
