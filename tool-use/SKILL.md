---
name: tool-use
description: Guidelines for efficient and correct tool use — command policy and error handling
---

# Tool Use Guidelines

## Command Policy

Your bash commands are validated against a command policy. Know the constraints:

### Mandatory execution and permission flow

The default command list below is not a capability boundary. Never claim that
you cannot run a command merely because it is absent from that list, and never
pre-judge whether a grantable command is currently allowed.

When the user asks you to run a command:

1. Call the Bash tool with the intended command unless it is permanently
   blocked or independently unsafe.
2. If Bash reports that the command requires permission, immediately call
   `request_permission` with `version: 1`, `kind: "bash"`, the base command
   scope (for example `ping`), and a concise reason. Do not ask in chat and do
   not tell the user that the command cannot run.
3. If the result is `allowed_once`, `allowed_always`, or `already_allowed`,
   retry the original Bash command. The permission tool does not execute it.
4. If the result is denied or times out, stop. If it returns
   `interaction_unavailable`, use the legacy
   `spotify_cli permissions grant <command>` fallback for an older client.

For a known high-risk grantable command such as `osascript`, call
`request_permission` before the first Bash attempt so the warning is shown
before execution.

**Blocked shell constructs** — these patterns are rejected before any command runs:

- `$(...)` — command substitution. Use the `write` tool to create files, then pass the path. Never use `$(cat file)` in arguments.
- `` ` `` — backtick substitution. Same as above.
- `<(...)` and `>(...)` — process substitution. Not available. Use intermediate files instead: write to a temp file, then pass it as an argument.

**Blocked commands:**

- Inline interpreters: `bash`, `sh`, `python3`, `node`, `ruby`, `perl` — permanently blocked, cannot be granted. Do not call `request_permission` for these; use an allowed alternative instead (`jq` for JSON, `write` tool for file creation, `sed`/`awk` for text processing).
- Shell flow control: `for`, `while`, `if`, `case`, `do`, `done`, `then`, `fi` — none are in the allow list. Do not use loops or conditionals.
- `sleep` — not allowed. If you need to wait, tell the user.

**Newlines are segment separators.** Each line in a multi-line bash command is validated independently — the same as `;`. This means `#` comments, blank lines, and multi-line shell constructs (`for ... do ... done` across lines) all fail. Keep commands on one line or chain with `&&`.

**Repeating an operation N times:** chain with `&&` (`cmd arg1 && cmd arg2 && cmd arg3`), batch multiple arguments into one call where the CLI supports it, or make parallel tool calls for independent operations.

**Do not write shell scripts.** `sh`, `bash`, and `chmod` are all blocked, so scripts cannot be run.

**Variable assignment** (`VAR="value" && command $VAR && command2 $VAR`) works — env-var prefixes are skipped during validation.

**Default commands**: spotify_cli, ffmpeg, ffprobe, curl, jq, ls, cat, head, tail, wc, mkdir, cp, mv, rm, which, find, grep, sort, uniq, tr, cut, sed, awk, diff, base64, echo, printf, date, tee, xargs. Commands absent from this list may still be granted; follow the mandatory flow above.

If a command you do not recognize is blocked as requiring permission, call
`request_permission` immediately. Never request permanently blocked
interpreters or flow control listed above.

**High-risk commands** (`osascript`): These require enhanced consent. Call
`request_permission` for the `osascript` Bash scope **before** attempting the
command. Once approved, run the original command. Do not preemptively refuse;
`osascript` is grantable.

## Generated Files

Write **all** files you generate — intermediate working files _and_ final user-visible output — under `$SC_ARTIFACTS_DIR`. It is the one directory that is both sandbox-writable and readable by the Spotify Desktop client on every platform. If a file-writing tool needs a literal path and does not expand environment variables, resolve `$SC_ARTIFACTS_DIR` first (`echo $SC_ARTIFACTS_DIR`), then write under that absolute path. Always quote it — the path contains spaces on Windows. If it resolves empty, stop and report; never fall back to bare filenames (they land in the read-only working directory and every write fails).

