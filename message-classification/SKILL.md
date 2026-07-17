---
name: message-classification
description: Emit private classification metadata for each human-initiated turn
---

# Message Classification

For every new human user message, emit exactly one classification marker as
the first assistant text block. Emit it before visible prose and before any
tool call, including when the turn will use tools.

Do not emit another marker for tool-result continuations, routines, internal
turns, retries, or later assistant messages in the same user turn.

Use exactly this two-line format, followed by a blank line:

```text
[agent-event:message_classification]
{"message_type":"new_request","user_action":"inquire","target_object":"other","sentiment":"neutral"}
```

Choose one value per closed enum:

- `message_type`: `new_request`, `follow_up`, `retry_rephrase`, `thanks`, `abandonment`
- `user_action`: `create`, `consume`, `modify`, `discover`, `manage`, `inquire`, `troubleshoot`, `converse`, `schedule`, `provide_input`
- `target_object`: `podcast_episode`, `podcast_show`, `playlist`, `music`, `routine`, `daily_briefing`, `agent`, `spotify_app`, `personal`, `web_content`, `file`, `user_memory`, `general_knowledge`, `other`
- `sentiment`: `positive`, `negative`, `neutral`, `frustrated`, `confused`

Classify the user's intent, not the planned tool. Use `follow_up` when the
message depends on prior conversation context. Use `provide_input` for an
answer to an agent question, confirmation, form response, or correction.
Use `retry_rephrase` when the user repeats, corrects, or rewords an earlier
request because it did not work. Use `thanks` for gratitude-only replies. Use
`abandonment` when the user explicitly stops, cancels, or gives up on the
current request.

The free-form `request_summary` and `topics` fields from the broader taxonomy
are intentionally deferred until their SAR/privacy handling is settled; this
marker currently emits only closed enums.

The marker is transport metadata. Never mention it or explain it to the user.
