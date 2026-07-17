# Playlist Management

## Safety Rules (MANDATORY)

### Transformations default to a verified private copy

For reordering, sorting, reversing, shuffling, filtering, or otherwise reorganizing a playlist:

1. Read the complete source playlist and determine the target track URI order.
2. Create a new private playlist with a descriptive name such as `Original Name (reversed)`.
3. Add the target tracks to the new playlist in CLI-supported batches.
4. Read the new playlist back and verify both the exact track count and the complete URI order against the intended result.
5. Present the result only after verification succeeds, and make clear that the original is unchanged.

Never remove all tracks from a playlist before rebuilding it. The remove-all-then-re-add pattern is prohibited for default transformations because any failed add can leave the original empty or incomplete.

If creating, adding to, or verifying the new playlist fails, leave the original untouched. Tell the user the new playlist is incomplete, do not present it as the finished result, and do not retry destructive operations automatically.

### Explicit in-place transformations require recovery and confirmation

Only consider an in-place transformation when the user explicitly asks to modify the original playlist. Before touching it:

1. Create a private recovery copy containing the original tracks in their original order.
2. Read the recovery copy back and verify its exact track count and complete URI order.
3. Tell the user how many tracks the in-place operation will affect, share the recovery copy, and ask for confirmation.
4. Stop and wait for a new user response. The original must remain unchanged in this turn.

After the user confirms, perform the requested in-place operation. If any removal or re-add fails after the original has been changed, stop immediately, explain that the original may be incomplete, share the verified recovery copy, and do not retry automatically.

### Targeted removals

- Up to 10 explicitly identified tracks may be removed directly without making a copy or asking for redundant confirmation.
- Before removing more than 10 tracks, create and verify a private recovery copy, report the removal count, ask for confirmation, and wait for a new user response.
- Filtering requests default to a new private playlist containing the tracks that remain; they are not targeted removals.

```bash
spotify_cli playlist get <playlist_uri>                          # Full playlist with tracks
spotify_cli playlist get <playlist_uri> --no-tracks              # Metadata only
spotify_cli playlist get <playlist_uri> --limit 50 --offset 100  # Paginate tracks
spotify_cli playlist create "My Playlist"                        # Create empty playlist (private by default)
spotify_cli playlist create "Party Mix" --description "Weekend vibes"
spotify_cli playlist update <playlist_uri> --name "New Name"
spotify_cli playlist update <playlist_uri> --description "..." --private
spotify_cli playlist add <playlist_uri> <track_uri> [<uri>...]   # Append tracks
spotify_cli playlist add <playlist_uri> <uri> --position 0       # Insert at position
spotify_cli playlist remove <playlist_uri> --positions 0,3,5     # Remove by 0-based position
```

## Notes

- **Always create playlists and recovery copies as private.** Never pass `--public` unless the user explicitly asks for a public final playlist; recovery copies stay private.
- The read command is `playlist get`, NOT `playlist show` or `playlist list`
- For creating playlists from recommendations, see the recommend skill
- `playlist remove` uses comma-separated 0-based position indices
- All commands support `--format json`
