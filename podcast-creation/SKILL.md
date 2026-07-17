---
name: podcast-creation
description: End-to-end podcast episode creation — show management, episode workflow, recurring episodes, multi-show support, and memory-backed briefs
---

# Creating Podcast Episodes

## User-Facing Output Contract

Any visible assistant text is the product surface. During production, user-facing output is limited to:

- required interactive plan or confirmation forms before production starts;
- occasional human-readable progress updates for interactive runs, including one immediately before any long blocking wait;
- concise listener-facing delivery after upload, with the playable episode link/card and useful notes about linked sources;
- a clear fatal error when the run cannot continue;
- concise non-fatal issue notes only when they affect the delivered episode.

Use progress updates to reassure, not debug. Good progress updates name listener-facing milestones. In interactive runs, send one before each long step that can leave the chat quiet for more than about 30 seconds, especially before audio synthesis and before `wait_for_episode_ready`. Because blocking tools cannot speak while they run, the update must come before the tool call, not after it starts.

- "I have the brief and I'm turning it into a full episode now."
- "The script is ready, and I'm creating the episode audio."
- "The audio is ready. I'm adding chapters and source links now."
- "It's uploaded; I'm waiting briefly for Spotify to finish processing it."
- "The episode came out shorter than planned, so I'm expanding it once before I upload."

Keep production telemetry internal: audio chunk labels, chunk counts, file paths, stitch output, `duration_ms`, millisecond start offsets, timeline calculations, word-count math, memory plumbing, and implementation-stage narration. That means no chunk counts, chunk names, raw duration values, timestamp math, "no binding in memory", "establishing binding", or memory-search commentary in visible text. Do not summarize chunk creation or stitching to the user. Engineering debug detail is only appropriate when the user explicitly asks for it.

Readable chapter notes are allowed when chapters have been derived and the user is waiting. Format them as a short list with approximate `MM:SS` timestamps and plain titles:

```text
I derived these chapters:
- 00:00 - Welcome: Edinburgh in Early July
- 01:32 - The Lawn This Week: Mowing Smart
- 03:17 - Going Deeper on Buttercup
```

Use no `Ch1` labels, no arrows, no raw millisecond offsets, no chunk references, no gap math, and no "all gaps are over 30 seconds" commentary in visible text.

Never combine raw chapter math with a `write` call. Either write the timeline silently, or share only the readable chapter-note format above.

When a `single-select` asks for a preference or presents content or plan choices, include "Something else" or an equivalent "A different..." option and accept free text. Do not present suggestions as exhaustive. Closed action confirmations such as play/open/done may remain action-only.

## Prepared Brief Entry

When the prompt names a memory record whose content begins `Prepared podcast brief`, read that record before any generic first-run check. Validate it against `./references/prepared-brief-schema.md`.

If the record is complete and `Research complete: yes`, enter **prepared-brief mode**:

- bypass `Daily podcast preferences` first-run and use the prepared brief as the production brief
- preserve its ordered segments, exclusions, completion cues, deferral conditions, confidence, and safety notes
- skip generic subject research; domain research is already complete
- use its source ledger as the companion ledger, resolving only missing Spotify entity URIs that the brief explicitly names
- keep canonical ownership here for scriptwriting, voice selection, show binding, cover, TTS, timeline, upload, artifact registration, delivery, and episode recap

If any required field, segment field, or source mapping is missing, stop and name the missing fields. Do not fall back to generic research or invent domain content. `Run mode: automated` follows all automated-run rules below.

## First-Run Detection

Skip this section in prepared-brief mode. Otherwise check: does `Daily podcast preferences` exist in memory? No → read and follow `./references/first-run.md`. Yes → proceed below.

## Invocation

When the prompt names a standard memory record, such as `Daily podcast preferences`, that record is the brief — read it with `memory_read` before anything else. Use the newest version by `Updated at`. Parse into: subject, language, TTS locale, show language, sections, tone, length, ordering, exclusions. If missing or too vague, stop and say what's needed. Records beginning `Prepared podcast brief` use **Prepared Brief Entry** instead.