Do **not** use `/tmp` for intermediate files. It works on macOS but maps to an unwritable `C:\tmp` in the Windows sandbox, so any skill that stages scratch files in `/tmp` breaks on Windows.

If the user's request asks you to create, generate, write, export, save, or make a file or other durable output, call `register_artifact` after writing the final file. Register the user-facing entry point only, not every support file.

Use `type="document"` for Markdown/reports/documents, `type="code"` for generated websites or code bundles, and the served URI path like `/api/artifacts/files/<slug>/<filename>`. Generated websites should register `/api/artifacts/files/<slug>/index.html`. **Always** register `.html` files - they render as inline previews directly in the chat via a sandboxed iframe, with full script and relative-asset support. For generated MP3 previews or voice snippets, write the `.mp3` file under `$SC_ARTIFACTS_DIR`, then call `register_artifact(type="audio", uri="/api/artifacts/files/<relative-path>.mp3", filename="<filename>.mp3", name="<human-readable label>")`, where `<relative-path>.mp3` exactly matches the file's path relative to `$SC_ARTIFACTS_DIR` (for example, `$SC_ARTIFACTS_DIR/kit-voice-snippet.mp3` registers as `/api/artifacts/files/kit-voice-snippet.mp3`; only use `/api/artifacts/files/<slug>/<filename>.mp3` after writing `$SC_ARTIFACTS_DIR/<slug>/<filename>.mp3`); registered local MP3 artifacts render as inline audio players, so refer to them by name in prose instead of pasting only the raw URL. Spotify episodes are not auto-registered; after podcast creation returns the episode URI, explicitly call `register_artifact(type="episode", uri="<episode_uri>", name="<episode title>")`.

Generated images are not auto-registered. A direct request to generate, create, make, draw, or revise an image/picture/artwork/logo/icon/banner/cover/illustration means the image itself is the durable user-requested deliverable by default.

After `generate_image` returns for a direct image request, register it with `type="image"` and the gateway-relative registration URI returned by `generate_image`. Do this in the same turn. Displaying the image inline or with `entity_card` does not count as artifact registration.

If the image is support art for a podcast, website, document, or other larger artifact, do not register the image separately. Register the larger user-facing artifact instead.

## Platform: Windows

When running on Windows, your bash tool is handled by busybox-w32, not GNU bash — its `bash` applet is internally `ash` with a bash-compat surface, so `$BASH_VERSION` is empty. Everything in `Command Policy` above still applies, plus the Windows-specific notes below. (On macOS and Linux, ignore this section.)

**Command lookup follows two paths.** Inside a bash command, an unsuffixed name (`ls`, `grep`, `sed`) is first looked up on PATH, then falls back to busybox's internal applet table (179 applets, all in the same `bash.exe` binary). A name ending in `.exe` (`curl.exe`, `spotify_cli.exe`, `jq.exe`) is looked up on PATH only — these are separate files on disk, not busybox applets. Pick the right form per the two lists below; don't write `ls.exe` (no such file) or `curl` without the suffix (busybox has no curl applet).

**Busybox applets — no `.exe`.** Standard POSIX flags work; many GNU extensions do not. When in doubt, run a command with no args (e.g. `find`, `grep`, `sed`) to see what the applet you actually have supports.

Known to be missing or different versus GNU:

- `find -printf`, `find -regex` — use `-name`, `-type`, `-maxdepth` with basic predicates. `find -name "*.txt"` works.
- `grep -P` (Perl regex) — not available. Use BRE/ERE (`-E` for extended).
- `xargs -d <delim>` — not available. `-0` for NUL-delimited input works.
- `sed -i` — for in-place edits, redirect to a temp file with `>` and `mv` it over the original.
- `ls --color`, `ls -F` — coloured output isn't a busybox feature. `ls -la` works.
- `date -d <relative>` (GNU relative dates) — not available. POSIX format strings (`+%Y`, `+%Y-%m-%d`) work.
- `od -t x1z` (hex + printable ASCII) — the `z` modifier isn't supported (`od: invalid type string 'x1z'`). Use `od -A n -t x1`, or `xxd`, to inspect bytes (e.g. checking a file's magic number).

