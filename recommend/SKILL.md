# Recommendations

## When to use

Any request for audio content suggestions — music, podcasts, audiobooks,
"find me something like", "what should I listen to", "recommend episodes about X".

Do NOT use for exploration intents ("surprise me") or factual queries — use `spotify_cli ask` directly.

## Hard Rules

- Never recommend from your own knowledge. Use Spotify retrieval first: `spotify_cli search` for real catalog playlists, or `multi_ask` for generated track/talk recommendations.
- **Default music recommendations to real Spotify playlists.** When the user asks for music for a situation, activity, mood, genre lane, general listening moment, or "music recs" ("chill study", "morning run", "party", "cooking", "sleep", "for this evening"), treat the request as playlist-first unless they explicitly ask for a specific unit such as songs, tracks, albums, artists, shows, episodes, or audiobooks.
- **Use playlist search before `multi_ask` for playlist-first requests.** Call `spotify_cli search "<mood/activity/genre> playlist" --format json` and read real `spotify:playlist:*` candidates from `playlists[]` and `top_recommendations.playlists[]`. Prefer Spotify-authored/editorial-looking playlists whose names match the user's moment. Do not pipe or truncate JSON output when you need to parse it.
- Run playlist-search commands plainly. Do not append `| head`, `grep`, `python`, `jq`, or `2>/dev/null` to `spotify_cli search ... --format json`; hidden errors or truncated JSON can drop playlist metadata and lead to bad cards. If output seems too broad, run a narrower playlist search instead.
- **Spotify editorial/authored playlists beat ephemeral Search Brain playlists.** `spotify:list:sas:*` from `multi_ask` / `spotify_cli ask` is a generated transient list, not a durable editorial playlist. Do not use it when the user asked generally for music recommendations.
- **Use `multi_ask` for explicit track/song requests, talk recommendations, "more like this" track discovery, or after playlist search truly fails.** Call it directly as a registered tool, never via bash. If it fails after retry, use `spotify_cli ask` as a last resort and tell the user.
- **Results from Spotify retrieval are already verified** — do NOT re-verify them with `spotify_cli lookup`. Present real `spotify:*` catalog URIs confidently by name and URI.
- **`spotify:list:sas:*` URIs are not normal Spotify playlists** — they cannot be opened as playlist cards, cannot be played directly, and `playlist get` returns empty tracks. Never pass a SAS URI to `entity_card`, never show it as a clickable playlist link, and never tell the user to play or open it. When the user wants to play or save results that are SAS playlists, ALWAYS build a real persisted playlist: use `spotify_cli search` to find real track URIs for the recommended tracks, then `playlist create` + `playlist add`.
- When using `multi_ask` for track recommendations, do NOT make editorial swaps — use the tracks from `multi_ask`, not your own substitutions.
- Follow the workflow steps below IN ORDER. Do not skip or reorder steps.

## Workflow

### 1. Gather taste context

Priority: (1) `user.md` already in context, (2) `memory_read(query="taste signals")` for accumulated preferences, (3) `spotify_cli taste` as fallback. Don't refetch what you already have.

### 2. Choose retrieval route

- **Playlist-first route**: Use for music recommendations by default unless the user asks for songs, tracks, albums, artists, or another specific unit. The deliverable is real playlists, ideally Spotify editorial or Spotify-authored.
- **Specific-unit route**: Use when the user explicitly asks for songs, tracks, artists, albums, "more like this" tracks, or asks you to build a custom playlist from tracks.
- **Talk route**: Use for episodes, podcasts, and audiobooks.

### 3A. Real playlist search route

For playlist-first requests, run one or two focused catalog searches via bash:

```bash
spotify_cli search "mellow evening folk Americana playlist" --format json
spotify_cli search "Spotify folk Americana evening playlist" --format json
```

Use the JSON response:
- Read both `playlists[]` and `top_recommendations.playlists[]`.
- Prefer playlists with `author: "Spotify"` or obviously editorial names.
- Pick 2-4 playlists that match the user's moment. Do not include duplicates.
- If good real playlists are found, skip `multi_ask`; present those playlists and render their `spotify:playlist:*` URIs.
- If no good playlists are found after two searches, then use the `multi_ask` route only as a fallback. If `multi_ask` returns SAS-only lists, do the playlist search fallback below. If that also finds no real playlists, say you could not find strong playlist matches and ask whether track picks or a custom playlist would help; do not silently switch to songs.

### 3B. `multi_ask` route

For tracks, talk recommendations, or playlist-search fallback, produce 1-3 short queries for Spotify Search Brain.

