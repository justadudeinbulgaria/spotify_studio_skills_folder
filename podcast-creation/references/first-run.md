# First-Run Setup

Invoked when `podcast-creation` detects no `Daily podcast preferences` in memory. The user has already seen an episode preview during onboarding.

Use a persona-neutral voice. Minimise LLM turns — batch tool calls wherever possible.

**Critical: After every `show_form`, end your turn and wait for the user's response. Never continue past a form.**

Even if an existing show or binding exists in memory from a previous session, always run the full first-run flow. Do not skip the proposal form based on existing data.

## Steps

### 1. Acknowledge + build proposal (one turn)

In a single turn, do all of this:

1. Acknowledge the user's choice with a short line like "Great, pulling your data now." Do not narrate what you're about to do or where you're looking.
2. Run the background data pulls in parallel (all four as separate bash calls in the same response):
   ```
   spotify_cli ask "list my followed podcasts and shows"
   spotify_cli ask "list my audiobooks and current progress"
   spotify_cli ask "list my playlists" --limit 20
   spotify_cli history recent --type EPISODE --limit 50
   ```
3. Check for shared profile (kids content in the data).
4. Fetch the current TTS catalog as described in `podcast-audio/speak-voices.md`, then resolve the
   podcast language from the user's explicit request or current conversation language. When
   ambiguous, use the catalog default voice's language and locale. Persist its display name, TTS
   locale, and show language in `Daily podcast preferences`.
5. Build and show the proposal form.

The proposal combines Spotify-derived items AND capability extras (weather, news, markets) in one form. Do not show a separate extras form first — the proposal IS the place where the user adds or removes things.

Max 8 content items, all pre-checked, real subtitles. Add a "Something else" option at the end but do NOT pre-select it.

```
show_form(type="multi-select", ctaLabel="Looks good",
  selectedIds=["new_releases", "podcast_episodes", "news", "weather"],
  options=[
    { id: "new_releases", text: "New releases and discoveries", subtitle: "Khruangbin, Floating Points, and 6 others you follow" },
    { id: "podcast_episodes", text: "What's new in your shows", subtitle: "Latest from Hard Fork, The Daily, Huberman Lab" },
    { id: "news", text: "News", subtitle: "Tech and music industry, based on your podcasts" },
    { id: "weather", text: "Weather", subtitle: "Stockholm" },
    { id: "custom", text: "Something else", subtitle: "A score, a topic, anything specific" }
  ]
)
```

`selectedIds` must list every content item id but NOT "custom". "Something else" is always unchecked by default.
```

If shared profile detected, send a short message before the form: "I've built this around your taste, not the kids' stuff. Tell me if I've got that wrong."

**Wait for the user's response.**

If "Something else" was selected, follow up once for the detail, then continue.

### 2. Show name + delivery time (one turn)

In one message, do both:

1. Derive a show name from the confirmed content and present it.
2. Ask for delivery time.

```
Plain text: "I'd call it '[derived name]'. When do you want it each day? Your computer and Spotify need to be running when I put it together."

show_form(type="single-select", label="", options=[
  { id: "0700", text: "7:00" },
  { id: "0800", text: "8:00" },
  { id: "0900", text: "9:00" },
  { id: "custom", text: "Different time" }
])
```

The user can accept the name implicitly by picking a time, or type a different name.

**Wait for the user's response.**

If they want a different name, use it. If they want a custom time, normalise to 24-hour format.

### 3. Create everything + offer first episode

**Call ALL of the following tools in a single response — do not split across multiple turns:**

```
memory_write(target="memory", content="[Daily podcast preferences formatted per ./references/memory-schema.md — persona fields empty]")

create_scheduled_routine(name="daily-podcast", triggerType="cron", schedule="[M] [H] * * 1-5", prompt="Follow the podcast-creation skill. Read `Daily podcast preferences` from memory, parse the newest markdown record, and generate today's episode from that. This is an automated run.", timeout=3900, notify=true)

memory_write(target="memory", content="Agent personalisation: pending")

entity_card(title="[show name]", subtitle="Podcast, delivered [time]")

show_form(type="single-select", label="", options=[{ id: "now", text: "Make today's episode" }, { id: "tomorrow", text: "I'll wait until tomorrow" }])
```

This is five tool calls in ONE response. Do not wait between them. Do not send text between them.

**Wait for the user's response.**

### 4. Finish (one turn)

**If "Make today's episode":** Call `run_routine("daily-podcast")` and acknowledge with plain text. Do NOT show capability suggestions. Just confirm the episode is generating and hand back to main chat. The routine completion notification will handle delivery.

**If "I'll wait until tomorrow":** One short acknowledging message as plain text. Hand back to main chat.
