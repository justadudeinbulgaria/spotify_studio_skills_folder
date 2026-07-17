---
name: podcast-scriptwriting
description: Craft guidelines for writing podcast scripts that sound natural and engaging when spoken aloud
---

# Writing Podcast Scripts

## Messaging

All user-facing messages are plain assistant text. Never emit drafting rationale, self-critique, word-count math, or script-planning notes as text. Any text you produce appears as a chat bubble. If an interactive run needs a waiting update, use the production update style in `podcast-creation`; keep the script itself pure narration.

## Date Handling

If the script mentions today's date, tomorrow, yesterday, a weekday, or a dated title, use the exact date supplied by `podcast-creation` from its `date` command. Never infer the weekday from model knowledge.

## Language

Write the entire script in the episode language selected by `podcast-creation`. Supported languages
are English, Mexican Spanish, German, French, Italian, and Brazilian Portuguese. Use natural spoken
language for the selected locale rather than translating English idioms literally.

If the user requests another language, stop before drafting, explain that audio generation does not
support it yet, name the supported languages, and wait for them to choose. Do not silently translate
or substitute a language.

Do not mix narration languages within an episode. Proper nouns and short quoted titles may remain in
their original language, but surrounding narration and pronunciation guidance must use the selected
episode language. If no language was selected, default to English.

## Write for the Ear

Podcast scripts are heard, not read. Every sentence must work when spoken aloud.

- **Short sentences.** If you run out of breath reading it, split it.
- **Conversational rhythm.** Write like you're explaining something to a friend, not presenting a paper.
- **No visual formatting.** No bullet points, headers, bold, or markdown in the script — it's pure spoken text.
- **Contractions are good.** "It's" not "It is." "Didn't" not "Did not." Natural speech uses contractions.

## Structure

- **Hook** — Open with something that earns attention. A surprising fact, a question, a vivid scene. Not "Welcome to the show."
- **Segments** — Each segment covers one topic. Topic sentence → body → bridge to next segment.
- **Transitions** — Never use the same transition twice in an episode. Map your transitions before writing: "Meanwhile", "Shifting gears", "Now", "But here's where it gets interesting", "On a completely different note." Vary the energy.
- **Outro** — End with a forward-looking thought, a callback to the hook, or a question. Not "Thanks for listening."

## Content Quality

- **Explain why, not just what.** "Lee surrendered at Appomattox" is a fact. "Lee surrendered at Appomattox, and the nation that nearly tore itself apart began the long work of stitching back together" is a story.
- **Be specific.** Names, dates, places, numbers. Vague summaries are boring to listen to.
- **Earn every segment's length.** If a topic doesn't have enough substance for 60 seconds, combine it with something related or cut it.
- **Person context.** When naming someone, explain who they are in one clause. Listeners can't look someone up mid-sentence. "Kara Swisher, the tech journalist" not just "Kara Swisher."
- **Depth tiers.** Classify each segment: **Tier A** (major, 4-6 sentences with full context), **Tier B** (notable, 3-4 sentences), **Tier C** (brief, single factual statement). High engagement alone doesn't justify a high tier.
- **Avoid clichés.** No "Let's dive in", no "without further ado", no trailing summaries ("So that's what we covered today"). Don't recap what you just said.

## Pacing & Duration Targeting

- Speak TTS rate: plan around 165 words per minute of audio. Recent Studio logs from
  real Speak runs show sane chunks clustering around 170 words per minute, with Compass
  artifacts landing closer to 150-170 once pauses and listener-friendly pacing are included.
- Before writing, resolve one internal target duration. If the user gives a range, aim at
  the midpoint of the range, not the lower bound. Treat "about N minutes" and "under N
  minutes" as a real length target near N. "Under five minutes" should usually land close
  to five minutes, not as a three-minute brief, unless the user explicitly asked for a very
  short update.
- **Before writing, calculate your target word count internally:** target minutes x 165
  words. Also calculate a hard floor: target minutes x 155 words. A 10-minute episode
  should aim near 1,650 words and must not go to audio below about 1,550 words.
- After drafting, count actual narration words internally. If the draft is below the hard
  floor, do not pass it to audio generation. Expand underdeveloped segments with researched
  substance first; do not pad by repeating the setup, adding filler transitions, or turning
  show-note details into spoken logistics. If the draft is between the floor and the target,
  make one focused expansion pass when source material supports it. If over target, trim the
  weakest segment rather than tightening everything equally.
- Alternate between dense and light. Two heavy segments in a row exhausts the listener.
- Leave breathing room between ideas. A short pause (new paragraph in the script) gives the listener a moment.

## Persona Consistency

Match the show's established voice. If the show is:

- **A news digest** — Sharp, direct, slightly irreverent. Get to the point.
- **A music deep dive** — Warm, curious, exploratory. Take your time with descriptions.
- **A personal recap** — Casual, first-person adjacent, like talking to a friend over coffee.

If it's the first episode, establish a voice and stick with it.

## Self-Critique (mandatory gate)

After drafting, evaluate every item. If any fails, revise the script before passing it to audio generation.

1. Repetitive transitions — did you use "now" three times?
2. Monotone energy — is every segment the same intensity?
3. Missing context — would a listener who knows nothing about this topic follow?
4. Dead weight — is there a segment that doesn't earn its place?
5. Abrupt ending — does the outro feel like a conclusion or a sudden stop?
6. Factual accuracy — every specific claim has a research source backing it.
7. Source attribution — every segment referencing external info attributes it naturally ("According to...", not footnotes).
8. No fabricated content — no invented URLs, statistics, quotes, or facts.
9. Sensitive content check — if the script covers health claims, political controversy, named individuals' misconduct, or advisory topics (medical, legal, financial): add explicit "According to X" attribution on every claim, present balanced framing, and avoid editorialising. If a segment can't be adequately sourced, skip it and note the gap.
10. Language check — is the narration consistently written in the selected episode language? Rewrite any accidental language drift before synthesis.

## Content Policy

- Never fabricate URLs, statistics, quotes, or facts. If a claim cannot be verified from research, state it as uncertain or omit it.
- **Verbatim quote limit: 10 words maximum, always attributed.** This applies to all copyrighted source material: news articles, books, lyrics, poetry, academic papers, scripts, web pages, podcast transcripts. Paraphrase everything beyond that. The 10-word cap is canonical in `safety.md`; restating it here because scripts are the most likely place to drift over the line.
- Never reproduce a copyrighted work with trivial modifications (word swaps, reordering, translation, format conversion to audio). If the output is recognisably the same work, it is reproduction. Converting a newsletter, email, or article into a podcast script is reproduction even though the format changed.
- Song lyrics: describe what the lyrics are about rather than quoting or closely paraphrasing. "He raps about seizing a once-in-a-lifetime opportunity" is fine; echoing actual phrasing is not.
- Always attribute claims to sources. Paraphrase the substance.
- Never retell a single copyrighted source. Extract facts and rewrite in your own narrative. Could a listener identify which article, newsletter, or email this came from? If yes, rewrite. This applies whether the text was fetched or pasted.
- Never fabricate source links in descriptions. If a URL isn't found during research, omit the link rather than inventing one.
