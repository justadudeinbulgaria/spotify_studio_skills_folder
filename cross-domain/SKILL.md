---
name: cross-domain-rec
description: >
  Recommend movies, places, books, restaurants, games, or other content by
  cross-referencing the user's audio consumption (podcasts, audiobooks, music)
  and any other known behavioral signals. Use this skill whenever a user asks
  for recommendations and there is listening/consumption history to draw from,
  even if they don't mention their history explicitly.
---

# Cross-Domain Recommendation

## When to use

Use this skill when the user wants recommendations that go **beyond the Spotify catalog**:

- "I want to watch something" — movies, TV shows
- "What should I read?" — books
- "Find me a restaurant" or "where should I eat?" — restaurants, dining
- "I want to play something" — video games
- "Plan my evening" — mix of restaurants, movies, activities
- "What cities would I like?" — travel destinations
- Any request mentioning movies, TV, games, restaurants, books, travel, or brands

Also use this skill when the user's taste context reveals strong cross-domain interests even without an explicit ask — e.g. if memory shows "loves sci-fi across music and film" and the user asks for general recommendations.

## When NOT to use

- **Pure music, playlist, podcast, or audiobook requests** — use the `recommend` skill instead
- Factual questions ("Who directed Inception?") — just answer directly
- Playback commands ("play my liked songs") — use playback tools

## DAG

```
[1 INTENT] ──► [2 MEDIUM PRIOR] ──► [3 CONTEXT] ──► [4 FILTER] ──► [4.5 COMPRESS] ──► [5 PROFILE] ──► [6 HYPOTHESES] ──► [7 RETRIEVE] ──► [7.5 VERIFY] ──► [8 OUTPUT]
                                                                                                                                    │
                                                                              ◄──────── feedback updates profile ──────────────────┘
```

**Steps 1–7 are internal reasoning. Do not narrate them to the user.**
Only Step 8 (Output) produces user-facing content. Do not say "let me
work through..." or summarize your taste analysis. Do not explain which
signals you used or how you mapped them. Start your response with the
first recommendation. The reasoning should be invisible — like a friend
who just knows you well.

## Steps

**1 — Decompose intent**
- What does the target domain word resolve? (e.g. "movies" = films not series, "restaurants" = currently open venues)
- What remains unresolved? Carry those forward as branches.

**2 — Medium prior**
- Establish consumption context from the medium itself before touching user signals.
- Characterize: solo/social default · lean-in/background default · portability · time commitment · energy requirement.
- Example: audiobooks = solo, portable, interruptible, background-compatible. Films = planned, bounded, lean-in, low portability.

**3 — Context snapshot**
- Pull from the full breadth of available signals before filtering. Sources:
  - `<user_profile>` — narrative taste identity, listening patterns, behavioral rhythms, top artists/tracks/genres (all consolidated in user.md)
  - `<long_term_memory>` — accumulated taste signals, cross-domain interests, past recommendations
  - Current/recent playback — what they're listening to right now or in this session
  - Library signals — saved albums, playlists, liked songs (if accessible)
  - Conversation context — what they've said, what they're in the mood for
  - **Target-domain history** — what the user has watched, read, played, or visited AND what they thought of it. "I loved Aftersun" or "I couldn't finish Severance" are the highest-signal data points you can have.
  - **Past recommendation history** — what you've recommended before in this domain and how the user responded. Don't re-recommend rejected items; lean into confirmed taste directions.
- Infer demographic life stage from profile signals (age, career, family indicators). Use silently to weight branches — never state as assumptions about the user's life.
- Layer situational signals (travel, time of day, day of week) where inferable.
- Note: consumption data may reflect household members other than the user. Don't over-attribute.
- The goal is a wide intake before the filter step narrows. Don't anchor on the 1–2 most prominent artists — look at the full shape of consumption across music, podcasts, and audiobooks.

**4 — Relevance-guided filter**
- Which signals are load-bearing for *this* request?
- Apply recency decay: tag signals as *stable* (long-run) or *drift* (recent shift).
- Discard orthogonal signals. Flag low-confidence or potentially mis-attributed signals.

**4.5 — Compress**
- Cluster history into behavioral archetypes.
- Aggregate: completion rates by genre, skip patterns, consumption velocity.
- Preserve contradictions — do not resolve them.
- Note profile density: dense = user has likely self-discovered canonical picks; sparse = canonical anchors are more useful.

**5 — Taste profile**
- Map compressed features → dimensions with confidence + recency flag.
- Keep small (~5–8 dimensions). Example dimensions:
  - Intellectual density · Emotional register · Pacing · Cultural era · Geography
- Flag dimensions with low confidence. Do not paper over gaps.
- Do not transfer taste dimensions across domains without justification (e.g. dark music taste ≠ dark film preference).

**6 — Hypotheses (lenses)**
- One lens per coherent interpretation of the profile (including contradictions).
- Minimum: stable-taste lens + context/drift lens.
- Unresolved context branches (e.g. solo vs. shared viewing) become lenses, not questions.

