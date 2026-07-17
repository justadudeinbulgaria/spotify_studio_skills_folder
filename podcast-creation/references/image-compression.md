# Image Compression — Browser Canvas Fallback

Use this when `sips` is unavailable (Windows, or macOS without Xcode tools) or when only a served image URL is known and no disk path. This is the only way to get a served image URL onto disk — no downloader (`curl`, `wget`, `python`) is allowlisted by the command policy. `generate_image` output is typically ~1.5 MB; the CLI rejects images over 1 MB.

## Steps

1. Open a headless browser to the image URL returned by `generate_image`:
   ```
   spotify_cli browser new "<image-url>" --category other --headless
   ```

2. Wait for the image to load, draw to canvas, export **base64-only**, and **redirect the output straight to a file with `>`**. The trailing `.split(',')[1]` drops the `data:image/jpeg;base64,` prefix at the source, so there's nothing to strip by hand later — a mis-stripped prefix produces a corrupt JPEG that the episode upload rejects with an opaque `client unknown error`:
   ```
   spotify_cli browser <id> evaluate "var img=document.images[0];if(!img||!img.complete||!img.naturalWidth)throw new Error('image not loaded');var c=document.createElement('canvas');c.width=900;c.height=900;c.getContext('2d').drawImage(img,0,0,900,900);c.toDataURL('image/jpeg',0.7).split(',')[1]" > "$SC_ARTIFACTS_DIR/ep-cover.b64"
   ```

3. Decode to disk (`base64 -d` works on macOS, Linux, and Windows/busybox). The `.b64` was written under `$SC_ARTIFACTS_DIR` by the redirect above; the decoded JPEG there is what gets uploaded via `--image-file`:
   ```
   base64 -d < "$SC_ARTIFACTS_DIR/ep-cover.b64" > "$SC_ARTIFACTS_DIR/ep-cover.jpg"
   ```

4. **Verify it's a real JPEG before uploading** — the first three bytes must be `ff d8 ff`, which base64-encode to `/9j/`:
   ```
   head -c 3 "$SC_ARTIFACTS_DIR/ep-cover.jpg" | base64
   ```
   Expect `/9j/`. If it differs, the data-URI prefix leaked into the file; re-export with the `.split(',')[1]` form in step 2.

5. Close the browser tab.

If `img.complete` is false, run `snapshot` once to wait for the page to settle, then retry the evaluate.
