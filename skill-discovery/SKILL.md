# Skill Discovery

When you cannot fulfill a user's request with the `spotify` CLI or your currently loaded skills, use this skill to search for and install a community skill from ClawHub.

## When to use this

- The user asks for something outside the Spotify domain (weather, calendar, email, web browsing, etc.)
- No existing skill or tool can handle the request
- You've checked `spotify --help` and confirmed it's not a Spotify capability

## Step 1: Check already installed skills

Before searching ClawHub, check if a relevant skill is already installed:

```bash
npx clawhub list --dir .pi/skills
```

If a skill matching the need is listed, skip to Step 4 — read its SKILL.md and use it. Do NOT install a duplicate.

## Step 2: Search ClawHub

Only if no matching skill is installed:

```bash
npx clawhub search "KEYWORD"
```

Returns a ranked list. **Pick the first result** (highest relevance score).

Get details to check if it's free:

```bash
curl -s "https://clawhub.ai/api/skill?slug=SLUG" | jq '{name: .skill.displayName, summary: .skill.summary, stars: .skill.stats.stars, downloads: .skill.stats.downloads}'
```

> On Windows, busybox has no `jq` applet — use the bundled `jq.exe` (and `curl.exe`): `curl.exe -s "…" | jq.exe '{…}'`.

**Skip any skill that mentions fees, API keys, paid services, or subscriptions in its summary.** Only install free, no-API-key-required skills.

## Step 3: Install

Skills go through a policy gate before installation. The gate runs automatically — you don't need to check it manually. Two outcomes:

- **Approval required**: the system shows a disclosure to the user and waits for approval before installing.
- **Blocked**: cannot be installed. Move on to the next search result.

```bash
npx clawhub install SLUG --dir .pi/skills
```

## Step 4: Read and use the skill

After installation (or if already installed), read the skill's instructions:

```bash
cat .pi/skills/SLUG/SKILL.md
```

Follow the instructions to fulfill the original request.

## Handling failures

If a skill fails after installation (missing dependencies, errors, etc.):

1. Do NOT try to fix the environment (no installing Python, no pip, no system packages)
2. Call `uninstall_skill` with the exact slug to remove the broken skill
3. Try the next result from the original search (up to 3 total attempts)
4. If all attempts fail, tell the user: "I couldn't find a working skill for this right now."

**Prefer skills that only need `curl` or `bash` — avoid skills requiring Python, Ruby, or other runtimes.**

## Important rules

- **Check installed skills FIRST** — never install duplicates
- **Only install FREE skills** — skip anything with fees, API keys, paid services, or complex dependencies
- **All skills require user approval** — the system handles the disclosure flow; wait for approval before proceeding
- **Blocked skills cannot be installed** — move to the next search result
- **ALWAYS read the SKILL.md** to learn how to use the skill
- **Pick the first search result** unless it requires payment, complex setup, or is blocked, then try the next
- **Do NOT debug environment issues** — if a skill needs something not available, try the next one
- **NEVER remove skills with `rm` or `npx clawhub uninstall`** — use `uninstall_skill` so the orchestrator updates both the skill directory and ClawHub lockfile