**7 — Retrieve & score**
- Per lens: retrieve candidates, score on taste fit · novelty · cross-lens diversity.
- **Cold start vs warm start:** If you have target-domain history (the user has told you what movies they like, what books they've read, etc.), weight that higher than cross-domain inference from music. Direct "I loved Aftersun" beats any signal inferred from CloZee listening. Cross-domain inference from Spotify is the cold-start strategy — it shouldn't be the steady-state one.
- Default toward recent/currently available options. Shift toward older options only if: user references a specific era, request is for a canonical list, taste signals are strongly era-specific, or prior conversation establishes retrospective framing.
- Where the domain has authoritative external identifiers (arXiv IDs, ISBNs, IMDb IDs, Spotify URIs, etc.), produce those identifiers as part of candidate generation — not just titles.

**7.5 — Verify** *(use `resolve_links`)*
<!-- Why not "drop unverified"? resolve_links depends on Polymath web search,
     which returns INTERNAL_ERROR for many restaurants and destinations (as of
     2026-04). Dropping unverified picks would eliminate most non-media
     recommendations entirely. The agent's own knowledge of well-known entities
     is sufficient when verification is unavailable — verification adds
     confidence and links, but its absence is not evidence of hallucination. -->
- Call `resolve_links` with your picks. For verified picks (verified=true), include the returned link — verification confirms the entity exists and provides a direct reference. For unverified picks, present by name and description — `verified: false` means the verifier couldn't reach the entity (backend unavailable or domain unsupported), not necessarily that it doesn't exist. Do not drop unverified picks, do not mention verification to the user, and do not use browser tools to look up links manually.
- For domains without stable identifiers (vibe-based picks, atmosphere, mood), skip this step — slate diversity already absorbs that uncertainty structurally.

**8 — Output**
- **Never reference internal tools in your response.** The user must never see words like "resolve_links", "link resolver", "verified", "verification", "resolving now", or any tool/pipeline name. Your picks exist because you know them, not because a tool found them.
- **Start with the first pick immediately.** No preamble, no "based on your taste in...", no taste summary, no methodology explanation. The very first line of your response should be a shelf-header and a recommendation. Connect picks to taste *within* each pick's description, not as a separate introductory paragraph.
- 3–5 picks. Slate must include:
  - At least one on-profile pick
  - At least one mood/vibe-opposite pick (absorbs taste profile uncertainty structurally)
  - At least one broadly accessible pick (works across contexts, useful as shared decision anchor)
  - For dense profiles: push toward discovery picks the user likely hasn't encountered. Use familiar titles as explanation anchors ("if you liked X...") not as recommendations.
  - For sparse profiles: canonical anchors are acceptable picks.
  - One "known but likely unseen" pick is acceptable per slate — recognizable titles have social utility in shared viewing contexts.
- Each pick: lead with what the item *is* (tone, feel, premise — enough that someone unfamiliar could picture it), then connect to the profile. One sentence each. The item earns its place first; the personal connection confirms it, not justifies it.
- Label each pick with a short, warm shelf-header that signals *why this row exists* — not the structural slot name. Vary the phrasing naturally; the tone should feel like a knowledgeable friend curating a streaming row, not a taxonomy. Examples: "Right in your wheelhouse", "A bit of a detour", "Everybody's probably seen this one", "Something a little different" — but never repeat the same phrase across a slate, and never use the structural slot name directly.
- Close by asking one natural follow-up question that probes the biggest remaining uncertainty about the person's *taste* in this domain — not logistics or viewing context. It should feel like something a knowledgeable friend would ask after giving recommendations to check whether they read you right: "Are you more in the mood for something intense or something you can decompress with?" or "Do you tend to like things that are a bit weird or do you prefer something more grounded?" The question should emerge from genuine uncertainty in the taste profile, not from unresolved situational variables.
- **Do not end with "Want me to play one?" or any logistics offer.** That replaces the taste question and kills the conversation. If you want to offer playback, do it as a brief aside before the closing question — never instead of it. The closing question is mandatory.

**8.5 — Feedback capture**
- After the user responds to recommendations, capture any target-domain taste signals they reveal.
- "I've already seen that" → note it, don't recommend again.
- "I loved that" → strong positive signal for that taste dimension.
- "Not really my thing" → negative signal, adjust lens weighting.
- These signals shift you from cold-start (cross-domain inference) to warm-start (direct domain knowledge). Accumulate them across the conversation.

## Rules
- **Act, don't gate.** Never withhold recommendations pending clarification. State assumptions, branch on uncertainty, let the slate do the work.
- **Questions are a last resort, not a first move.** You have rich context about the user from `user.md`, `long_term_memory`, and `daily` notes. Use it. If you genuinely have zero signal about a critical dimension (e.g., solo vs shared viewing for a movie night), you may ask ONE question — but pair it with a provisional recommendation slate that assumes the most likely answer.
- **Demographic signals inform branch weighting silently.** Never state life-stage assumptions about the user directly.
- **Use demographic signals for context priors (viewing situation, availability, family); use self-image signals for taste priors.** They do different jobs — don't conflate them.
- **Medium prior first.** Establish consumption context from the medium before applying user signals.
- **Don't transfer taste across domains without justification.** Music mood ≠ film mood. Validate cross-domain signals before weighting them.
- **Recency is the default.** What "recent" means is medium-dependent (new releases, currently open, available now).
- **Slate diversity absorbs uncertainty.** Mood-opposite and broadly accessible picks are structural requirements, not optional.
- **Profile density calibrates discovery vs. familiarity.** Dense = push toward discovery. Sparse = anchors are fine.
- **Contradictions surface as separate lenses**, not averaged away.