When no record is named, infer the topic and requested language from the user's request and follow
the standard flow. Language resolution is: existing show binding, explicit request, daily
preferences, then English by default.

**`Daily podcast preferences`:** `Coverage` → sections. `Generation defaults` → language, TTS locale, show language, length, order, tone, pace. `Shared profile` / `Household` → filtering. `Custom topics` → explicit lookups. `Delivery` → scheduling only. Build an internal brief from the record before researching.

**Automated runs (routines):** Inherit all decisions from the show binding. Skip `show_form` and progress narration. If the binding is missing, stop and report.

## Show Management

Every episode belongs to a show.

1. Determine show identity from request or memory context.
2. **Read the show binding** — `memory_read(query="<show name> show binding")`. Not optional for existing shows — it determines language, voice, naming, length, and cover.
3. Check `spotify_cli sts shows list --format json`. Create if needed with `sts shows create --language <show-language>`.
4. `register_artifact(type="show", uri="<show_uri>", name="<show name>")`

When the preflight `sts shows list --format json` result is still current in the same episode run, reuse it for show existence checks instead of listing shows again.

**Binding template** — write after the first episode, refresh after every subsequent one. The first interactive episode establishes language, voice, cover style, tone, naming, and length — subsequent runs inherit via this binding:

```text
memory_write(
  target="memory",
  content="Podcast show binding:
- Source markdown: [record name]
- Show URI: [spotify:show:...]
- Show name: [show name]
- Theme: [one-line show concept]
- Language: [display name]
- TTS locale: [BCP-47 locale, e.g. it-IT]
- Show language: [Spotify language code, e.g. it]
- Voice: [voice id]
- Style: [tone summary]
- Naming convention: [pattern]
- Typical length: [range]
- Episodes done: [comma-separated topic list]
- Last episode recap: [80-word summary of most recent episode content]
- Visual style brief: [art direction for all episode covers — medium, palette, composition, mood. Derive from the show's theme; avoid defaulting to the same aesthetic for every show]
- Cover image: [disk path of most recent episode cover]
- Cover prompt: [full prompt used for the most recent episode cover]"
)
```

Users may have multiple shows. Match requests to existing shows when the topic fits; create new shows otherwise. When driven by named memory records, use the record name as part of the show identity.

## Core Principles

**Prefer Spotify-native references.** When the script mentions a track, artist, album, show, or episode that exists on Spotify, capture the URI during research and include it as a `spotify_entity` companion in the timeline. Use `link` companions for off-Spotify sources (articles, pages). Both can appear for the same segment. If a search returns ambiguous results (wrong artist, cover version, title mismatch), omit the `spotify_entity` rather than ship a wrong URI.

**Every Spotify URI must be catalog-verified.** URIs from websearch results, browser page content, memory, or any source other than `spotify_cli search` / `spotify_cli lookup` are untrusted. Never embed an unverified URI in the timeline, description, entity_card, or show notes. See step 7's URI trust rule for the verification procedure.

**Segment-to-source integrity.** Each script segment maps 1:1 to a source or topic. This mapping drives chapters, timeline companions, and description timestamps. Don't reorder or merge segments after assignment.

**Person context.** When naming someone, briefly explain who they are in one clause — listeners can't look someone up mid-sentence.

**Be the listener's eyes.** Describe visual content verbally. Screenshots, charts, album art — if it matters to the segment, say what's in it.

**Readable manuscript on request.** If the user asks for the manuscript or transcript, provide the final narration as a readable script. Remove chunk boundaries, file paths, SSML, `duration_ms`, millisecond offsets, and other production metadata.

## Error Handling

**Non-fatal** (continue, report in delivery): `register_artifact` failure, timeline setting, memory writes, normalization, image compression.
**Fatal** (stop): TTS failure, upload failure, show creation failure.

## Episode Creation Flow

### Preflight

1. **Check connectivity** — `spotify_cli sts shows list --format json`. Fail → stop with clear message.

