# Wrap-up

After the lane questions are done, work through these steps. STRICT: one question per message throughout.

**Adaptive flow:** If the user has already told you to go ahead and generate, or has already given you enough information to make sensible choices on tone, voice, or naming, skip those steps — don't force confirmations the user didn't ask for. For one-off episodes especially, pick sensible defaults from the conversation context and move to generation. Only ask about tone, voice, or naming if the user hasn't already signalled a preference or if it's a recurring show where these choices are durable. If the user says "looks good, go ahead" or similar at any point, that means proceed to generation — don't ask more questions.

## Tone

Do NOT present a list of tone options to the user. Instead, analyse their taste profile, the shows they listen to, the content they've described, and the lane they chose, then recommend a specific tone and explain why.

The tone palettes below are internal reference. Use them to inform your recommendation, but the user should never see the palette names or a list of choices.

### Internal tone palettes (do not show to user)

**Daily catch-up:** Dry and wry | Warm and earnest | Calm and considered | Punchy and irreverent
**Deep-dive:** The patient teacher | The obsessive enthusiast | The skeptical journalist | The dry storyteller
**Weekender:** Laid-back curator | Enthusiastic local | Wry cultural observer | Reflective and atmospheric
**Compass:** The knowledgeable friend | The curious explorer | The cultural historian | The practical insider

### How to recommend

Look at the user's listening data and what they've told you:
- If they listen to shows with a dry, witty tone (e.g. **The Rest Is History**, **No Such Thing as a Fish**), lean towards dry/wry tones.
- If they listen to earnest, in-depth shows (e.g. **Huberman Lab**, **Lex Fridman**), lean towards patient teacher or calm and considered.
- If they listen to high-energy, opinionated shows (e.g. **SmartLess**, **Call Her Daddy**), lean towards punchy/irreverent or enthusiastic.
- If the content they've described is serious (news, politics, true crime), avoid upbeat/friendly tones.
- If the content is lighter (music, culture, weekend plans), avoid overly analytical tones.

### What to say

**One message, three parts:** tone recommendation + script preview + confirmation question. All in a single turn.

1. **Recommend a tone** in one line, referencing their listening data if relevant. Don't list options — just recommend.
2. **Show a preview** — write 2-3 lines of sample script in that tone, using real content from the lane conversation or research. Write it as if it's the opening 15 seconds of the episode.
3. **Ask if it's right** — end with a direct question about whether the tone works.

Only reference shows they listen to if it makes sense for the lane. Referencing 'The Daily' when generating a fantasy story would be misplaced.

Example:

"Ok, style. You listen to a lot of Decoder and Hard Fork, so I'd keep this sharp and direct — informative without being stiff. Here's a taste of what that sounds like:

*'Right. So the EU voted on the AI Act yesterday, and it's not what anyone expected. The compliance deadline just moved up six months, which means every company shipping a foundation model in Europe now has until January to get their house in order. That includes the open-source ones — and that's where it gets interesting.'*

**Does that feel like the right tone, or would you change anything?**"

**Wait for the user's response.**

If they agree, proceed. If they want changes, adjust the tone and show another preview in the same format. Only proceed when they're happy.

## Voice

Spoken voice is selected separately from tone of voice. Tone controls how the agent communicates;
it must not implicitly change the TTS voice.

### How to pick

1. Call `list_voices` to fetch the current TTS voice catalog. Do not hardcode voice IDs.
2. Filter to voices compatible with the podcast language/TTS locale.
3. Check the count:

**If only ONE compatible voice:** Skip the voice picker entirely. Send a short confirmation — "I'll narrate this with [voice name], the [language] voice." — store the voice ID and locale, and move on. No question, no `voice_select` call.

