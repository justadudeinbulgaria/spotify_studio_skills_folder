---
name: weather-forecast
description: Check live current weather and forecasts for a city or locality using Studio's existing web search.
---

# Weather

Use Studio's existing `spotify_cli websearch` command. Do not install another skill or rely on remembered weather data.

## Workflow

1. Resolve a city or locality before searching:
   - If the user names a forecast target, such as "weather in Tokyo", use it for this request. A forecast target is not evidence that the user lives there, so do not save it.
   - If the user explicitly states or confirms a locality as theirs, save the coarse city or locality with `memory_write(target="memory", content="Default weather locality: <city or locality>")`.
   - If no locality was given, call `memory_read(query="Default weather locality")`. When a saved locality exists, ask the user to confirm it before using it. When none exists, ask for their city or locality and ask them to confirm whether it should be their default.
   - Do not infer or derive the user's location from their profile, general memories, routines, account country, or timezone.
   - Do not save coordinates, a street address, or another precise location. Save only a city or similarly coarse locality.
2. Only run `spotify_cli websearch` after the forecast target is explicit or the user's default locality is confirmed. Search for live conditions and the requested forecast period. Include the region or country when needed to disambiguate the location.

```bash
spotify_cli websearch "Current weather and forecast for <city, region or country>. Include the observation time, temperature, feels-like temperature, today's high and low, precipitation chance, and notable wind. Prefer official national or local meteorological sources." --format json
```

3. Read any returned source citations. Prefer official meteorological sources and recent local observations. For severe weather or safety-sensitive decisions, cross-check the warning with a second authoritative source and recommend following local authority guidance.
4. If the search result does not clearly identify the place, observation time, or forecast date, refine the query once. If it remains ambiguous or sources materially disagree, say so rather than guessing.

## Response

Lead with current conditions and today's high/low. Mention apparent temperature, precipitation risk, and notable wind when useful. For multi-day requests, summarize the trend rather than listing every value. Identify the resolved location and the data's local observation time, use the user's customary units when known, and include source links when web search returns them. If links or requested fields are unavailable, say so rather than implying they were verified.
