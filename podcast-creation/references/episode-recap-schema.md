# Episode Recap Schema

Episode recaps are structured summaries written to memory after each episode. They enable cross-episode awareness: the agent reads recaps before creating a new episode to ensure fresh content and narrative continuity.

## Individual episode recap

Written via `memory_write(target="memory")` after every successful episode upload. 80-120 words.

### Format for daily/recurring shows

```
Episode recap (The Daily Drayne — Tuesday May 26th, 2026-05-26):
- Music featured: KNEECAP "Irish Goodbye", Getdown Services "Faith", Alex Ebert "Truth"
- Podcast highlights: Blindboy ep on parasocial relationships, Free State on Paul Simon and Irish football
- News: Legacy Act reporting bill, KNEECAP chart week, London 35°C heatwave
- Weather: Edinburgh 19°C breezy, London record heat
- Tone: warm Tuesday energy, opened with podcast highlights
```

### Format for series/thematic shows

```
Episode recap (Cobblestones — Daisy Terrace, 2026-05-05):
- Street: Daisy Terrace, off Slateford Road, Edinburgh
- History: Named after a flower market that operated 1890-1932
- Music: Idlewild "You Held the World in Your Arms", The Proclaimers "Sunshine on Leith"
- Landmarks: The old market wall (still visible), connection to Union Canal towpath
- Narrative hooks: mentioned Harrison Gardens as "just around the corner"
```

### Key fields

- **Music featured**: Artist "Song" pairs. Essential for deduplication across episodes.
- **Topics covered**: The substantive content. What someone would remember from listening.
- **Narrative hooks**: Threads left open for future episodes — forward references, teasers, unfinished stories. These create continuity when the agent picks them up in the next episode.
- **Tone/opening**: How the episode started and its overall energy. Helps the agent vary structure across episodes.

The specific fields vary by show type. A music discovery show needs music lists. A news show needs topic lists. A story series needs plot threads. Adapt the recap to what matters for freshness in that show.

## Arc summary (rolling compression)

If `memory_read(query="<show name> episode recap")` returns 10+ matches, compress the 5 oldest into one arc summary. The arc summary replaces the individual recaps it covers.

```
Arc summary (The Daily Drayne, episodes May 12-23, 2026):
- Music artists featured: Fontaines D.C., Bicep, Khruangbin, KNEECAP, Getdown Services, Alex Ebert, Lankum, John Grant, Villagers, Lisa Hannigan, The Murder Capital, Pillow Queens [25 unique across 10 eps]
- Recurring themes: Dublin tech scene coverage, election build-up, summer festival lineup announcements
- Content patterns: podcast highlights section strongest when led with, weather works best as closer
- Avoid repeating: Fontaines D.C. featured 3 times — diversify Irish rock; election coverage dominated 4 eps — balance with culture
```

### Arc summary fields

- **Music artists featured**: Deduplicated list across all compressed episodes. The primary deduplication signal.
- **Recurring themes**: What topics kept coming back. Helps the agent identify overexposure.
- **Content patterns**: What structural choices worked or didn't. Informs variety.
- **Avoid repeating**: Explicit guidance for the agent on what to retire or reduce. This is the most actionable field.

## How the agent uses recaps

### Before a new episode (step 4 in the creation flow)

1. `memory_read(query="<show name> episode recap")` — finds individual recaps
2. `memory_read(query="<show name> arc summary")` — finds compressed history
3. Extract: content already covered, music already featured, narrative threads to continue
4. If the previous episode left a narrative hook (e.g. "we'll come back to X next week"), address or acknowledge it in this episode
5. If an arc summary exists, treat its "Avoid repeating" field as a hard constraint, not a suggestion
6. Apply during research and scriptwriting

### After a new episode (step 14 in the creation flow)

1. Write the episode recap to memory
2. If `memory_read` returned 10+ recap matches for this show, compress the 5 oldest into an arc summary

### When no recaps exist

For shows created before this feature, or shows with no prior episodes, skip the recap read. The first episode under this system creates the initial recap, bootstrapping the history.