**Rules:**

- **3-10 words per query** — the kind of thing you'd type into a search box. "melodic house Ben Bohmer Lane 8" not a prose paragraph.
- **Use specific names from context** — artist names, show names, podcast names from `user.md` and memory. Generic categories like "alternative rock" are almost always worse than specific names like "Radiohead OK Computer".
- **Do NOT write in first person.** Do NOT use "similar to" or "like".
- **Do NOT combine unrelated topics** into one query — split them into separate queries.
- **1 query** if the request has one dominant interest. **2-3 queries** if there are distinct interest threads.
- **Never exceed 3 queries.**
- **Focus on what the user WANTS TO FIND**, not what they've already listened to.
- **Relevance over completeness** — only include taste signals that genuinely inform this specific request.

**Examples:**

Bad (prose paragraph, first person):
> "I love melodic house — Ben Bohmer, Lane 8 are my go-tos. Looking for 5 tracks that blend electronic with acoustic elements."

Good (short, specific, multiple threads):
> queries: ["melodic house Ben Bohmer Lane 8", "electronic acoustic crossover tracks"]

Bad (generic categories):
> queries: ["alternative rock concerts", "true crime podcasts"]

Good (specific names from context):
> queries: ["Radiohead YUNGBLUD concerts", "Serial Casefile true crime deep-dive"]

Bad (unrelated topics crammed into one query):
> queries: ["indie folk concerts and true crime podcasts for road trips"]

Good (split by content thread):
> queries: ["indie folk concerts", "true crime road trip podcasts"]

Send to `multi_ask` **as a tool call** (it is a registered tool, not a bash command — never run it via the bash tool):

```json
{ "queries": ["melodic house Ben Bohmer Lane 8", "electronic acoustic crossover tracks"] }
```

The tool fires all queries in parallel to Search Brain and returns:
- `results[]` — per-query text responses from Search Brain
- `entities[]` — deduplicated Spotify entities with `uri`, `url` (open.spotify.com link), `type`, and `name` (when extractable)
- `queriesTotal` / `queriesSucceeded` — how many queries were sent and how many succeeded

### 4. Post-process results

- **If the user asked to create, make, or build a playlist**: ALWAYS create a real, persisted playlist on Spotify. Never satisfy this with a `spotify:list:sas:*` URI.
  - If `multi_ask` returned `type: "track"` entities, use those track URIs directly.
  - If `multi_ask` returned real playlist entities, use `spotify_cli playlist get <spotify:playlist:...>` to read their tracks, then create a new private playlist from those real track URIs.
  - If `multi_ask` returned only SAS playlist entities, extract the track names from the `results[].response` text and use `spotify_cli search` to resolve real track URIs before creating the playlist.
  1. Create a real playlist (always private unless the user explicitly asks for public): `spotify_cli playlist create "<descriptive name>" --description "<brief description>"`
  2. Add the tracks: `spotify_cli playlist add <new_playlist_uri> <uri1> <uri2> ...`
  3. Present the playlist name and URI to the user (do not auto-play — let the user decide)
  
  **Important**: Do NOT use `playlist get` on `spotify:list:sas:*` URIs — it returns empty tracks. Do NOT play the SAS URI — it disrupts the user's current playback.
  
  Name descriptively: "Upbeat Electronic", "Wednesday Soul & Folk", "Iran War Deep Dives", etc.
  Write a short description capturing the vibe or intent behind the playlist.

- **If the user asked for recommendations** (no playlist intent):
  - For playlist-first requests, present real Spotify playlists (`type: "playlist"` with non-null `url`) as the primary deliverable. These are usually better for mood/moment listening than generated lists because they open cleanly and are maintained by Spotify.
  - If `multi_ask` was used and returned SAS-only entities for a playlist-first request, run a **playlist search fallback**: `spotify_cli search "<mood/activity/genre> playlist" --format json`, read `playlists[]` and `top_recommendations.playlists[]`, then present real playlists if any are found. Do not downgrade to tracks; if the fallback finds zero playlist candidates, say so and ask whether tracks or a custom playlist would be useful.
  - Then present real tracks, albums, artists, shows, episodes, or audiobooks using `entities[].name` and `entities[].url` for clickable links.
  - For SAS playlist entities, summarize the named list or vibe from `entities[].name` / `results[].response`, but do not show the SAS URI as a link and do not render it as a card.
- **Talk content** (episodes, podcasts, audiobooks): same rules — create a real playlist if requested, otherwise list with brief explanations.

### 5. Render entity cards

