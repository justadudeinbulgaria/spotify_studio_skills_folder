# Library & Folders

## Safety Rules (MANDATORY)

- `library remove` unsaves items rather than deleting their underlying Spotify content, but bulk mistakes are still disruptive. Up to 10 explicitly identified items may be removed directly. Before removing more than 10 items, enumerate the exact count and items, ask for explicit confirmation, and wait for a new user response.
- Use `folder remove <folder_uri> --keep-contents` by default so deleting a folder preserves its playlists.
- Before every folder removal, refresh `folder list --recursive --format json` and enumerate the folder's contents.
- Only delete a folder together with its contents when the user explicitly asks. List the contained playlists and nested folders, ask for explicit confirmation, and wait for a new user response before running `folder remove` without `--keep-contents`.
- `library batch` does not bypass these rules. Do not include an unconfirmed bulk `library_remove` or destructive `folder_remove` operation in a batch manifest.

## Library

```bash
spotify_cli library list --type playlist --limit 200 --format json   # List saved playlists
spotify_cli library list --type album --limit 200 --format json      # List saved albums
spotify_cli library list --type artist --limit 200 --format json     # List saved artists
spotify_cli library list --type folder --format json                 # List folders
spotify_cli library list --type show --limit 200 --format json       # List saved podcasts
spotify_cli library list --type audiobook --limit 200 --format json  # List saved audiobooks
spotify_cli library list --limit 200 --offset 200 --format json      # Paginate with offset
spotify_cli library contains <uri> [<uri>...] --format json          # Check if items are saved
spotify_cli library add <uri> [<uri>...]                             # Save to library
spotify_cli library remove <uri> [<uri>...]                          # Remove from library
```

Types: album, artist, playlist, folder, show, audiobook

**Pagination:** Each call returns at most ~200 items regardless of the `--limit` value. The `has_more` and `total` fields are unreliable — ignore them. To get a user's full library:

1. First call: `--limit 200 --offset 0`
2. If items returned > 0, fetch next page: `--limit 200 --offset 200`
3. Repeat, incrementing offset by 200, until a page returns 0 items

Large libraries can have 500+ playlists or 100+ albums. Always paginate to get the complete picture before summarizing counts or making decisions.

There is no `playlist list` command — use `library list --type playlist` to list playlists.

## Folders

Use `folder list --recursive --format json` before any library reorganization. This is the reliable hierarchy discovery command: it returns the full playlist-folder hierarchy as a depth-first `items` array. Reconstruct nesting from each item's `parent_uri` and `depth`; folder and playlist items both include `uri`, `name`, and `type`.

`folder list --format json` returns only the root-level visible items, but its `total_items` still counts all descendants. `folder list --folder <folder_uri> --format json` returns direct contents for one folder. Use `library list --type folder` only when you need a generic flat folder listing without playlist contents. Do not pass folder URIs positionally; always use `--folder`.

Folder URIs are stateful rootlist row IDs. Do not reuse a folder URI from an earlier run or from memory. Immediately before moving playlists, verify that the destination folder URI appears as a `type: "folder"` item in the current `folder list --recursive --format json` output. After `folder create`, refresh the recursive hierarchy and use the URI from the refreshed output. If `folder move` or `library batch` reports that the destination folder was not found in the current hierarchy, refresh discovery or create the folder again; do not retry the stale URI.

Library reorganization workflow:

1. Run `spotify_cli folder list --recursive --format json` immediately before deciding what to move.
2. Select the destination folder URI from that fresh hierarchy; it must appear as a `type: "folder"` item.
3. Select playlist URIs from the same hierarchy and skip playlists whose `parent_uri` already equals the destination folder URI.
4. Move multiple playlists with `spotify_cli library batch --format json --stop-on-error`, using a single `folder_move` op with `destination_folder_uri`.
5. Run `spotify_cli folder list --recursive --format json` again and verify moved playlists now have `parent_uri` equal to the destination folder URI.

```bash
spotify_cli folder list --recursive --format json        # Full folder + playlist hierarchy
spotify_cli folder list --recursive                      # Full hierarchy in human-readable text
spotify_cli folder list --format json                    # Root-level folders/playlists only
spotify_cli folder list --folder <folder_uri> --format json  # Direct contents of one folder
spotify_cli library list --type folder --format json     # Flat folder-only listing
spotify_cli folder create "My Folder"                    # Create in root
spotify_cli folder create "Sub" --in <folder_uri>        # Create nested folder
spotify_cli folder rename <folder_uri> "New Name"
spotify_cli folder move <uri> [<uri>...] --to <folder_uri>  # Move items into folder
spotify_cli folder move <uri> --to root                     # Move to root level
spotify_cli folder remove <folder_uri>                      # Delete folder and contents
spotify_cli folder remove <folder_uri> --keep-contents      # Delete folder, keep playlists
```

## Batch Operations

When performing multiple library, playlist, or folder operations at once, use `library batch` to run them in a single CLI invocation. This avoids repeated process-startup and connection-handshake overhead.

```bash
echo '<json_manifest>' | spotify_cli library batch --format json
spotify_cli library batch --from-file ops.json --format json
```

Pass `--stop-on-error` to abort on the first failure (default: continue and report).

Manifest schema:

```json
{
  "ops": [
    { "op": "library_add", "uris": ["spotify:track:...", "spotify:album:..."] },
    { "op": "library_remove", "uris": ["spotify:track:..."] },
    { "op": "library_contains", "uris": ["spotify:track:..."] },
    {
      "op": "playlist_create",
      "name": "My Playlist",
      "description": "...",
      "public": false
    },
    {
      "op": "playlist_add",
      "playlist_uri": "spotify:playlist:...",
      "track_uris": ["spotify:track:..."]
    },
    {
      "op": "playlist_remove",
      "playlist_uri": "spotify:playlist:...",
      "positions": [0, 3, 5]
    },
    { "op": "folder_create", "name": "My Folder" },
    {
      "op": "folder_move",
      "uris": ["spotify:playlist:..."],
      "destination_folder_uri": "root"
    },
    {
      "op": "folder_remove",
      "folder_uri": "spotify:...",
      "keep_contents": true
    }
  ]
}
```

Use batch when: saving multiple items, building a playlist and organizing it into a folder, or any workflow with 3+ sequential library/playlist/folder operations.

## Notes

- Only playlists can be added to folders (not albums, tracks, or other content)
- `library list` returns URIs — use `spotify_cli lookup` to resolve names/metadata
- All commands support `--format json`