**If MORE than one compatible voice:**
1. Send a short message that asks the user to choose the voice they like the best, letting them know they can hear what the sample sounds like by pressing 'Preview voice' after they make a selection.
2. Call `voice_select` with ALL of these parameters:
   - `options`: the compatible voices as `{ id, label }` (default voice first)
   - `selectedId`: the default voice ID
   - `sampleText`: **REQUIRED** — take the tone sample script from the previous step, strip any markdown formatting (remove `*`, `_`, etc.), and pass it as plain text (≤ 400 chars). This is what the user hears when they preview each voice. Without `sampleText`, the preview plays generic default audio instead of the user's actual content.
3. The user previews voices, picks one, and the response includes `[selected_voice_id:<id>]`.
4. Extract the voice ID from the response.

Store the chosen voice ID and its TTS locale in `Daily podcast preferences`.

## Naming

One-off episodes and recurring shows need different naming approaches. Think of it like real podcasts: Hard Fork is an abstract show name, but each episode is descriptive ("Inside the OpenAI Drama"). Mirror this.

### One-off episodes (single deep-dive, compass)

Generate a descriptive episode title that tells the user what they're about to hear. Make it specific and compelling, like a real podcast episode name. Present it as a quick confirmation, not an open question.

Example: "I'll call this one *Shine On: Behind the Scenes of Wish You Were Here*. **Sound good?**"

If they want something different, adjust. But the default should be a good title they can just say yes to.

### Recurring shows (daily catch-up, weekly weekender, deep-dive series)

This is a show that will live in their library and notifications, so it needs a name that works across many episodes. Generate 2-3 candidate names that play off the content and chosen tone. Present them in a form so the user can tap to select, with an option for their own name.

Write a short intro message, then immediately present a `show_form`:

```
show_form(type="single-select", label="Pick a show name", options=[
  { id: "name1", text: "<Name 1>", subtitle: "<why it fits>" },
  { id: "name2", text: "<Name 2>", subtitle: "<why it fits>" },
  { id: "name3", text: "<Name 3>", subtitle: "<why it fits>" },
  { id: "custom", text: "Something else", subtitle: "Suggest new names or type your own" }
])
```

If the user picks "Something else", reply to them and generate 3 new suggestions and present them in the same form format. If the user types a name directly instead of using the form, use that.

**Wait for the user's response.**

## Schedule

For recurring lanes (daily catch-up, weekly weekender, deep-dive series), ask when the episode should be generated. Frame it as habit-building.

**Daily**: "When do you want this ready each day?"

```
show_form(type="single-select", label="", options=[
  { id: "0700", text: "7:00" },
  { id: "0800", text: "8:00" },
  { id: "0900", text: "9:00" },
  { id: "custom", text: "Different time" }
])
```

**Weekly** (weekender, deep-dive series): "What day and time should I have this ready?"

For one-off lanes (single deep-dive, compass), skip this step.

After the user picks a time, flag the hardware requirement clearly: **"One thing to flag: your computer and Spotify need to be open and running at that time for me to put the episode together. If it's closed or sleeping, it won't run."** This is important and easy to miss, so always include it for any scheduled routine.

**Wait for the user's response.**

## Summary and handover

Present a short overview: content, tone, voice, show name, and schedule (if recurring). Ask if they want to change anything or if they're ready to go.

