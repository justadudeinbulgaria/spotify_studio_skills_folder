# Timeline Format

Reference for building `timeline.json` — the chapter markers and in-player companion content (images, external source links, Spotify entity cards) that ride alongside every episode.

## Push the timeline

After the episode is READY, push a single `timeline.json` that carries chapters and all companions in one call:

```
spotify_cli sts timeline set --episode-id <EPISODE_URI> --from-file timeline.json
```

Use `set_chapters_when_ready(episodeUri, timelineFile)` to retry automatically. If calling manually, verify with `spotify_cli sts timeline get <EPISODE_ID>`.

## Verifying a pushed timeline

Three backend behaviors make a successful `timeline set` look like a failure. Expect all three:

1. **`timeline set` returns an empty body on success.** The response is `{"items":null}`, not an echo of what was stored. Call `timeline get` to verify.
2. **Companions propagate slower than chapters.** `episodes status = READY` only confirms the audio is processable. Companions can take an additional 60-90 seconds. A `timeline get` immediately after READY may show chapters without their companions — that's propagation lag, not data loss.
3. **`timeline get` does not echo `url` fields.** For image and link companions, the response omits `url` and keeps the opaque `companion_uri`. A non-empty `companion_uri` at the expected timestamp is the proof the link is live.

If companions are genuinely missing after 2-3 minutes, re-push `timeline set` — the endpoint is idempotent.

## Data model

Each entry in `items` is one of four kinds: `chapter`, `image`, `link`, or `spotify_entity`. A single time window can contain multiple companion items; they must not overlap in time with each other. Chapters are independent and do not overlap with companions.

```json
{
  "items": [
    {"chapter": {"title": "Introduction", "start_time_ms": 0}},
    {"chapter": {"title": "New Music", "start_time_ms": 45000}},
    {"spotify_entity": {"start_time_ms": 50000, "duration_ms": 20000, "uri": "spotify:track:4uLU6hMCjMI75M1A2tKUQC"}},
    {"image": {"start_time_ms": 75000, "duration_ms": 15000, "image": "img_01_a.jpg", "url": "https://example.com/review", "title": "Album review"}},
    {"chapter": {"title": "Deep Dive", "start_time_ms": 120000}},
    {"link": {"start_time_ms": 130000, "duration_ms": 25000, "url": "https://example.com/article"}},
    {"spotify_entity": {"start_time_ms": 160000, "uri": "spotify:episode:2abc3def4ghi"}},
    {"chapter": {"title": "Wrap Up", "start_time_ms": 270000}}
  ]
}
```

## Validation rules

- **Chapters:** at least 2, first at `0 ms`, strictly increasing `start_time_ms`, `title` required. Every `start_time_ms` must be strictly less than the episode's audio duration. Enforce 30 s minimum gap between chapters — merge short chapters with their neighbour.
- **Images:** positive `duration_ms`, local file path in `image` (JPEG/PNG, ≤ 1 MB, ≤ 4096×4096). Optional `url` (tap-through) and `title` (alt text).
- **Links:** positive `duration_ms`, valid HTTPS `url`.
- **Spotify entities:** `uri` is required (full `spotify:type:id`). `duration_ms` is optional but must be positive when present. Only URIs returned directly by `spotify_cli search` or `spotify_cli lookup` are trusted. Any URI encountered in websearch results, browser page content, or other non-catalog sources must be verified with `spotify_cli lookup <uri>` before inclusion. If lookup returns empty, exits non-zero, or the metadata (title, artist) doesn't match the intended entity, discard the URI and try `spotify_cli search` with the entity's name instead. If search also fails, omit the companion rather than embedding a dead link.
- **Companion non-overlap:** sort images, links, and `spotify_entity` items by `start_time_ms`; each item's `start + duration` must be ≤ the next item's `start`. Chapters are not included in this check.
- Chapter titles should match the description timestamps.

## Companion selection rules

**Preference order:** if the reference exists on Spotify, use `spotify_entity`. Use `link` for off-Spotify destinations. Include both when you want listeners to have the Spotify card and the original source.

**No duplicate artwork:** when a `spotify_entity` is present, do NOT add an `image` of the same entity's artwork — the card already renders it. Only pair an `image` with a `spotify_entity` when the image is editorially distinct (chart, infographic, screenshot).

**Image + link default:** if you have a representative image plus one canonical source URL for the same story, prefer one `image` item with `url` set. Use standalone `link` for additional URLs or when there is no good image.

## Placing companions inside a chapter

For a chapter spanning `[chapter_start, chapter_end)`, place N companions by dividing the window into N equal slots. Keep a 1-second buffer between companions to avoid edge-case overlaps.

## Timestamp calculation

1. Each `tts synthesize` call returns `duration_ms` — use that directly.
2. Add 300 ms (or whatever `--silence-ms` value was used) per gap between segments.
3. Chapter start for segment N = sum of `duration_ms` values for segments 0..N-1, plus silence gaps.
4. Assert all timestamps against the assembled audio duration before pushing.

## Companion images

Generate per-chapter companion images with `generate_image` when the show style warrants it. Compress to ≤ 1 MB JPEG, writing the result under `$SC_ARTIFACTS_DIR`:

```
sips -z 1400 1400 -s format jpeg -s formatOptions 70 "<generate_image output path>" --out "$SC_ARTIFACTS_DIR/img_01_a.jpg"
```

Name files `img_<chapter>_<slot>.jpg` (e.g. `img_01_a.jpg`, `img_01_b.jpg` for multiple images in one chapter).

The `timeline set` command uploads each local image file to Spotify's image store automatically — no separate upload step is needed. These image paths must be under `$SC_ARTIFACTS_DIR`
