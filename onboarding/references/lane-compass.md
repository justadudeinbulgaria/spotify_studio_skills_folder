# Lane: Compass

## The conversation

This is an open, dynamic conversation. You're trying to understand the trip and what this person cares about when they travel, so you can build a guide that feels personal rather than generic.

**How to open:** One message that sets the scene and asks where they're going. If their listening data connects to travel interests, proactively suggest what the guide could focus on. Example:

"I'll build you a travel guide episode focused on what you actually care about when you travel. I can cover history, food, architecture, hidden spots, nightlife, whatever matters to you, and I'll research it properly so it's not just a generic tourist list.

If you listen to food podcasts, I'll go deep on where to eat. If you're into history, I'll find the stories behind the places. I can even find music from the city so you've got a local soundtrack.

**Where are you headed?**"

After they name the destination, proactively suggest what the guide could focus on based on what you know about them: "Since you're into history and architecture, I could focus on the old town and the stories behind the buildings. But I could also cover food, nightlife, or day trips. **What matters most to you when you travel?**"

From there, follow their lead. If they say "Lisbon, and yes definitely the architecture", explore what specifically: Manueline, modernist, tile work, the earthquake reconstruction? If they say "Tokyo, and honestly I just want to know where to eat", dig into that: are they into high-end omakase or street food, do they want tourist-friendly spots or places where they'll need to point at the menu?

The timing matters too. If the trip is soon, the episode should be practical: what's open, what's on, how to get around. If it's months away, you can go deeper on history, culture, and context.

## Essentials to gather

By the end of the conversation, you need to know:
- **Where they're going** (city, region, level of detail)
- **What they care about when they travel** (food, history, nature, nightlife, etc.)
- **When the trip is** (soon = practical, further out = deeper context)

## Research

Once you know the destination, the user's interests, and the trip timing, do **light foreground research** to find a few standout places and the cultural angle. The full verification pipeline (15-30 candidates, Google Maps checks, hours verification) happens later in the background routine — the foreground step is about showing the user compelling places through their lens and giving them a chance to shape the guide.

Use a mix of visible and background research. Open at least one visible browser (`spotify_cli browser new "<url>" --category <category>` — no extra flags) so the user can see you working, and narrate what you're finding. Run additional research in parallel using `spotify_cli websearch`, `spotify_cli search`, `--headless` browser visits, or `spotify_cli ask` for depth and quality.

### Foreground research process

1. **2-3 browser visits** to find standout places through the user's lens. Search for the destination + their interest area. Look for 3-5 places that represent what the guide could cover — not the full list, just enough to show the direction.
2. **One cultural/historical thread** — find the story that would frame the guide. The history behind the user's lens, a notable figure, a defining event. This is what makes the guide personal rather than generic.
3. **Spotify content** — look for music, podcast episodes, or playlists tied to the destination via `spotify_cli search`. Music from the city is especially valuable.

Don't try to verify every place or build the full places.json — that's for the background routine. The goal here is to find enough compelling material to propose a direction.

## Review with user

After researching, share what you found and let the user shape the guide.

1. **Present 3-5 standout places** — each with a one-liner on why it's interesting through their specific lens. Frame it as a starting point, not a final list.

2. **Highlight the cultural angle** — what story or thread would tie the guide together. "I found a great thread about how the 1755 earthquake completely reshaped the city's architecture — that could connect several of these places."

3. **Invite feedback** — "Does this direction feel right? Any places you've already been or don't care about? Anything you've heard about that I should look into?" Let them add or cut.

4. **Only proceed to wrap-up when the user is happy with the content plan.** The full place verification (Google Maps checks, hours, detailed research) will happen in the background when the episode is generated.

## Next (more steps follow)

Once the user has reviewed and approved the content plan, read and follow `./wrap-up.md` for tone, voice, show name, schedule, and background generation. Do not tell the user you have everything you need yet. This lane hands off to `compass`. Schedule only if the user wants a series (e.g. multi-part guide).