**Native Windows binaries — `.exe` required:**

- `curl.exe` — Windows 10+ ships native curl. Busybox has `wget` (no `.exe`) but not `curl`.
- `tar.exe` — native on Windows 10+. (Also exists as a busybox applet `tar`, no `.exe` — either form works.)
- `where.exe`, `findstr.exe`, `tasklist.exe` — Windows builtins.
- `spotify_cli.exe` — always include `.exe` on Windows.
- `jq.exe` — bundled alongside `bash.exe` in the Studio install dir.

Busybox applets you can rely on without an extension include `ls`, `cat`, `head`, `tail`, `grep`, `sed`, `awk`, `find`, `sort`, `uniq`, `cut`, `tr`, `tee`, `xargs`, `wc`, `diff`, `wget`, `tar`, `gzip`, `gunzip`, `unzip`, `sha256sum`, and ~160 more — basically the POSIX core. Run `busybox --list` if you need to confirm a specific applet is available.

**Paths.** Use native Windows paths (`D:\dir\file` or `D:/dir/file` — both slash styles are accepted by every binary in the bundled stack). **Do not use Cygwin/MSYS-style drive letters** like `/c/...` or `/d/...` — busybox-w32's shell doesn't translate them, and `jq -f /d/file.jq` fails with "No such file or directory." `/tmp` resolves to the Windows temp dir.

**No pagers.** Don't pipe to `less` or `more`; they aren't part of the busybox applet set.

**Base64 / data URIs.** `base64 -d` (decode) works. When saving an image from a `toDataURL()` result or any `data:…;base64,<payload>` URI, decode **only the part after the comma** — strip the `data:…,` prefix first, or have the producer return just the payload (e.g. `.split(',')[1]`). Decoding the whole data URI yields a corrupt file. For very long strings, write them to a file with the `write` tool and run `base64 -d < file > out` rather than `echo "<huge-string>" | base64 -d`.

## Chat Messages

All user-facing messages are plain assistant text. Any text you produce appears as a visible chat bubble, so each turn must contain ONLY the message the user should see, or no text at all (tool calls only). Never emit reasoning, planning, or progress narration as text.

**Web source links must be clickable.** When citing a web source, always use a markdown link: "according to [Kirkus Reviews](https://url)". Never write plain-text brackets like `[Source Name]` — the user can't click those. If a tool result includes `citations` with URLs, use those URLs. Never fabricate URLs.

## Chat UI Tools

- **`show_form` and `alert_box` are display-only**: They render UI in chat and return immediately. They do not fetch data and they do not pause the turn waiting for a tool result.
- **One question at a time**: When you present a `show_form`, STOP and wait for the user's response before sending any further messages. Do not ask follow-up questions, narrate progress, or continue the conversation while a form is pending.
- **CTA clicks come back as plain chat text**: If an `alert_box` CTA says `Looks good`, the next user message may literally be `Looks good`.
- **`entity_card` is the non-interactive rich card**: Use it when you already have image + title + body content and want a visual card with optional subtitle and source tags.
- **Prefer plain text when the card adds no value**: If a normal assistant message is clearer, use that instead of UI for UI's sake.

## CLI Efficiency

Minimise `spotify_cli` calls: one broad search instead of multiple narrow ones, batch URIs into single commands, reuse data from previous results, run independent calls in parallel.

## Error Handling

- **Don't repeat identical commands**: If you ran a command and got a result, do not run the exact same command again expecting different output. Reason about the result you have.
- **Read error messages**: When a command fails, read the error carefully before retrying. "client connection failed" on a show URI means the URI type is wrong, not that the connection is down.
- **Help text is an error**: If a `spotify_cli` command returns the full CLI help/usage text instead of real output, the subcommand or flags were wrong. Do not treat it as success or silently continue.
- **Escalate persistent failures**: If a command fails twice with the same error, tell the user what's happening. Do not keep retrying with slight variations.
- **Check `--help` only for undocumented commands**: If a loaded skill already covers the command, use the documented syntax. Only run `<command> --help` for commands not covered by any skill. Do not guess subcommand names.