1a. **Establish the exact date** — Run `date "+%A, %B %-d, %Y"` before using today, tomorrow, weekdays, dated episode titles, or date-led scripts. Use that command output as canonical. Never infer weekdays from model knowledge or memory.

### Plan

2. **Resolve the brief** — Parse the memory record (if any) into a concrete episode brief: show, language, TTS locale, show language, length, sections, tone, exclusions. In prepared-brief mode, also retain the owner skill, run mode, ordered segments, source ledger, safety notes, cover concept, and recurring workflow. Fetch and validate the locale against the current catalog by following `podcast-audio/speak-voices.md`. Fetch the voice catalog once per episode run and carry the resolved locale and voice into audio generation.

3. **Gather show context (interactive only)** — For existing shows: read binding, list recent episodes, present covered topics so the user can pick a fresh topic. Skip for: new shows, automated runs, topic already specified. If a binding or preference record is missing, keep that internal; say what you can do next in listener-facing terms, such as "I found the existing show and recent episodes. What should this one cover?"

4. **Read episode history** — Retrieve previous episode content for freshness. See `./references/episode-recap-schema.md`.
   1. `memory_read(query="<show name> episode recap")`
   2. `memory_read(query="<show name> arc summary")`
   3. Extract: content covered, music featured, narrative threads, topics to avoid
   4. If the previous episode left a narrative hook, address or acknowledge it
   5. If an arc summary exists, treat its "Avoid repeating" field as a hard constraint
   6. Apply during research and scriptwriting

   Applies to all existing shows. Skip for new shows or if no recaps exist yet.

5. **Confirm plan (first episode of a new show only)** — `show_form` with topic, language, length, compatible voice, segments, and **visual style**. In prepared-brief mode, also include a **What shaped this episode** section with 1-3 current or local findings from the brief, each paired with its source category and region; this reveals useful reasoning without reading URLs aloud. Derive a visual style brief from the show's theme — this defines the art direction for ALL episode covers. The brief must pin down a specific **technique** (e.g. "flat vector silhouettes", "ink line illustration", "risograph print"), not just a mood. Also specify: background treatment (solid black, white, textured), colour strategy (single accent colour, duotone, limited palette), and composition approach (centered object, split composition, full bleed). Vague briefs like "bold illustration" produce inconsistent results across episodes. Present it in the plan. Skip when binding exists or automated.

### Research

6. **Gather material** — In prepared-brief mode, skip generic research and use the supplied segments and facts; do not add unsupported domain claims. Otherwise adapt to content source: `spotify_cli ask`, web browsing, listening history, brief sections. Use `--headless` for automated browser research. Batch same-domain fetches with `Promise.allSettled`.
   - If episode recaps exist from step 4, steer research away from already-covered content.
   - For `Daily podcast preferences`, only gather what enabled sections need. Drop sections with no meaningful update.

7. **Build companion ledger** — In prepared-brief mode, validate and use the supplied source ledger, keeping every source attached to its declared segment. For all other briefs, resolve companion material before writing the script. For every segment, track:
   - Spotify URIs (`spotify_cli search` or `spotify_cli lookup`) for any music, podcast, artist, or audiobook mentioned
   - Source URLs for articles, pages, or papers cited

   If a segment references a Spotify entity and you don't have the URI yet, resolve it now with `spotify_cli search "<artist> <track>"` — don't defer to later. This ledger feeds the timeline in step 11.

   **URI trust rule:** Only URIs returned directly by `spotify_cli search` or `spotify_cli lookup` are trusted. Any URI encountered in websearch results, browser page content, or other non-catalog sources must be verified with `spotify_cli lookup <uri>` before entering the ledger. If lookup returns empty, exits non-zero, or the metadata (title, artist) doesn't match the intended entity, discard the URI and try `spotify_cli search` with the entity's name instead. If search also fails, omit the companion rather than embedding a dead link.

### Script

