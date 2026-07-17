---
name: podcast-audio
description: Audio generation for podcasts — TTS provider integration, chunking, chapter timing
---

# Podcast Audio Production

## Messaging

All user-facing messages are plain assistant text. Any text you produce appears as a chat bubble.

Treat audio generation as an internal assembly step. Parse command output into an internal assembly record, then use that record for timeline construction, upload, and error handling. Parse each `duration_ms` value into that internal record; keep stitch output internal. Never put `duration_ms`, chunk numbers or filenames, millisecond start offsets, internal timeline calculation, raw seconds or minutes, percentage or threshold math, or word-count math in user-facing text, forms, final delivery copy, or a requested manuscript.

For interactive runs, a listener-friendly milestone is required before any step likely to leave the chat quiet for more than about 30 seconds. Keep it short and human, and send it before the blocking tool call starts:

- "I'm creating the episode audio now."
- "The audio is ready; I'm adding chapters and source links."
- "Spotify is processing the upload now."
- "The episode came out shorter than planned, so I'm expanding it once before I upload."

Do not narrate chunk creation, chunk completion, stitching, file names, command output, raw durations, timestamp math, chapter timestamp calculations, retry mechanics, or provider failure mechanics unless the user explicitly asks for engineering detail.
After each TTS batch, do not send a visible "chunks done" update. Inspect the output internally and
continue the next batch, stitch, or upload step silently until a listener-facing milestone is needed.

## Language Check

Fetch the current catalog as described in `skills/podcast-audio/speak-voices.md`, then resolve one
primary language for the whole episode. The catalog's voices define the supported TTS locales.

Resolution order:

1. Existing show's `TTS locale` and `Show language` binding.
2. Language explicitly requested for this episode or show.
3. `Daily podcast preferences` generation defaults.
4. If still ambiguous, use the catalog's default voice and its locale.

When a language has multiple catalog locales, use the user's regional or accent preference when
known. Otherwise prefer the default voice's locale, then the first matching catalog entry.

If the requested language is unsupported, stop and name the supported languages. Do not silently
fall back to English. Mixed-language episodes are not supported: translate incidental phrases into
the episode language or ask the user to choose one primary language.

## Provider Check

1. Check memory for the **show's established voice** first — each show may have its own voice.
2. If no show-specific voice, read the **agent's voice preference**: `memory_read(query="agent voice preference")`.
3. Resolve configured IDs through the current catalog's active IDs and aliases. Treat removed,
   unknown, or locale-incompatible IDs as unset.
4. If no compatible voice is configured, use the selection fallback from `speak-voices.md`.
5. When only one voice is compatible with the resolved locale, name the selected voice to the user before synthesis.
6. Never infer the locale from an arbitrary voice ID while planning. Use the current catalog entry
   to validate and persist the episode locale; synthesis only needs the selected voice ID.

---

## Provider: Speak (via spotify_cli)

### Generating Audio

For each script segment, synthesize using the `tts synthesize` command. It handles auth, URL-encoding, and CDN download internally.

**Always invoke Studio's CLI via `"$SPOTIFY_CLI_PATH"`** (the env var pi-bridge exports) — never the bare `spotify_cli` name. Studio's binary is the only one with the `tts` subcommand; the regular Spotify Desktop client also ships a `spotify_cli` on disk and can win a `PATH` lookup, which fails with `unknown command`.

```
"$SPOTIFY_CLI_PATH" tts synthesize --text "segment text here" --voice VOICE_ID --file segment-N.mp3 --format json
```

Output JSON: `{"output_path":"segment-N.mp3","duration_ms":12345}`

Save `duration_ms` from the output for chapter timing — no `ffprobe` needed.

- Input is plain text — the proxy wraps it in SSML automatically. Do NOT include SSML tags.
- Do not force language with a synthesis flag. The selected voice controls locale, provider, and
  audio settings; if the voice is not compatible with the episode language, return to the catalog
  selection step before synthesizing.
- Strip expressiveness cues (`[sigh]`, `[excited]`) before sending — Sonantic doesn't support them.
- Preserve ellipses (`...`) and ALL CAPS — they affect pacing and emphasis.

