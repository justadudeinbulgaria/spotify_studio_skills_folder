# Studio expression — information design & liveliness

The base system (cards, chips, rows) is Studio's chrome. Artifacts get boring when every dataset becomes another card grid. This reference is the antidote: match each piece of information to a representation shaped like the data, and give pages a quiet pulse. Everything is CSS/inline-SVG on the existing tokens — no chart libraries, single-file friendly. The classes ship in `assets/studio.css`.

## Choosing a representation

| Data shape | Representation |
|---|---|
| Rank / comparison across items | Proportion bars (`.bar-row`, open) or index list (`.index-row`, open) |
| One number that matters | `.stat-hero-value` open on the canvas, or `.stat` |
| A row of headline stats | Stat band (`.stat-band`, open — hairlines, not boxes) |
| Label/value pairs | Spec list (`.spec`, open) |
| Count, streak, steps done | Pips (`.pips`) |
| Part-of-whole, progress | Ring (`.ring-wrap`) |
| Sequence, history, schedule | Timeline (`.timeline`) |
| Trend over time | Inline SVG sparkline |
| Intensity across a period | Heat strip (`.heat`) |
| A defining statement | Editorial line (pattern below) |
| An actual track / album / playlist / show | Official Spotify embed (below) |
| Values across a short period (days, weeks) | Mini column chart (`.chart`) |
| A cluster of related stats | Hairline stat-cell grid (`.cell-grid`) |
| Before/after, A vs B | Two-column compare rows (plain grid + labels) |
| A ranked catalog (tracks, works) | Index list: bold row title, hairline rule, right-aligned meta |

Aim for **two or three different shapes per page**. The one-mint-moment rule still applies across all of them — and **mint marks meaning**: the leader's bar, the live value, the number the verdict cites. Never paint a random element mint to satisfy the budget — a row of equivalent stats stays all-ink; if no value is *the* point, the page's mint moment lives elsewhere (the underline, the focus rings).

## Open vs boxed

The white card is for **grouping and action** — forms, things with buttons, gathered collections. It is not the default wrapper for everything: a page of stacked white boxes is the container-monotony failure, and it's the most common way artifacts go stale.

**Open by default** (straight on the canvas, with a heading and maybe a `.divider`): prose, stat bands (`.stat-band`), one hero number (`.stat-hero-value`), index lists (`.index-row` — rank, bold title, hairline, right meta), spec lists (`.spec` on a `<dl>`), open charts (`.chart chart-open` + `.chart-axis` labels), bar rows, timelines, editorial lines.

**Boxed** (`.card`): the composer-like form, permission-style action cards, grouped collections (idea grids), anything a user acts on, and any data display that shares a surface with its controls.

**Cards never carry color on their frame.** No edge strips, no tinted borders, no colored underlays or offset shapes peeking from behind — on any side. This decoration keeps trying to come back; the urge behind it ("this card needs brand") is answered *inside* the content: a mint stat figure, a live dot, an underline. The box itself is always plain white (or `#1f1f1f` on dark) with the signature shadow.

**The rhythm rule: alternate.** After a carded section, set the next one open. Two stacked cards in a row is a signal to open one up. Data-heavy pages (listening stats, year-in-review) should read as mostly open — hairlines and whitespace doing the structure — with at most a couple of true cards where action lives.

**Hairline budget.** Hairlines are structure, not texture: when open components stack (index list, then chart, then spec list), the rules pile up and the page reads as ruled paper. Let whitespace separate stacked open components — drop the `.divider`, and don't put two heavily-ruled components (index + spec) adjacent without something unruled between them.

## Recipes

**Big-number stat** — the number does the talking:

```html
<div class="stat"><span class="stat-value">94h</span><span class="stat-label">Listening time</span></div>
```

**Numbers are formatted for humans.** Pick the unit that yields 1–3 significant digits: 99,805 seconds is `27.7h`, 1,400,000 streams is `1.4M`. Thousand separators always; the unit sits small beside the figure (or in the label), never as a raw data suffix. A big number in the wrong unit reads as a debug dump, not a stat.

**Proportion bars** — ranked lists stop being cards and start being comparisons. Give the leader (only) the accent fill:

```html
<div class="bar-row"><span>Metalcore</span>
  <span class="bar"><span class="bar-fill bar-fill-accent" style="width: 86%"></span></span>
  <span class="bar-value">41h</span></div>
<div class="bar-row"><span>Cinematic</span>
  <span class="bar"><span class="bar-fill" style="width: 62%"></span></span>
  <span class="bar-value">29h</span></div>
```

**Pips** — counts you can feel (sessions, streaks, steps):

```html
<span class="pips"><span class="pip pip-on"></span><span class="pip pip-on"></span><span class="pip"></span><span class="pip"></span></span>
```

**Progress ring** — conic gradient, no SVG needed:

```html
<span class="ring-wrap"><span class="ring" style="--value: 68"></span><span class="ring-label">68%</span></span>
```

**Timeline** — sequence with markers and a hairline connector (the tool-stepper pattern, generalized):

```html
<div class="timeline">
  <div class="timeline-item"><strong>Mixed</strong> <span class="bar-value">Tue</span></div>
  <div class="timeline-item">Mastered</div>
</div>
```

**Sparkline** — a 15-second inline SVG; stroke follows text color:

```html
<svg class="spark" viewBox="0 0 60 16" width="60" height="16" aria-hidden="true">
  <polyline points="0,12 10,9 20,11 30,6 40,8 50,3 60,5" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" stroke-linecap="round"/>
</svg>
```

**Heat strip** — intensity via opacity (never hue ramps):

```html
<span class="heat"><span class="heat-cell" style="--v:.15"></span><span class="heat-cell" style="--v:.6"></span><span class="heat-cell" style="--v:1"></span></span>
```

**Editorial line** — one per page, max: a bold 20–24px statement in `#121212`, flush left, with a 2px mint underline under the *one* key phrase (`<span style="box-shadow: inset 0 -2px 0 var(--accent)">`). This replaces the banned black-panel/green-headline instinct for "say something big".

## Pick a mood first — and vary it between artifacts