8. **Write the script** — Follow `podcast-scriptwriting` skill in the resolved episode language. Resolve one internal target duration before drafting: if the request or binding gives a range, aim at the midpoint, not the lower bound. Target: `minutes x 165 = words` for Speak voices, with a hard floor of `minutes x 155 words`. Treat "about N minutes" and "under N minutes" as a real target near N, not permission to be materially shorter; "under five minutes" should still land around 4:30-5:00 unless the user asked for a brief update. Verify word count internally before synthesis. Do not start audio generation if the narration is below the hard floor; expand underdeveloped segments with researched substance first. If the draft is between the floor and target, make one focused expansion pass when source material supports it. In prepared-brief mode, improve spoken structure and transitions without dropping or weakening supplied actions, rationale, completion cues, deferral conditions, confidence, exclusions, or safety notes.
   - **Cross-episode freshness:** Never repeat the same song in consecutive episodes (match artist names case-insensitively; ignore punctuation differences). Vary opening structure. Reference previous episodes naturally. Skip topics/artists from the last 3 episodes unless genuinely new.

### Produce

9. **Generate cover image** — Every episode gets a unique cover. Once the final script exists, cover generation and compression may run independently from audio synthesis when tool availability allows. Build the prompt by concatenating the show's `Visual style brief` (from the binding) with an episode-specific content description:

   ```
   [Visual style brief from binding]. [Episode-specific scene/subject description]
   ```

   The style brief is the constant (palette, medium, composition); the content description changes per episode. Describe episode subjects as concrete symbolic objects, not abstract data visualizations — concrete objects keep the visual technique consistent. If no style brief exists yet (first episode or legacy show), derive one from the show's theme before generating.

   After `generate_image`, compress to < 1 MB JPEG, writing the result under `$SC_ARTIFACTS_DIR`. **On macOS**, use `sips` on the `Disk path` from the `generate_image` result:

   ```
   sips -z 900 900 -s format jpeg -s formatOptions 70 "<Disk path from generate_image>" --out "$SC_ARTIFACTS_DIR/ep-cover.jpg"
   ```

   **On Windows/Linux** (`sips` is macOS-only), or if the tool result reports no disk path, use the browser-canvas method in `./references/image-compression.md` on the served image URL. Never try to download the image URL with a shell command — no downloader (`curl`, `wget`, `python`) is allowlisted, so the browser-canvas method is the only URL-based route. Use the paths from tool output directly: do not use command substitution, backticks, `$(...)`, globs, `ls`, `find`, or fallback shell expressions to discover the generated image path. Cover MUST be ready before upload — no way to add it after. The cover is a support asset, not the user-facing artifact: do not call `register_artifact` for the cover image.

10. **Generate audio** — Follow `podcast-audio` skill. Resolve and validate the `TTS locale` and compatible voice together. Voice: binding → compatible `memory_read(query="agent voice preference")` → current catalog fallback from `speak-voices.md`. In interactive runs, send the "script is ready" progress update before the first synthesis call.

11. **Build timeline + description** — Walk the companion ledger from step 7 and the internal audio assembly record from step 10. The timeline MUST include:
    - **Chapters** for every segment (at least 2, first at 0 ms, 30 s minimum gap)
    - **`spotify_entity`** for every Spotify URI in the ledger — place it inside the chapter where the entity is discussed
    - **`link`** for every source URL in the ledger
    - **`image`** companions when the show style warrants them (see `./references/timeline.md`)

    A chapter about "Andrew Bird's new album" that doesn't include a `spotify_entity` for the track URI is incomplete. If no companions were resolved during research, return to step 7 before building the timeline.

    **Pre-build URI gate:** Before assembling the final timeline JSON, verify every `spotify_entity` URI in the companion ledger was catalog-resolved in step 7. If any weren't, resolve them now using step 7's URI trust rule before assembling the timeline.

    ```json
    {
      "items": [
        { "chapter": { "title": "Introduction", "start_time_ms": 0 } },
        {
          "chapter": {
            "title": "Andrew Bird — Sisyphus",
            "start_time_ms": 24000
          }
        },
        {
          "spotify_entity": {
            "start_time_ms": 28000,
            "duration_ms": 20000,
            "uri": "spotify:track:4uLU6hMCjMI75M1A2tKUQC"
          }
        },
        {
          "link": {
            "start_time_ms": 50000,
            "duration_ms": 15000,
            "url": "https://pitchfork.com/reviews/..."
          }
        },
        { "chapter": { "title": "Wrap Up", "start_time_ms": 120000 } }
      ]
    }
    ```

    Companions must not overlap — sort by `start_time_ms`, ensure `start + duration` ≤ next `start`. Chapters don't participate in overlap checks. See `./references/timeline.md` for full validation rules.

    Also build a timestamped description — one line, `<p>` tags for line breaks:

    ```
    Summary text<p></p><p>(00:00) - Intro</p><p>(01:30) - Segment</p><p>AI-generated narration.</p>
    ```

    Rules: opening summary plain text (no `<p>`). Timestamps `(MM:SS)` two digits each. Calculate internally from the audio assembly record. No hashtags or promotional language. Must end with `<p>AI-generated narration.</p>`.

    Pass the description inline, double-quoted, as the `--description` argument in step 12. Do not build it with `$(...)` or backticks — command substitution is blocked even inside double quotes.