After your prose summary (and before/after persisting taste signals), call `entity_card` **once** with all renderable recommended URIs so the user gets a visual card row in the chat:

```text
entity_card(uris=["spotify:track:a", "spotify:track:b", "spotify:track:c", ...])
```

- Renderable URIs are real catalog URIs only: `spotify:track:*`, `spotify:album:*`, `spotify:artist:*`, `spotify:playlist:*`, `spotify:show:*`, `spotify:episode:*`, `spotify:audiobook:*`, or `spotify:chapter:*`.
- Never include `spotify:list:sas:*` in `entity_card`.
- Group all renderable recommended URIs into one call — the client renders them as a horizontal scrollable row automatically when there is more than one.
- Emit this card when at least one renderable Spotify URI is available. If the only returned entities are SAS lists, skip `entity_card` and use prose plus the SAS-specific form below.
- The card shows artwork, title, and subtitle from Spotify's catalog automatically. You do not need to pass image URLs or titles.

### 6. Offer actions

After the entity card, or after prose when the card is skipped for SAS-only results, call `show_form` with options appropriate to the content type returned by Spotify retrieval. Pick the set that matches the dominant entity type you presented:

**Tracks** (most common — `type: "track"`):
```
show_form(type="single-select", options=[
  { id: "play", text: "Play these now" },
  { id: "save", text: "Save as a playlist" },
  { id: "queue", text: "Add to my queue" },
  { id: "more", text: "Show me more" }
])
```

**Real playlists** (`type: "playlist"` with non-null `url`):

If you presented multiple playlists, every action option must name the target playlist. Do not show ambiguous global options like "Play this playlist" or "Save a private copy" after multiple playlist cards. Prefer one play option per playlist plus a refresh option:

```
show_form(type="single-select", label="Which playlist should I play?", options=[
  { id: "play_americana_icons", text: "Play Americana Icons" },
  { id: "play_singer_songwriter_mix", text: "Play Singer-Songwriter Mix" },
  { id: "play_women_of_acoustic", text: "Play Women of Acoustic" },
  { id: "more", text: "Give me something else" }
])
```

If you presented exactly one playlist, still name the playlist in the actions:

```
show_form(type="single-select", options=[
  { id: "play", text: "Play Americana Icons" },
  { id: "save", text: "Save a private copy of Americana Icons" },
  { id: "more", text: "Give me something else" }
])
```

**SAS playlists** (`type: "list:sas"`):
```
show_form(type="single-select", options=[
  { id: "save", text: "Build a real playlist from these" },
  { id: "more", text: "Show me more" }
])
```

**Talk content** (episodes, shows, audiobooks):
```
show_form(type="single-select", options=[
  { id: "play", text: "Play the first one" },
  { id: "queue", text: "Queue it up" },
  { id: "more", text: "Show me more" }
])
```

**Artists or albums** (browsing intent):
```
show_form(type="single-select", options=[
  { id: "play", text: "Play top tracks" },
  { id: "more", text: "Show me more like this" }
])
```

**Handling the response:**
- "play" or `play_<playlist_name>` → `spotify_cli play <selected_renderable_uri>`. For tracks, also queue the remaining renderable track URIs. For multiple playlist results, map the selected visible playlist name back to its exact `spotify:playlist:*` URI. Never play SAS URIs.
- "save" or `save_<playlist_name>` → `spotify_cli playlist create` + `playlist add` with a descriptive name. **For real playlist results**: first use `spotify_cli playlist get` to read real track URIs for the selected playlist only. **For SAS results**: first use `spotify_cli search` to resolve real track URIs from the track names in the response, then create + add.
- "queue" → `spotify_cli queue add` for each renderable URI. Never queue SAS URIs.
- "more" → re-run the workflow with refined or adjacent queries.

**Skip the form when:**
- The user already stated a specific intent ("make me a playlist", "play something") — just do it.
- The recommendation is a single item with obvious next action.

### 7. Explain and persist

- Explain **what** (resolved names), **why** (which taste signals drove it), and **how to listen**.
- After EVERY recommendation: `memory_write(target="user", content="Taste signal: <synthesized insight>")` — immediately, not at session end.

## Constraints

- `multi_ask` fires parallel queries, each with 60s timeout — retry once on transient errors
- Gateway cannot create talk playlists — chain `playlist create` + `playlist add` yourself
- **Tool calls vs bash**: `multi_ask`, `entity_card`, `show_form`, and `memory_write` are registered tools — call them directly. Only `spotify_cli` commands (search, playlist create/add/get, play, queue, taste, lookup) go through bash.
