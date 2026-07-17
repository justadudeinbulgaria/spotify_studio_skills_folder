# Playback & Queue

## Playback

```bash
spotify_cli play                                 # Resume current playback
spotify_cli play spotify:track:4iV5W9uY...       # Play a specific URI
spotify_cli navigate spotify:episode:... --play  # Open the content page and start playback
spotify_cli pause
spotify_cli resume
spotify_cli next
spotify_cli previous
spotify_cli now-playing --format json             # Current track info
```

## Seek, speed, volume, modes

```bash
spotify_cli seek 90000                           # Jump to 1m30s (milliseconds)
spotify_cli seek 15000 --relative                # Forward 15s from current position
spotify_cli seek -30000 --relative               # Back 30s
spotify_cli speed 1.5                            # Playback speed (0.0-2.0, podcasts/audiobooks)
spotify_cli volume 0.5                           # Volume (0.0-1.0 float, not 0-100)
spotify_cli shuffle on                           # on|off
spotify_cli repeat context                       # off|context|track (context = repeat playlist/album)
```

## Queue

```bash
spotify_cli queue                                # View current queue
spotify_cli queue add spotify:track:...          # Add to end of queue
spotify_cli queue remove 0                       # Remove by 0-based position
spotify_cli queue move 3 0                       # Move track from position 3 to 0
```

## Notes

- `play` with no URI resumes (same as `resume`)
- `now-playing` returns empty when nothing is playing — check before seek/next/previous
- All commands support `--format json`