Before any layout, choose the artifact's visual mood, deliberately. The system never changes (tokens, type, spacing, motion); the mood is the clothing. **Never repeat the mood of your previous artifact** — same-mood-every-time is the tell of a template. If recent creations are visible to you, don't match them; when unsure, pick the mood that fits the subject and lean away from aurora (it's the overused default).

**The constants survive every mood** — this is what keeps a page Studio rather than a generic premium editorial:

- The warm-gray `#f5f5f5` canvas on light moods — never pure white.
- **At least one white card carrying the signature down-right shadow** — even the most open editorial page needs one soft anchor (the aside, the embed's frame, the action card). A page where nothing casts the shadow has left the brand.
- **A mint moment that no other hue outshines.** Semantic red/amber stay label-sized (≤14px) — a negative trend is a small red arrow beside a big neutral number, never a display-size red figure. If the loudest color on the page isn't mint, it reads as someone else's brand.
- Sentence-case labels everywhere: `01 — Monthly trend`, `Total hours` — never `MONTHLY TREND`. The editorial inspirations use caps; Studio does not.
- The radii set, the soft shadow (not hard hairline-only flatness), and the motion floor.

If a page could pass as another brand's, it drifted — pull one or two constants back in before shipping.

| Mood | Theme | The look | Fits |
|---|---|---|---|
| **Ink** | Light | **Scale replaces color** — display-size numbers and verdict lines against 12px labels, ghost numerals, hairline structure; at most one mint underline. If the biggest thing on any screen is a section heading, ink has failed and it reads like a financial statement. | Reports, portfolios, serious tools, text-heavy pages |
| **Object** | Light | One oversized anchor — an edge-bled disc, a blown-up art capsule, a fanned deck. The object is always *content*, never chrome: no giant avatars, icons, or logos. Whitespace does the rest. | Collections, single-subject pages, launches |
| **Image-led** | Either | One strong hero image (generated with the art direction, or an embed's artwork) — edge-bled or full-width. **Copy sits beside it or on its reserved clear space**: neutral text only over imagery, never mint; if the image left no clean space, split or regenerate. | Places, products, events, food, artists |
| **Aurora** | Light | Blurred pastel field behind the hero — and commit: large blobs anchored to one corner at 0.5–0.6 opacity. A faint smudge is worse than nothing. | Personal, warm, taste/mood pages |
| **Dark stage** | Dark (`.theme-dark`) | Flat tonal layers (`#121212`/`#1f1f1f`/`#2a2a2a`) — **no colored light of any kind**: no gradients, glows, orbs, auras, radial washes, or gradient-filled cards, whatever they're called. Type carries it; one duotone or dark image if anything; mint reads electric — once. | Nocturnal and cinematic subjects: film, gaming, nightlife, heavy or ambient music |

Dark is a legitimate *choice* when the subject's mood is dark — not only when the user asks. When in doubt, light.

## Gradient & glass moments (light theme only)

When there's no imagery, **soft gradients are the imagery** — never stock photos, never emoji, and no generated image needed. **On dark, colored light is banned by effect, not by name**: gradients, glows, orbs, auras, "orbital accents," radial washes, gradient card fills — if a colored blur or color-blended surface exists on a dark canvas, it's wrong regardless of what it's called. This is the single most common way dark artifacts collapse into AI pastiche. Dark gets its interest from flat tone steps, type, one duotone image, and electric mint — the CSS hides `.blob` and flattens `.art-pill` under `.theme-dark`, and hand-rolled equivalents are just as banned.

**Dark pastiche self-check** — dark drifts toward streaming-app tropes; before shipping any dark artifact verify: zero colored blurs anywhere, zero all-caps labels (green caps kickers are the classic tell), cards flat tonal (never gradient-filled), data ink is white/gray with **one** mint accent total (five mint bars is a green page, not an accent), spacing on the one page grid.

- **Aurora field**: 2–3 blurred pastel blobs bleeding from one edge behind a hero (`.aurora` container + positioned `.blob .blob-mint/-sky/-peach/-pink`). Content sits on top; text stays near-black.
- **Art capsules**: items without artwork (tracks, mixes, ideas) get a gradient capsule (`.art-pill .art-pill-1..4`) instead of a tile or icon. Rotate variants deterministically (item index % 4) so lists look composed, not random.
- **Gradient-filled display word or numeral**: one word or number, `background-clip: text` over a blend of 2–3 pastels — the sanctioned way to make a headline glow. Never a single-hue fill (an all-green word is a green fill with extra steps).
- **Frosted glass** (`.glass`): a translucent, blurred panel **only over an aurora, gradient, or image field** — glass on flat gray is the banned default-glassmorphism. One glass panel per page.

**Budget: one gradient moment per page** (an aurora hero *or* capsules *or* a filled numeral — not all three). Saturation stays pastel-muted; mint may participate but never dominates; controls and links keep the standard palette.

## Display type & editorial devices

Landing and editorial artifacts may go bigger than the app scale — the inspiration set runs 48–96px heroes. App-like artifacts stay at 32px.

- **Display tier** (`.display`): clamp(40px–88px), 700, condensed, −0.03em, line-height ~1. Pair with a plain 16px/1.5 intro — nothing between them.
- **Ghost numerals** (`.ghost-num`): giant section numbers at ~8% ink behind or beside content — hierarchy without color. Also the backbone of a checkerboard grid (alternating filled/empty cells, numeral in the empty ones).
- **Index list**: for catalogs, drop the cards — bold 20–24px row titles, 1px `#dedede` rules between rows, small right-aligned meta (`/22`, duration). Reads editorial, scans fast.
- **Side-rail labels** (`.rail-label`): tiny vertical captions in the margin ("01 — Listening", "Hear the difference") — quiet wayfinding, lowercase, gray.
- **Footnote asterisk**: mark one claim with `*` in mint and resolve it in an 11px footnote at the section's end. One per page.
- These devices replace kickers/eyebrows — they add structure without stacking labels above titles.

**Tempo — loud and quiet.** A page reads like a boring document when everything sits between 14 and 24px. Alternate zoom levels down the scroll: a *loud* moment — one `.stat-hero-value` number, a display headline, a ghost numeral, the editorial verdict line — then a *quiet* detail cluster (tables, lists, spec rows), then loud again. Rules of thumb:

- Every viewport-height of scroll contains exactly one loud moment, and the loudest element on screen is ≥3× body size.
- **The verdict leads.** The sentence you'd say out loud about the data ("Hours fell 15% — episodes got shorter") is the loud moment, set big and early — never buried as a footnote callout under the chart it summarizes.
- Key numbers escalate: a table's headline figure can be 20px/700 while its labels stay 12px — don't set data and its caption at the same size.
- In ink mood, tempo is the entire design; in every other mood it's still the difference between a page and a printout.

## Wide canvas & section rhythm

Chat-adjacent artifacts keep the 780px column. **Standalone pages go wide**: `.container-wide` (1200px) with `.grid-12` (24px gutters; collapses to one column under 900px — breakpoints ship in the CSS, and everything must hold at 380px).

**Vary between pages; repeat within a page.** Freedom is spent at the page level — the mood, the grid recipe — never per section. Pick ONE composition recipe and apply it to every section: the same split ratio, the same column starts, one constant gap (`.flow` on `<main>` gives 72px). Then check the seams: scrolling the page, titles, bands, and cards must land on the same vertical lines the whole way down. A page where each section invents its own layout reads scattered — worse than boring. Same for vertical rhythm: if two adjacent section gaps look different, spacing has drifted — put `.flow` on `<main>`, delete per-section margins, and let it own the rhythm.

**Wide buys air, not content.** Going wide doesn't mean more columns of stuff — it means the *same* content gets bigger scale, wider gaps, and deliberate emptiness. A section may occupy 7 of 12 columns and leave 5 empty; the empty columns are the luxury. If a features section wants six blurbs in three columns, cut to the best three. Wide is also optional per section — a narrow 6-column text block inside a wide page is part of the rhythm, not a failure to fill.

**Air is structured; orphaning isn't.** Deliberate emptiness follows the page pattern — the *same* empty columns every section. A lone card or button floating in whitespace is an orphan, not air: a solitary component joins the text column, spans wider, or gets a counterweight (rail label, ghost numeral, supporting meta). Primary CTAs sit at the end of a section, aligned to its column — never centered alone on the canvas.

**Small screens get more relative padding, not less.** 20px minimum inline padding at every width (ships in the CSS), nothing but full-bleed imagery touches the viewport edge, and horizontal overflow never ships — the body clips it as a backstop, but overflow means a broken layout to fix, not hide. Check the page at 380px before delivering.

**The default recipe** (use when unsure): full-width hero → `.col-12` stat band → alternating `.section-split` / `.flip` sections → one `.col-12` full-width moment (the open chart, index list, or embed) → closing line. That alternation satisfies "never three identically-shaped blocks in a row" without inventing geometry per section.

- Offsets (`.col-8.start-3`) are a page-wide pattern — every offset section uses the same start — never a one-off.
- Text always sits in `.prose-max` (640px) no matter how wide its grid cell.
- **One canvas tone per page** — never striped alternating background bands per section, on either theme.
- Asides (session timelines, track lists, "in this session" panels) are **cards snapped to the grid**, not floating blocks — and on dark, lean carded generally: tonal layering is dark's structure.

## Breaking the grid (one move per page)

Studio's calm comes from the grid; one deliberate exception per page creates the moment everything else frames:

- **Fan** (`.fan`): 3–5 cards splayed ±4–8° like held playing cards — for presenting a *set as a set*. Uses: a collection hero (five mixes made for the user, capsules + titles below), a picker ("which vibe tonight?" — hovering straightens and lifts a card, built in; click plays or anchors to its section), chapters as a table of contents, or a breadth statement ("your taste spans these moods"). Most important card center and straightest; labels below the capsules, never text on the gradient. Children keep their own shadows.
- **Tilt** (`.tilt-l` / `.tilt-r`): a single ±2° element in an otherwise straight page (a photo, a sticker-like chip).
- **Edge bleed**: one oversized shape (a circle two times the column width, an artwork disc) cropped by the card or viewport edge — `position: absolute` + generous negative offset inside `overflow: hidden`.
- **Circle cluster**: circular crops in 2–3 sizes, slightly overlapping, one dominant — for people/artists without a photo budget, combine with art capsules.
- Everything else on the page stays strictly on the grid — the exception only works against order.

## Spotify embeds

When the page is about real Spotify content, don't fake it with tiles or generated art — embed the real thing. The official player is playable, links back to Spotify, and carries the artwork legitimately (the one sanctioned way to get artwork into an artifact).

```html
<iframe
  src="https://open.spotify.com/embed/track/4cOdK2wGLETKBW3PvgPWqT?utm_source=generator"
  width="100%" height="152" frameborder="0" loading="lazy"
  style="border-radius: 12px"
  allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
  title="Spotify player"></iframe>
```

- URL: `https://open.spotify.com/embed/{type}/{id}` — types: `track`, `album`, `playlist`, `artist`, `episode`, `show`. From a URI, `spotify:track:ID` → `/embed/track/ID`.
- Heights: `152` compact track row · `352` with large artwork, or for album/playlist/artist/show list previews.
- Use like a hero, not a list style: the single most important item gets the embed, the rest stay typographic (bars, rows). **Max 2–3 per page** — iframes are heavy, and a column of players reads as a widget dump.
- It brings its own chrome: give it full column/card width, keep its 12px radius, don't nest it inside busy cards.
- The embed carries its own Spotify affordances (play, save, open) — **don't add a "Listen on Spotify" link beside it**; duplicated affordances are noise. If the surrounding frame blocks embeds (sandboxed inline previews currently do), don't stack fallback links either — mention "best viewed full-size" in the delivery message instead.

## Inline artifacts — designing for the chat iframe

Artifacts show up inside the conversation first, rendered in an iframe. Two consequences:

1. **Every artifact is fluid.** No fixed widths, height grows with content (no internal scrolling), legible from 380px up. The full-page artifacts still preview inline, so the hero must read at chat width.
2. **Small asks get purpose-built inline pieces, not mini webpages.** "How did my listening split this month?" wants a verdict line and one open chart — not a hero, nav, and five sections. Shape: one loud element (tempo still applies), one representation, optionally one line of meta. 16–20px padding, canvas background so it sits seamlessly in the chat, no `.container` cap (the iframe is the container). Motion: stagger + press feedback only — ambient loops inside an inline piece compete with the conversation around it.

When an ask outgrows the frame (multiple sections, navigation, a real page), build the full page — and say in the delivery message that it's better viewed full-size.

## Liveliness

A static page reads as unfinished; an over-animated one reads as cheap. **The floor — every artifact ships with all four:**

1. **Staggered entrances** — `.stagger` on above-the-fold containers.
2. **Scroll reveals** — `[data-reveal]` + the observer snippet below for everything under the fold.
3. **Press feedback** — free on `.btn`; add `:active { transform: scale(0.98) }` to any custom pressable.
4. **One slow ambient drift** — aurora blobs animate by default; add `.gradient-pan` to a gradient capsule or gradient-clipped word; or a breathing dot / shimmer on a genuinely live label.

On top of the floor, one or two feature loops where content justifies them. Conversational content (chat replays, dialogue, testimonials) enters like chat: each message reveals in sequence, 150–250ms apart, rising from 8px — not all at once.

**Sections stagger in.** Put `.stagger` on any container — its children fade and rise 50ms apart (first 8). For content below the fold, reveal on scroll:

```html
<script>
  const io = new IntersectionObserver((es) => es.forEach((e) => {
    if (e.isIntersecting) { e.target.classList.add("animate-in"); io.unobserve(e.target); }
  }), { threshold: 0.15 });
  document.querySelectorAll("[data-reveal]").forEach((el) => io.observe(el));
</script>
```

**Numbers can count up** once, on reveal (~600ms, decelerating, skipped under reduced motion):

```html
<script>
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  document.querySelectorAll("[data-count]").forEach((el) => {
    const end = parseFloat(el.dataset.count); if (reduce) { el.textContent = el.dataset.count; return; }
    const t0 = performance.now();
    (function tick(t) { const p = Math.min((t - t0) / 600, 1); const e = 1 - (1 - p) ** 3;
      el.textContent = Math.round(end * e); if (p < 1) requestAnimationFrame(tick); })(t0);
  });
</script>
```

**Ambient rules.** The default drift on aurora blobs and `.gradient-pan` count as the page's slow ambient; feature loops (breathing dot, `.shimmer-text` on a live label, a ring sweeping to its value, a slow ticker) add at most two more. Loops are ≥1.2s (background drifts ≥12s), low-contrast, small or slow — ignorable by design. Past that, the page starts performing instead of informing.

Bars and rings may animate to their value on reveal (`transition: width .5s cubic-bezier(0,0,.2,1)` from 0). Full easing/keyframe vocabulary: `references/motion.md`. The reduced-motion kill switch in studio.css covers all of this — never remove it.
