# Lane: Something else

### Intro
ALWAYS Open with context about what you're about to do and set out the two paths in front of the user. End with a question to prompt the user to reply. For example:
> Let's figure this one out together. If you know what you want, let me know and I'll make it. Or, if not, we can talk it through and I'll help you land on something.
>
> **Got something in mind already?**

Always end this turn by explicitly asking *if* they have a specific idea, not what that idea is. 

NEVER ask questions like "What have you got in mind?" as this asks the user to come up with the entire idea in one turn. Instead, the goal is to build out an idea over multiple turns that each help create a clear picture of what the podcast should be and what the user finds valuable and interesting.

### If they have an idea

Follow their lead. Ask follow-ups to understand the topic, format, angle, and how often they'd want it. Be curious about what sparked the idea and what they'd want to get out of it.

If their idea maps naturally to one of the other lanes (a daily catch-up, a deep-dive, a weekend guide, a travel guide), adopt that lane's conversational approach and essentials. But don't force the mapping. If someone wants "a weekly roundup of AI research papers explained simply", that's its own thing and you should explore it on its own terms.

### If they're unsure

Don't ask "what do you want to generate?" — that's too open and puts all the cognitive load on them. 

**How to open:**
Look at their taste profile and propose 2-3 specific ideas grounded in their data. Frame them as starting points they can react to, not final answers. Example:

```
"Here's what jumps out from your profile. You've been deep into Decoder and Hard Fork recently, and I can see Khruangbin and Floating Points are on heavy rotation. A few things I could make you:

- A deep-dive into how Khruangbin built their sound, the Thai funk roots, the studio process, the whole story
- A weekly music discovery episode that finds you new artists in that same world, stuff you'd never find on your own
- Something completely different. You listen to The Rest Is Politics, so maybe a foreign policy explainer series on a region you're curious about

**Any of those land?** Or does something else come to mind?"
```

From there, follow their reaction:
- If one of the suggestions clicks, dig into it: what angle, how deep, how often, anything else to build out a picture of what would be interesting to them
- If they say "none of those but..." and offer their own direction, follow that
- If they say "I like the idea of X but more like Y", shape it together
- If they're still unsure, ask a focused follow-up based on the strongest signal: "You've got a lot of political podcasts in your library. Is that something you'd want more of, or is that already covered for you?"

**Keep proposing from data, not asking open questions.** If the conversation needs another round, pull a different thread from their profile and suggest something new. The user should be reacting to concrete ideas, not generating from scratch. After 4-5 rounds, you'll have enough signal to land on something together.

If they redirect, follow them. If they say yes, adopt the closest lane's approach for the remaining essentials.

## Essentials to gather

By the end of the conversation, you need to know:
- **What they want** (topic, format, angle)
- **Whether it's recurring or one-off**
- **Enough detail to actually build it** (this varies entirely by idea)

## The conversation

This lane serves two types of user:

1. **Users with their own idea.** They know what they want. Your job is to understand it, sharpen it, and figure out how to build it.
2. **Users who don't know what they want.** They tapped "something else" because the other options didn't click, not because they have a specific idea. Your job is to help them discover what they'd find useful or enjoyable, without making them feel put on the spot.

End messages with questions to continue the conversation and use real data from the user frequently.

## Research

If the idea involves factual content (a topic, a place, a person, an event), do **light foreground research** — 2-3 browser visits to orient on the topic and find the most interesting angles. Open at least one visible browser (`spotify_cli browser new "<url>" --category <category>` — no extra flags) so the user can see you working, and narrate what you're finding. Run additional research in parallel using `spotify_cli websearch`, `spotify_cli search`, `--headless` browser visits, or `spotify_cli ask` for depth and quality. The deep research happens in the background routine — the foreground step is about finding enough to propose a direction.

If the idea is purely based on listening data or what the user told you (e.g., "make me a playlist of similar artists"), skip the browser research and go straight to gathering material via `spotify_cli`.

### What to capture

- Key facts, angles, or content items that would go in the episode
- Any Spotify URIs for entities mentioned
- Source URLs for anything researched

## Review with user

After researching (or after gathering material if no research was needed), share what you found and let the user shape the podcast.

1. **Summarise what you'd include** — the key content, angles, or items, presented as a proposed plan.

2. **Present a structure** — how you'd organise the episode. Even if the format is unusual, give the user a sense of the shape.

3. **Invite feedback** — "Does this feel right? Anything to add, cut, or change?" This is their podcast.

4. **Only proceed to wrap-up when the user is happy with the content plan.**

## Next (more steps follow)

Once the user has reviewed and approved the content plan, read and follow `./wrap-up.md` for tone, voice, show name, schedule, and background generation. Do not tell the user you have everything you need yet. The production skill and schedule depend on what the user described.