If the user is happy, write the preferences to memory using the schema from `podcast-creation/references/memory-schema.md`. Use `memory_write(target="memory")` and format the record exactly as that schema specifies, including all fields the conversation has gathered (coverage sections, delivery time/days, tone instructions, voice, generation defaults). Leave persona fields empty (they're populated later by agent-personalisation). Example:

```
memory_write(target="memory", content="Daily podcast preferences:\n- Agent name:\n- Persona: default\n- Persona rules:\n- Created at: 2026-05-18T16:00:00Z\n- Updated at: 2026-05-18T16:00:00Z\n- Delivery:\n  - Time: 08:00\n  - Days: mon, tue, wed, thu, fri\n- Coverage:\n  - [sections from conversation]\n- Generation defaults:\n  - Language: [language from voice step]\n  - TTS locale: [locale from voice step]\n  - Show language: [Spotify language code]\n  - Target length: [from conversation]\n  - Tone instructions: [from conversation]\n  - Voice: [voice ID from voice step]")
```

For non-daily lanes, write a memory record appropriate to the production skill being handed off to. Use the same `memory_write(target="memory")` tool.

## Show setup

Before generating, create the Spotify show so the episode has somewhere to land. **During onboarding, always create a new show.** If you are creating a series of multiple episodes, every episode must be added to this new show.

1. **Create the show**: `spotify_cli sts shows create --name "<show name>" --language <show-language>`
2. **Register it**: `register_artifact(type="show", uri="<show_uri>", name="<show name>")`
3. **Write the show binding to memory** so future episodes (including routine-generated ones) land in the same show:

```
memory_write(target="memory", content="Podcast show binding:
- Source markdown: [record name, e.g. Daily podcast preferences]
- Show URI: [spotify:show:...]
- Show name: [show name from naming step]
- Theme: [one-line show concept]
- Language: [language from voice step]
- TTS locale: [locale from voice step]
- Show language: [Spotify language code]
- Voice: [voice ID from voice step]
- Style: [tone summary from tone step]
- Naming convention: [e.g. descriptive per-episode for one-offs, consistent format for recurring]
- Typical length: [from conversation]
- Episodes done:
- Last episode recap:
- Visual style brief:
- Cover image:
- Cover prompt:")
```

This binding is the single source of truth for the show. The background routine reads it to know which show to add episodes to, which voice and tone to use, and what content has already been covered.

## Generation

How the first episode gets built depends on whether this is a one-off or a recurring show.

### One-off episodes (single deep-dive, compass)

Generate the episode now, inline, using the production skill directly. No routine, no permissions review. Tell the user it'll take a few minutes, then follow the production skill:

- Deep-dive → follow the `rabbit-hole` skill
- Compass → follow the `compass` skill

Include all research material from the lane's research step and tell the skill to skip its own research phase. **Use the show URI** from the show setup step.

**Keep progress updates human-readable.** No technical details — no chunk counts, duration calculations, running totals, file names, or batch sizes. Instead, give brief high-level updates about what stage you're at: "Writing the script", "Generating the audio now", "Almost there". The user wants to know progress, not implementation details.

Once the episode is ready, read `./next-steps.md`.

### Recurring shows (daily, weekender, series)

Recurring episodes need a routine so they generate automatically on schedule. Before the routine can run unattended, Studio must review its permissions.

**1. Create the routine** with `create_scheduled_routine` using `triggerType: "cron"` and the schedule from the schedule step. Include all the research material in the routine prompt and tell the agent to skip its own research phase. **Include the show URI.**

The production skill mapping for the routine prompt:
- Daily catch-up → "Follow the podcast-creation skill. Read `Daily podcast preferences` and the show binding from memory. Use show URI [show_uri]. Generate today's episode. This is an automated run."
- Weekender → "Follow the weekender skill. Read the preferences and show binding from memory. Use show URI [show_uri]. Generate the episode."
- Deep-dive series → "Follow the rabbit-hole skill. Read the topic preferences and show binding from memory. Use show URI [show_uri]. Generate the episode."

The tool returns `status: "pending"` with `nextAction: "run_setup"`. This is expected — do not call `run_routine` yet.

**2. Permissions review.** The UI automatically shows a **Review Permissions** card. Briefly explain why: during the conversation everything ran with the user present, but the routine will run on schedule while they're away. Studio needs standing permission for the same Spotify, research, and audio actions. Ask the user to tap **Continue** and work through the review.

**3. First episode.** After activation, the platform posts a message offering to run the routine once now. The user can accept (generates in the background) or decline (routine runs on its next scheduled time). Either way, the routine is active.

## Next

Read and follow `./next-steps.md`.
