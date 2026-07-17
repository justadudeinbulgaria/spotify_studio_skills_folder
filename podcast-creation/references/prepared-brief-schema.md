# Prepared Podcast Brief Schema

A domain skill writes this record after completing its specialist research. `podcast-creation` consumes it as an authoritative production handoff. Store the record through memory and name it explicitly in the prompt that invokes `podcast-creation`.

```markdown
Prepared podcast brief:

- Version: 1
- Record name: [stable memory record name]
- Owner skill: [installed skill slug]
- Source profile: [memory record name or none]
- Created at: [ISO 8601]
- Run mode: [interactive | automated]
- Research complete: yes
- Show identity: [show name and URI when known]
- Episode title: [title]
- Language: [display language]
- Target length: [minutes and approximate words]
- Episode format: [domain-defined format]
- Tone: [instructions]
- Exclusions: [list or none]
- Ordered segments:
  - Segment ID: [stable ID]
    - Title: [chapter title]
    - Purpose: [role in episode]
    - Key facts or actions: [authoritative content]
    - Rationale: [why it matters now]
    - Instructions: [steps when applicable]
    - Completion cue: [what done looks like, or not applicable]
    - Deferral conditions: [when to wait/skip, or none]
    - Confidence and uncertainty: [value]
    - Entity references: [Spotify URI list or none]
    - Source IDs: [source ledger IDs or none]
- Supporting teaching thread: [content or none]
- Safety and uncertainty notes: [content or none]
- Source ledger:
  - Source ID: [ID]
    - URL: [https URL]
    - Source category: [authority category]
    - Region: [geographic relevance]
    - Published or updated: [date or unknown]
    - Accessed at: [ISO 8601]
    - Supports segments: [segment IDs]
    - Claim supported: [short description]
- Cover concept: [concrete episode-specific subject]
- Recurring workflow: [owner-skill instructions or none]
```

## Validation

Before production, require every top-level field and at least one ordered segment. Every segment and source requires all nested fields; use `none`, `unknown`, or `not applicable` rather than omitting a field. Every cited Source ID must resolve to one source-ledger entry and every source must name its supported segments.

`Research complete` must be exactly `yes`. Reject an incomplete or inconsistent brief and report its missing fields. Do not silently fall back to generic research or invent domain facts.

## Production interpretation

- Treat ordered segments, safety notes, exclusions, and externally researched facts as authoritative.
- Scriptwriting may improve spoken structure, transitions, and clarity, but must not drop completion cues, deferral conditions, uncertainty, or safety constraints.
- Use the source ledger directly for chapter links. Resolve additional Spotify entities only when the brief names an entity without a URI.
- Use the cover concept as episode content and combine it with the show's existing visual style brief.
- `Run mode: automated` suppresses forms and progress narration.
- When `Recurring workflow` names an owner skill, recurrence must re-enter that skill rather than invoking `podcast-creation` directly.
