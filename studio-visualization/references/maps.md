# Map Visualization Guidance

Use this reference for maps, geography, origin/location visuals, city/country comparisons, routes, and travel/location dashboards. Maps are powerful but easy to misuse in Studio's small inline viewer, so treat them as geographic explanations rather than decorative backdrops.

## When to Use a Map

- Use a map only when location is central to the user's question.
- If the main story is rank, volume, or share, lead with a bar/table/dot plot and use the map as supporting context.
- If all points sit in one small region, use a local or regional locator map instead of a world map.
- If points are split across distant clusters, prefer small multiples or insets over a single zoomed-out map.

## Viewport and Geometry

- Fit the viewport to the data. Do not default to a full world map when the data only covers a country, region, or a few cities.
- Choose projection by purpose: local/regional locator maps can use simple projected coordinates; global comparisons need a named projection and a short note.
- Do not hand-code coastlines for artifacts that imply geographic accuracy. Use embedded simplified GeoJSON/TopoJSON, a trusted local asset, or clearly label the result as a schematic locator.
- Keep basemap detail quiet: land, borders, and graticules are context, not the data.
- Avoid map tiles or remote basemap services; the artifact cannot rely on runtime network access.

## Data Integrity

- Derive all map summary chips, counts, rankings, and labels from the same data array used to draw the marks. Do not hand-write counts that can drift.
- Include provenance for geographic fields: source of location, latitude/longitude, coordinate precision, and confidence where relevant.
- Make the meaning of location explicit: birthplace, hometown, band formation city, current base, venue, market, or listener location are different claims.
- For uncertain or region-level locations, encode uncertainty in the label or note rather than plotting a false exact point.
- Treat missing coordinates visibly: list them, exclude with a count, or use a non-map fallback.

## Encodings

- Use position for location and reserve size/color for one or two meaningful variables.
- If dot size encodes a metric, scale by area and include a compact size legend.
- Avoid color categories when position and labels already carry the meaning; use color only for grouped geography or semantic categories.
- Direct-label important points, but do not label every overlapping mark. Pair the map with a ranked list or table for full detail.
- For dense city clusters, use jitter only when disclosed, or use callouts/cluster labels/insets.

## Interaction and Accessibility

- Hover-only detail is not enough. Provide click/focus selection and a persistent detail panel for keyboard and touch users.
- Dots and list rows should support keyboard focus plus Enter/Space selection; Escape may clear selection.
- Keep selected states synchronized between the map and detail list.
- Give the SVG an accessible title/description and give each point an `aria-label` with name, place, metric, and any uncertainty.
- Make sure the core insight is visible without interaction.

## Studio Layout Pattern

For the inline viewer, prefer this structure:

1. Specific title and timeframe.
2. One sentence insight plus data-derived chips.
3. Focused map or map small multiples sized to the data's geography.
4. Persistent detail panel or compact ranked list.
5. Source, timeframe, location definition, coordinate precision, projection, and assumptions.

For origin maps like artists, venues, or people, a focused locator plus ranked list usually beats a full world map. The map answers "where"; the list answers "how much" and keeps the comparison readable.
