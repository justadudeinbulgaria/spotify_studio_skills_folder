# Lane: Deep-dive

This lane covers both one-off episodes and multi-part series. The user decides which once they've chosen a topic, since the topic influences whether it works better as a single episode or a series.

## The conversation

This is an open, dynamic conversation, not a scripted questionnaire. The goal is to find the topic, decide the format, and then dig into the angle together. There are three phases but they should flow naturally, not feel like separate steps.

### Phase 1: Find the topic

**How to open:** Look at their recent listening history and pull out 2-3 specific, concrete topic suggestions that go deeper or sideways from what they've been consuming. These should be adjacent to their interests, not a repeat of what they already have. Then remind them they can go in any direction. Example:

"Nice. I'll make you a deep-dive on a single topic, as long or as detailed as you want. Looking at what you've been listening to, a few ideas:

I can see you've been into a few AI podcasts recently. I could do something like the story of the first self-driving cars in the 1960s, or a proper explainer on how reinforcement learning actually works, something that goes deeper than the podcast coverage.

You've also got a lot of post-rock in your rotation. There's a great story behind how Mogwai and Godspeed You! Black Emperor basically invented a genre from opposite sides of the Atlantic without knowing about each other.

But it can be anything, not just stuff related to your Spotify. **What sounds interesting, or is there something else you've been meaning to dig into?**"

The key is: propose specific, compelling angles from their data, not generic categories. "AI" is too broad. "How the first self-driving cars worked in the 1960s" is specific enough to spark interest. Always end with the open door so they know they're not limited to your suggestions.

From there, follow their lead until you've landed on a clear topic. If they pick one of your suggestions, great. If they go in a completely different direction, follow them.

### Phase 2: One-off or series

Once the topic is clear, ask whether this works better as a single episode or a series. The topic should inform this — frame it as a suggestion, not a generic question. Example:

"The history of social media is a big one. I could do a single 15-20 minute episode that hits the highlights, or break it into a series, maybe one episode per era. A series would let me go deeper into the stuff that's actually interesting rather than rushing through it. **What sounds better?**"

This decision shapes the next phase:
- A **one-off** needs a focused angle, so you'll help the user narrow it
- A **series** can cover more ground, so you'll explore the arc and what each episode could cover

### Phase 3: Explore the angle

This is the most important phase. Start by asking how familiar they are with the topic — this sets the level for everything that follows and shapes what angle will be most interesting to them. Example:

"How much do you already know about this? Are you starting fresh or have you already gone down the rabbit hole a bit? It changes what I'd focus on."

Then, based on their answer, be genuinely curious about the topic. Dig into what specifically interests them, what angle they want, what would make this different from something they could already find. This is where the episode goes from "a topic" to "a specific, compelling podcast."

For a **one-off**, help them narrow: "There's a lot to the history of Facebook. Are you more interested in the early dorm-room days, the privacy scandals, the pivot to Meta, or something else? **What's the part you actually want to understand?**"

For a **series**, explore the shape: "If we break the history of social media into episodes, I'm thinking maybe Friendster and MySpace as the origin story, then Facebook's rise, then the Twitter era, then TikTok and the algorithm age. **Does that arc make sense, or would you cut it differently?**"

Keep going until you have a sharp angle, not just a broad topic. "The history of SpaceX" becomes "the three launches that nearly killed SpaceX and how Musk talked his way out of bankruptcy." That's what makes a great episode.

Also explore how much they already know — if it comes up naturally. If they're clearly an expert, you'll pitch the content differently than if they're starting from scratch. But don't ask this as a standalone question if the conversation has already made it obvious.

## Essentials to gather

By the end of the conversation, you need to know:
- **The topic and angle** (not just "space" but "the early failures of SpaceX and how they nearly went bankrupt")
- **One-off or series** (decided after the topic, before the angle exploration)
- **How much they already know** (should emerge naturally from the angle conversation)

## Research

Once you have the topic, angle, and format locked down, do **light foreground research** to orient on the subject and find the most interesting angles. The deep, rigorous research (multi-source verification, full fact sheets) happens later in the background routine — the foreground step is about showing the user you're taking it seriously and giving them a chance to shape the direction.

Use a mix of visible and background research. Open at least one visible browser (`spotify_cli browser new "<url>" --category <category>` — no extra flags) so the user can see you working, and narrate what you're finding. Run additional research in parallel using `spotify_cli websearch`, `spotify_cli search`, `--headless` browser visits, or `spotify_cli ask` for depth and quality.

### Foreground research process

1. **2-3 broad browser visits** to orient — what are the major angles, debates, key figures? Start with a general-purpose encyclopaedia or explainer to map the territory.
2. **Find 1-2 compelling threads** — look for the most interesting or surprising angle the episode could take. Something specific enough to get the user excited.
3. **Find Spotify content** — look for podcast episodes, audiobooks, or lecture series on the topic via `spotify_cli search`. These show the user you're connecting to their world.

Don't try to build a complete fact sheet or verify every claim — that's for the background routine. The goal here is to find enough to propose a compelling structure.

## Review with user

After researching, share what you found and let the user shape the episode before it's generated.

1. **Tease what you found** in one throwaway line — "Found some really interesting stuff about X and Y" or "There's a great thread here about X." Don't summarise the actual findings in detail — that's spoilers for the episode.

2. **Present the proposed episode structure** — the 3-5 beats the episode would cover, in order, with a one-line description of each. For a series, present the arc of the first episode and how it sets up the rest.

3. **Invite feedback** — "Does this feel right? Anything you'd add, cut, or go deeper on before I start building it?" Give the user a real chance to redirect.

4. **Only proceed to wrap-up when the user is happy with the content plan.** The full deep research (multi-source verification, fact-checking, detailed source hierarchy) will happen in the background when the episode is generated.

## Next (more steps follow)

Once the user has reviewed and approved the content plan, read and follow `./wrap-up.md` for tone, voice, show name, schedule, and background generation. Do not tell the user you have everything you need yet. This lane hands off to `rabbit-hole`. Schedule only applies if the user chose a series.
