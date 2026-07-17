---
name: studio-visualization
description: Use when a user asks to visualize, visualise, chart, graph, diagram, map, timeline, dashboard, or create an interactive data story or infographic from any data source in Studio.
---

# Studio Visualization

Create Studio-native visual artifacts that make structured data easier to understand inside the inline HTML file viewer. This skill owns visualization design and artifact delivery only; source-specific skills or tools still own data retrieval.

## Workflow

1. Clarify the question the visual must answer. If the user already gave a clear goal, do not ask again.
2. Gather or derive structured data with the relevant source skill, tool, upload, or user-provided table. Do not invent data to fill gaps.
3. Normalize the data before drawing: include labels, units, timeframe, source, missing-value handling, and assumptions.
4. Read `./references/studio-viz-principles.md` before choosing the visual form.
   - For map, geography, location, origin, place, country, city, region, route, or travel visuals, also read `./references/maps.md`.
5. Choose the simplest visual that carries the comparison:
   - ranked comparison: horizontal bar, dot plot, lollipop, or compact table
   - time trend: line, area only for part-to-whole totals, horizon, or small multiples
   - distribution: histogram, box plot, violin, strip plot, or beeswarm
   - relationship: scatter, connected scatter, bubble only when area is correctly scaled, or heatmap
   - geography: use a map only when location is central to the answer; otherwise pair or replace it with a ranked comparison
   - process or system: timeline, flow, matrix, network, or custom SVG diagram
6. Avoid donut, pie, radar, Sankey, and decorative infographic forms unless the user's goal specifically benefits from them. If you use one, explain the tradeoff in the artifact's note.
7. Build a self-contained HTML artifact. Use `./assets/studio-viz-template.html` as the starting shape when helpful.
8. Write the final `index.html` under `$SC_ARTIFACTS_DIR/<slug>/`. Embed prepared data directly or use relative local assets in the same folder. Do not fetch data at runtime.
9. Register the HTML with `register_artifact(type="code", uri="/api/artifacts/files/<slug>/index.html", name=...)`.
10. In chat, summarize the main insight and mention important assumptions or limits. Do not duplicate every chart label or data point in prose.

## Studio Viewer Constraints

- Inline preview height is capped at 600px. The first viewport must contain the title, the main insight, and a usable visual.
- Keep `index.html` under 256KB. Prefer compact embedded JSON and simple SVG/CSS over large generated markup.
- The iframe allows scripts but blocks network connections. Do not use `fetch`, XHR, analytics, forms, or runtime APIs.
- CDN scripts are only viable from `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, or `unpkg.com`. Pin versions when using a CDN, but prefer inline or embedded approaches for load-critical visuals because CDN assets can silently fail and leave a blank or degraded preview when network disabled, slow, or unavailable. Before registering an artifact that depends on CDN code, test it with network disabled or provide a dependency-free fallback.
- Prefer dependency-free SVG/HTML/CSS for simple visuals. Use Observable Plot for concise standard charts, D3 for bespoke layouts/interactions, Chart.js for quick common charts, and ECharts only when a dashboard-scale or large-series visual justifies its bundle.
- Use responsive dimensions, stable layout tracks, and long-label handling so the preview does not clip awkwardly in the chat card.
- Match the native inline viewer: default to a light canvas (`#fff` or the chat-like off-white surface), subtle borders, and quiet cards. Do not infer dark mode from Spotify data, music data, or the user's system color scheme.
- Use a dark theme only when the user explicitly asks for it or the visual story genuinely requires it. If dark is used, keep contrast accessible, avoid neon, and note the reason in the artifact comments or assumptions.

## Quality Bar

- Tell the truth about baselines, scales, area, units, context, uncertainty, and missing data.
- Prefer direct labels and annotations over legends that force lookup.
- Use color to encode meaning, not decoration. Do not rely on color alone, and do not turn Spotify data into a green-on-black dashboard by default.
- Provide keyboard-accessible controls when the artifact is interactive.
- Respect `prefers-reduced-motion`; keep useful motion short and subtle.
- Avoid dark/neon chart-first pages, oversized donuts, nested cards, marketing hero layouts, and visual chrome that consumes the 600px preview.
- Include a short source/timeframe/assumptions note inside the artifact.

## Before Delivery

Check the artifact against these conditions:

- It is understandable above the fold in the Studio inline preview.
- It stays readable at narrow chat width.
- It has no runtime network dependency.
- It has an accessible title and description.
- It handles empty, tiny, many-category, long-label, and missing-value cases honestly.
- It opens in browser as a complete artifact.
