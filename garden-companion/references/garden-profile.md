# Garden Profile Schema

Store with `memory_write(target="memory")`. The record is append-only: write a complete new version and use the newest `Updated at` on later runs. Do not retain a street address or precise coordinates by default.

```markdown
Garden profile:

- Version: 1
- Created at: [ISO 8601]
- Updated at: [ISO 8601]
- Location:
  - Coarse place: [city/region or postal district]
  - Country/region: [value]
  - Hemisphere: [northern | southern | tropical/equatorial]
  - Timezone: [IANA timezone when known]
  - Preferred terminology: [user's own wording first; otherwise locale-appropriate garden/yard and autumn/fall terms]
  - Climate and hardiness notes: [supporting context, not a substitute for current conditions]
  - Useful source categories discovered: [category + regional relevance; do not hard-code publication names]
- Outdoor spaces:
  - [name]:
    - Type: [garden | yard | patio | balcony | allotment | community plot]
    - Size: [rough description or unknown]
    - Aspect/exposure: [value or unknown]
    - Soil/containers: [value or unknown]
    - Water/irrigation: [value or unknown]
- Plants:
  - Common name: [value or unknown]
    - Scientific name: [value or unknown]
    - Garden area: [name or unknown]
    - Identification status: [confirmed | hypothesis]
    - Identification confidence: [high | medium | low]
    - Evidence: [user statement | user uncertainty | other]
    - Last observed: [date or unknown]
    - Notes: [condition, age, cultivar, or uncertainty]
- Goals: [ordered list]
- Garden vision and style: [the user's ideal, function, look, or maintenance style in their own words]
- Current concerns and learning interests:
  - [date]: [plant concern, garden problem, or skill the user wants to develop]
- Last goals and concerns check-in: [date or unknown]
- Constraints:
  - Available time: [duration per week]
  - Accessibility: [value or unknown]
  - Children/pets: [only when volunteered or relevant]
  - Avoid: [methods, materials, tasks]
- Ecological preferences:
  - Default: ecological
  - Notes: [wildlife, water, peat-free, organic, or user exceptions]
- Episode settings:
  - Format: [action-led | balanced-magazine | learning-led]
  - Target length: [approximately 10 minutes by default]
  - Job count: [3-5 by default]
  - Depth: [concise | standard | detailed]
  - Tone: [calm, practical, encouraging by default]
- Garden observations:
  - [date]: [user-confirmed change, success, failure, or condition]
- Job history:
  - [date suggested]: [job]
    - Status: [suggested | completed | deferred | corrected | irrelevant]
    - Status source: [explicit user feedback or suggested-only]
    - Notes: [why repeated, deferred, or changed]
```

## Identification rules

- A user's explicit identification is confirmed unless they express uncertainty.
- An uncertain identification starts as `Identification status: hypothesis`.
- Never silently promote a hypothesis to confirmed.
- Use species-specific pruning, feeding, toxicity, invasiveness, disease treatment, or chemical advice only after identity is confirmed.
- If confirmation is unavailable, use the broader plant category and give only advice safe across plausible identities.

## Update rules

- Preserve confirmed facts unless the user corrects them.
- Preserve the user's own terminology and vision; do not infer a formal style label from location alone.
- Keep uncertainty explicit; `unknown` is better than a guess.
- Revisit goals and current concerns about monthly during interactive use, or sooner after a user-reported change; automated runs continue from the newest profile without asking.
- Suggested work remains `suggested` until the user reports an outcome.
- Record corrections without blaming the user or the previous episode.
- Store only gardening context needed for future advice. Do not infer sensitive household details from gardening context.
