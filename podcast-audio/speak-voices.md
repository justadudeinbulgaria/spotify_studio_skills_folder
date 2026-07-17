# Speak Voice Reference

The voice catalog is owned by `super-connect-proxy`. Studio's CLI fetches it with the user's
authenticated session; this skill must not maintain a second list of voice IDs or locales.

## Fetch the current catalog

Before choosing or validating a voice, run:

```
"$SPOTIFY_CLI_PATH" tts voices --format json
```

The response contains `defaultVoiceId`, legacy `aliases`, and ordered `voices`. Each voice includes
its `id`, `name`, `provider`, `format`, `locale`, language/gender/accent codes and display labels,
and preview text. Treat all IDs and metadata codes as opaque strings and use display labels when
speaking to the user.

If the command fails, retry once. If it fails again, stop rather than synthesizing with a stale or
guessed configuration.

## Selection rules

1. Resolve a saved voice as active ID, then alias target. Treat an unresolved ID as unset.
2. Only use a voice whose `locale` exactly matches the episode's TTS locale.
3. If no compatible saved voice exists, use `defaultVoiceId` when it matches the locale; otherwise
   use the first catalog voice for that locale. Catalog order is intentional.
4. Pass only the selected entry's `id` to synthesis. The proxy resolves its locale, provider, and
   format from the same current catalog entry.

## Usage

Synthesize via the `tts synthesize` CLI command — it handles auth, URL-encoding, and CDN download internally:

```
"$SPOTIFY_CLI_PATH" tts synthesize --text "segment text" --voice VOICE_ID --file segment.mp3
```

Returns JSON: `{"output_path":"segment.mp3","duration_ms":N}`

## Constraints

- **No word-level timestamp alignment** — use per-segment mode for chapter timing.
- **No expressiveness audio tags** (`[sigh]`, `[excited]`) — strip before sending.
- Input is plain text — do **NOT** include SSML tags.
- Voice ID must resolve to an active voice or alias in the current catalog.
- One episode uses one language and one compatible voice. Mixed-language episodes are unsupported.