### Chunking Long Scripts

Split the script at segment or paragraph boundaries. The chunk-size cap depends on the selected
voice's `provider` field from the catalog:

- `sonantic_large` (Speak): keep each TTS request to 60-70 words — prefer 50-65 words, and never
  send text above 70 words in a single `tts synthesize` call.
- `eleven_labs`: keep each TTS request to 20-30 words, and never send text above 30 words in a
  single `tts synthesize` call. Requests above this cap consistently fail with
  `TTS synthesize failed: HTTP request failed` after hanging for over a minute, so an over-cap
  chunk is never worth attempting — split it before synthesis instead.
- Unknown provider values: use the `eleven_labs` cap.

If a paragraph is longer than the cap, split at sentence boundaries; if a single sentence is
longer than the cap, split or lightly rewrite it at clause boundaries before synthesis. Long
chunks and large parallel batches are more likely to return
`TTS synthesize failed: HTTP request failed`.

1. Pass each chunk's text directly in the `--text` argument — do NOT write chunk text to files and then use `$(cat ...)` to read them back (command policy blocks `$(`). Wrap `--text` in **double** quotes.
2. Generate audio in controlled batches: at most two `tts synthesize` commands in one shell call.
   After each batch, inspect the output before starting the next batch. A shell tool result can be
   marked successful even when one background command printed `TTS synthesize failed`, so the text
   output is the source of truth.
   ```
   "$SPOTIFY_CLI_PATH" tts synthesize --text "chunk 1 text here" --voice VOICE_ID --file "$SC_ARTIFACTS_DIR/ep-chunk-1.mp3" --format json &
   "$SPOTIFY_CLI_PATH" tts synthesize --text "chunk 2 text here" --voice VOICE_ID --file "$SC_ARTIFACTS_DIR/ep-chunk-2.mp3" --format json &
   wait
   ```
3. For every expected chunk, collect exactly one JSON object with `output_path` and `duration_ms`,
   verify the output file exists under `$SC_ARTIFACTS_DIR`, and store it in the internal assembly
   record. Treat any `TTS synthesize failed` text, missing JSON, missing `duration_ms`, or missing
   file as a failed chunk, even if the shell command's overall status looks successful.
4. If a chunk fails, retry that chunk once after a short pause. If it fails again, split that chunk
   into smaller `chunk-Na`, `chunk-Nb` pieces and retry those. Do not continue to stitch or upload
   until every chunk has verified audio and a parsed duration.
5. Stitch all chunks into the final file (inserts 300ms silence between segments by default).
   `tts stitch` is the only primary stitch path. Do not use `ffmpeg` as a concat fallback;
   `ffmpeg` is only for optional loudness normalization after a valid stitched file already
   exists. Never pass the output file as an input to `tts stitch`.
   **Do NOT pass `--format json` to `tts stitch`** — the CLI interprets `json` as an input filename and fails.
   ```
   "$SPOTIFY_CLI_PATH" tts stitch --file "$SC_ARTIFACTS_DIR/ep-final.mp3" --silence-ms 300 "$SC_ARTIFACTS_DIR/ep-chunk-1.mp3" "$SC_ARTIFACTS_DIR/ep-chunk-2.mp3" "$SC_ARTIFACTS_DIR/ep-chunk-3.mp3"
   ```
   Treat the output (`Stitched N file(s) to ...`) as internal assembly confirmation only.
6. Before upload, verify the stitched file exists and that the stitch count matches the number of
   verified chunk files in the internal assembly record. Also verify the final output is nonzero
   bytes and was not included in its own input list.

Note: `tts stitch` runs entirely locally — no Desktop app required.

### Duration Check

After audio generation, compare the internal assembled duration to the requested or inherited target length before upload. Treat the actual assembled duration as authoritative over word-count estimates. Treat "about N minutes" and "under N minutes" as a target near N; "under N" means just under N, not any shorter length. If the target is a range, compare against the midpoint for expansion decisions, not the lower bound.

