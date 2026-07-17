# Spotify Listening History

## Direct commands (fast)

```bash
spotify_cli history top --type ARTIST --limit 10        # Most played artists (all time)
spotify_cli history top --type TRACK --limit 10          # Most played tracks
spotify_cli history recent --type TRACK --limit 20       # Recently played tracks
spotify_cli history recent --type ARTIST --limit 10      # Recently played artists
```

Use `--format json` for structured output.

## Complex queries (via CTP)

For time-specific or aggregate questions, use:

```bash
spotify_cli ask "What did I listen to in October?"
spotify_cli ask "How many hours did I listen this month?"
spotify_cli ask "What artists have I discovered recently?"
spotify_cli ask "What are my listening patterns by time of day?"
```

This delegates to the Spotify agent (CTP) which has access to Faucet SQL and Stormlight for deep history queries.

## Notes

- "Top" covers up to 3 years of listening data
- "Recent" covers the last few weeks
- ALBUM entity type may time out on the backend (known issue)
- The CTP agent adds 10-20s latency but has broader query capabilities