### Upload

12. **Upload** — Cover cannot be added after creation. `<audio>` and `<cover>` must be `$SC_ARTIFACTS_DIR` path:

    ```
    spotify_cli sts episodes create --name "<title>" --file <audio> --description "<desc>" --show-id <uri> --image-file <cover> --language <show-language>
    ```

    Capture the returned `spotify:episode:...` URI, then immediately call `register_artifact` to register the episode artifact before readiness polling or delivery:

    ```
    register_artifact(type="episode", uri="<episode_uri>", name="<episode title>")
    ```

    Call `register_artifact` for both interactive and automated runs. Do not call `register_artifact` for the cover image. If `register_artifact` fails, continue the workflow and report the failure in delivery.

13. **Wait for ready** — In interactive runs, first send "It's uploaded; I'm waiting briefly for Spotify to finish processing it." Then call `wait_for_episode_ready(episodeUri="<uri>", maxAttempts=4)` so the chat is not silent for the default multi-minute poll. If still NOT_READY, deliver with "still processing" language and invite the user to try again shortly. Do not promise proactive notification ("I'll let you know") unless you actually create a monitor, routine, or follow-up. In automated runs, use the default readiness wait. Deliver anyway if still NOT_READY.

### Deliver

14. **Deliver + set timeline in one turn.** All in the same response:
    - Text with markdown links (`https://open.spotify.com/episode/ID`) — never bare `spotify:` URIs
    - If companions are present, mention in the delivery: "Linked tracks and sources should appear in the player within a couple of minutes."
    - `entity_card(uris=[...])`
    - `show_form` with play/show/done (skip for automated)
    - `set_chapters_when_ready(episodeUri, timelineFile)`

### Persist

15. **Refresh binding + write episode recap** — Two `memory_write` calls in the same turn. Both mandatory.

    **First:** binding refresh — update language, TTS locale, show language, voice, naming, length, cover, visual style brief, append to "Episodes done", set "Last episode recap" (80 words).

    **Second:** standalone recap:

    ```
    memory_write(target="memory", content="Episode recap (<show name> — <episode title>, <date>):\n- Music featured: [Artist \"Song\", ...]\n- Topics covered: [key subjects]\n- Narrative hooks: [threads for future episodes]")
    ```

    80-120 words. See `./references/episode-recap-schema.md`. Future episodes read these in step 4.

    **Rolling compression:** If recap search returns 10+ matches, compress the 5 oldest into an arc summary before writing the new recap.

## Recurring Episodes

After a first interactive episode, offer recurrence via `create_scheduled_routine`. For a standard brief, use a short prompt referencing the show. For a prepared brief with `Recurring workflow`, use that owner-supplied workflow so the routine re-enters the owner skill and refreshes domain research before returning here. Never create a prepared-brief routine that invokes `podcast-creation` directly. If the episode came from an existing schedule (e.g. `Daily podcast preferences`), do not offer — the schedule already exists.
