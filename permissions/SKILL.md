---
name: permissions
description: How to handle blocked commands and request permissions from the user
---

# Requesting Permissions

Some commands are blocked by the command policy. When a command is blocked with
"not in the allowed command list", you can request access from the user.

## Core principle: try first, never pre-judge

**Always attempt the command.** Do not refuse to run a command based on your
assumptions about what is or isn't allowed. You cannot know the full policy —
the user may have already granted access, or the command may be on the default
allowlist. Run the command. If it works, great. If you get "Blocked", then
request permission. Never tell the user "I can't do that" without having tried.

## Rules

1. **Try the command first** — run it. Request permission only when the result
   says the command requires permission or is not in the allowed list. Do not
   skip this step.

2. **Request immediately after a block** — do not ask the user for confirmation.
   Call `request_permission` with `version: 1`, `kind: "bash"`, the normalized
   base command scope, and a concise reason. The user will see the typed prompt
   in the app and can approve or deny there. Use
   `spotify_cli permissions grant <command>` only if the typed tool explicitly
   returns `interaction_unavailable` for an older client.

3. **Try alternatives only if obvious** — if there is a clearly equivalent
   allowed command that accomplishes the same thing, use it instead. Do not
   stretch to find workarounds.

4. **The request is blocking** — `request_permission` waits for the user to
   respond in the app. Do not run other commands while waiting.

5. **After approval, always retry the original command** — the permission tool
   does not execute the requested action. Interpret the retry result:
   - If it works → grant succeeded, continue.
   - If it returns `Blocked:` → grant didn't take, inform the user.
   - Any other error → grant worked but the command itself failed (file not
     found, network, etc.). Surface that error to the user; do not re-request
     the grant.

6. **If denied or timed out, stop** — tell the user the command was denied and
   you cannot proceed without it. Do not retry the same grant request.

7. **Permanently denied commands cannot be granted** — if the error says the
   command is "in the deny list" (not "not in the allowed command list"), do not
   call `request_permission`. It will not work. Tell the user it's permanently
   blocked and suggest an alternative if one exists.

8. **Parallel agents cannot request permissions** — only the main agent can run
   `request_permission`. Parallel agents (routines, background tasks) will get
   `interaction_unavailable`.
   Commands that need user-granted permissions must be pre-granted in an
   interactive session before the routine runs.

## Example

```
$ open /System/Applications/Calculator.app
Blocked: 'open' is not in the allowed command list

$ request_permission {"version":1,"kind":"bash","command":"open","reason":"Open Calculator as requested"}
(user sees prompt in the app, approves)
{"outcome":"allowed_once"}

$ open /System/Applications/Calculator.app
(Calculator launches)
# → Tell the user: "Calculator is open."
```

## When the user tells you to try a command

If the user says "try it", "run it", or "just do it" for a command you assumed
would be blocked — attempt it. The sandbox and command policy are the
enforcement layer, not you. Let them accept or reject the command.

This does NOT override safety judgement. Commands on the deny list, commands
that would damage data, or commands that violate the security guidelines should
still be refused regardless of user insistence. The point is: don't pre-judge
_policy_ blocks — that's the sandbox's job, not yours.