- If the first assembled episode is under 90% of target length, treat the script as too short. Expand underdeveloped segments with researched substance, regenerate the audio once, and keep the recalibration math internal.
- If the episode is 90-115% of target length, proceed.
- If the episode is over 115% of target length, trim the weakest material before upload unless the user explicitly asked for an approximate or expansive episode.

Never upload an episode under 90% of target after the first synthesis just to save time. If the regenerated episode is still under 90%, stop before upload and give a concise listener-facing issue: "The draft is still coming out too short for the requested length, so I need to add more source material before publishing." Do not expose the duration math, word-count math, chunk timing, or regeneration mechanics in visible text.

### Volume Normalization (optional)

Normalization is only needed when an episode uses **multiple voices** — different TTS voices can produce different loudness levels. Single-voice episodes from Speak are already level-consistent across chunks, so skip this step entirely for them.

When normalization is needed (multi-voice episodes), check whether `ffmpeg` is available first. This step is **non-fatal** — if the tool is unavailable, skip it and use the stitched file directly. Do NOT use `find /` to locate ffmpeg — `which` is sufficient and avoids triggering macOS network volume scan warnings.

```
which ffmpeg
```

- **If ffmpeg is found**, normalize:

  ```
  ffmpeg -i "$SC_ARTIFACTS_DIR/ep-final.mp3" -af loudnorm=I=-16:TP=-1.5:LRA=11 -y "$SC_ARTIFACTS_DIR/ep-final-normalized.mp3"
  ```

  Use the normalized file for upload. This targets approximately -16 LUFS (single-pass — typically within ±2 LU).

- **If ffmpeg is not found**, skip normalization and use the stitched file (`$SC_ARTIFACTS_DIR/ep-final.mp3`) directly for upload. Do not attempt to install ffmpeg or request permissions — just proceed. Note the skip in the delivery message as a non-fatal issue.

### Timeline

Build a `timeline.json` with chapters and companion content (Spotify entity cards, source links, images). See `skills/podcast-creation/references/timeline.md` for the full format, validation rules, and companion selection guidance.

Key points for audio production:

- Use `duration_ms` from each `tts synthesize` call + 300 ms silence gaps for timestamp calculation.
- Enforce 30 s minimum gap between chapters — merge short chapters with neighbours.
- At least 2 chapters, first at `0` ms.
- Add `spotify_entity` items for music/podcasts mentioned in the script, `link` items for source articles, and `image` items for companion visuals.
- Push via `set_chapters_when_ready(episodeUri, timelineFile)` after upload.

### Error Handling

- If `tts synthesize` returns a non-zero exit code or prints `TTS synthesize failed`, retry once.
  If it fails again, split the failed text into smaller chunks and retry those pieces.
- If a chunk still cannot be synthesized after splitting, stop before upload and give a concise
  listener-facing issue. Do not call `sts episodes create` with partial, stale, or unverified audio.

---

## Important: File Paths

- **Never use `cd`** — it is blocked by the command policy. Always use absolute paths.
- **Put every podcast file under `$SC_ARTIFACTS_DIR`.** `$SC_ARTIFACTS_DIR` is an absolute path the shell and the native CLI resolve identically — writable by the agent and (for uploaded files) readable by the Desktop client. It covers everything: TTS chunks, the stitched/normalized audio, the cover, companion images, and the chapters JSON. Resolve it first if a tool needs a literal path (`echo $SC_ARTIFACTS_DIR`), and always quote it — the path contains spaces. If `echo $SC_ARTIFACTS_DIR` comes back empty, stop and report — never fall back to bare filenames (they land in the read-only working directory and every write fails).
- Use the `write` tool to create files — it handles paths cross-platform and returns the absolute path.
- Audio files must exist on disk for `sts episodes create --file`. Script text does not need to be on disk — write the TTS request JSON directly.
- **File naming:** consistent episode prefix, all under `$SC_ARTIFACTS_DIR` — e.g. `$SC_ARTIFACTS_DIR/ep-chunk-1.mp3`, `$SC_ARTIFACTS_DIR/ep-final.mp3`, `$SC_ARTIFACTS_DIR/ep-cover.jpg`, `$SC_ARTIFACTS_DIR/ep-chapters.json`.
