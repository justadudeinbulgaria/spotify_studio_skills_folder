# Studio Visualization Principles

Use this reference when choosing the visual form, interaction model, and visual treatment for a Studio HTML artifact.

## Design Intent

Studio visualizations live inside a light chat/file-viewer card, not a full analytics app. Design for quick comprehension first, then exploration. The first 600px should answer: what am I looking at, what matters, and what can I inspect next?

Default feel: calm, precise, integrated with Studio, and data-forward. Match the inline viewer's native light surface: white or soft off-white canvas, subtle grey borders, dark text, and restrained accents. Avoid black/neon dashboards, large decorative headers, nested cards, and oversized single charts that push context below the fold.

## Integrity Rules

- Show baselines honestly. Bars start at zero; lines may use a narrower scale when the goal is trend, but label the axis clearly.
- Scale area and volume correctly. If radius, bubble, or icon size encodes value, calculate area rather than width.
- Show enough context to prevent false drama: timeframe, denominator, comparison set, and units.
- Do not smooth, aggregate, or reorder data without making that choice clear.
- Keep uncertainty visible when it affects interpretation.
- Treat missing values as data: label them, gap them, or explain why they are excluded.

## Data-Ink and Density

- Above all else, show the data.
- Remove non-data ink unless it improves hierarchy, comparison, or comprehension.
- Use high data density within reason: small multiples, inline labels, compact tables, sparklines, and annotations often work better than one large chart.
- Prefer direct labeling over legends. If a legend is necessary, place it close to the marks it explains.
- Let typography, alignment, and spacing carry structure before adding boxes.

## Chart Choice

| User intent                            | Good defaults                                                                                                  | Avoid unless justified                    |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Rank or compare categories             | horizontal bar, dot plot, lollipop, compact table                                                              | pie, donut, radar                         |
| Show time trend                        | line, small multiples, slope chart, calendar heatmap                                                           | stacked area with many series             |
| Show part-to-whole                     | stacked bar, 100% bar, treemap for hierarchy, waffle for simple counts                                         | donut with many slices                    |
| Show distribution                      | histogram, box plot, violin, strip plot, beeswarm                                                              | averages alone                            |
| Show relationship                      | scatter, connected scatter, heatmap, matrix                                                                    | bubble if third variable is not important |
| Show geography                         | focused locator map, small-multiple maps, choropleth, proportional symbol map; read [maps.md](./maps.md) first | decorative maps with no scale             |
| Show process or flow                   | timeline, swimlane, flow diagram, matrix, network                                                              | Sankey unless flow conservation matters   |
| Show profile or multidimensional shape | small multiples or normalized bars                                                                             | radar unless pattern shape is the point   |

## Studio Layout Pattern

Use this order unless the data demands something else:

1. Title: specific noun phrase, not marketing copy.
2. Insight strip: one sentence or 2-4 compact metrics that explain the takeaway.
3. Primary visual: sized to fit within the inline preview.
4. Interaction controls: tabs, segmented controls, toggles, or filters only when they reveal meaning.
5. Detail area: tooltip, selected-item explanation, or compact table.
6. Footnote: source, timeframe, assumptions, and caveats.

For many-category data, show the top meaningful categories plus an "Other" bucket only when aggregation is disclosed. For long labels, wrap or truncate with full text in accessible labels/tooltips.

## Color and Type

- Build a small token set: background, surface, border, text, muted text, accent, semantic colors.
- Use Studio-like restraint: light native surfaces by default, soft borders, dark text, and Spotify green only as a purposeful accent.
- Do not infer a dark theme from Spotify/music data or from `prefers-color-scheme`. Dark artifacts require an explicit user request or a clear visual reason.
- Use color-blind-safe palettes for categorical data. Pair color with labels, shape, position, or pattern.
- Use tabular numbers for metrics and axes.
- Avoid one-hue palettes where every element is a shade of the same accent.

## Interaction

- Interactions should reveal detail, not hide the basic answer.
- Hover-only detail is not enough. Add click/focus behavior or visible labels for keyboard and touch users.
- Keep controls stable in size. Hover, selected, and disabled states must not shift layout.
- Do not make users toggle views just to find the default insight.

## Motion

- Animate only transitions that help the user follow change: sorting, filtering, selection, or revealing a comparison.
- Prefer transform and opacity. Avoid animating layout, width, height, or expensive filters when possible.
- Keep common transitions around 120-240ms with ease-out or ease-in-out timing.
- Honor `prefers-reduced-motion` by disabling nonessential animation.
- Do not animate frequent or repeated daily-use interactions for decoration.

## Library Selection

- Plain SVG/HTML/CSS: first choice for small, bespoke, accessible charts.
- Observable Plot: concise standard charts, facets, and small multiples.
- D3: custom scales, layouts, interaction, unusual marks, or polished bespoke SVG.
- Chart.js: quick common charts when customization needs are modest.
- ECharts: heavier dashboard-style charts, many series, or built-in interactions where the bundle cost is acceptable.
- Mermaid: simple diagrams only if it works within the artifact constraints; custom SVG is often more controllable.

Embed data in the page. Do not call external APIs or load remote datasets at runtime.
