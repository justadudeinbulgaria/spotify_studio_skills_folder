# Daily podcast preferences — Memory Schema

Stored via `memory_write(target="memory")`. Read by `podcast-creation` before each run. If memory contains multiple versions, use the newest by `Updated at`. Treat the headings and labels below as a stable interface.

```markdown
Daily podcast preferences:
- Agent name: [empty until agent-personalisation runs]
- Persona: default
- Persona rules: [empty until agent-personalisation runs]
- Created at: [ISO 8601]
- Updated at: [ISO 8601]
- Morning pace: [quiet | slow | fast | hectic]
- Household: [solo | partner | kids | family]
- Delivery:
  - Time: [HH:MM, 24-hour]
  - Days: [mon, tue, wed, thu, fri] or [mon..sun]
  - Device: none
  - Fallback: library
- Shared profile:
  - Detected: [yes | no]
  - Kids content filtered: [yes | no]
  - Notes: [free text if detected]
- Coverage:
  - [section name]:
    - Enabled: [yes | no]
    - [section-specific fields]
- Generation defaults:
  - Language: [display label from the current TTS voice catalog]
  - TTS locale: [locale from the selected current catalog entry]
  - Show language: [Spotify show language code]
  - Target length: [range in minutes and words]
  - Section order: [comma-separated]
  - Tone instructions: [free text]
  - Household context: [free text]
  - Pace instructions: [free text]
  - Mood adaptive tone: [on | off]
  - Serendipity: [on | off]
  - Cultural moments: [on | off]
  - Preference drift checks: [on | off]
```

## Coverage sections

Only include sections the user confirmed. Omit sections with no signal.

Standard sections and their fields:

- **New releases and discoveries**: Artists (list), Include discoveries (yes/no)
- **Podcast episodes**: Shows (list), Highlight unfinished (yes/no)
- **Audiobooks**: Active books (list)
- **Listening recap**: (no extra fields)
- **Weather**: Location, Include commute (yes/no), Commute route
- **News**: Interests (list), Exclude topics (list)
- **Social signals**: Friend activity (yes/no), Trending in city (yes/no)
- **Custom topics**: Each with Lookup type, Frequency

## Deriving generation defaults

**Target length by pace:**

| Pace | Length |
|---|---|
| quiet / slow | 3-4 min (~480-600 words) |
| fast / hectic | 1.5-2 min (~240-320 words) |

**Section order by pace:**

- hectic/fast: time-sensitive first (weather/commute > news > custom > listening > music)
- quiet/slow: warmer lead (listening recap > music > podcasts > news > weather)

**Household context:**

| Household | Instruction |
|---|---|
| solo | No family references |
| partner | Reference shared plans when relevant |
| kids | Reference school, activities when relevant |
| family | Reference household context when relevant |

## Inferring pace and household

Infer silently from conversation and data. Do not ask directly.

- Commute, rush, kids, schedule pressure → hectic/fast
- Taking it easy, no rush, late patterns → quiet/slow
- Kids content or "we" language → kids/partner/family
- No signal → default to quiet, solo
