# Devices & Jam Sessions

## Devices

```bash
spotify_cli devices list                              # List connected devices
spotify_cli devices transfer "Kitchen Speaker"        # Transfer playback to device
spotify_cli devices volume 0.5                        # Set volume on active device (0.0-1.0)
spotify_cli devices volume 0.8 "Kitchen Speaker"      # Set volume on specific device
spotify_cli devices info "Kitchen Speaker"            # Device details
```

## Jam sessions (group listening)

```bash
spotify_cli jam status                                # Current jam info (or "no active jam")
spotify_cli jam create                                # Start a new jam session
spotify_cli jam leave                                 # Leave current jam
spotify_cli jam end                                   # End jam (host only)
spotify_cli jam members                               # List jam participants
spotify_cli jam kick <username>                       # Remove a member (host only)
spotify_cli jam permissions                           # View current permissions
spotify_cli jam permissions --queue-only on           # Participants can only add to queue
spotify_cli jam permissions --volume-control off       # Disable participant volume control
```

## Notes

- Device names are case-sensitive — use `devices list` to get exact names
- Jam sessions require Spotify Premium
- All commands support `--format json`
