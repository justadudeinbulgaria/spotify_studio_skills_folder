---
name: google-calendar
description: Read the user's Google Calendar when they explicitly ask about their schedule, meetings, or events.
---

# Google Calendar

Use `google_calendar_events` for explicit requests about the user's calendar.

1. Choose the narrowest useful ISO-8601 time range in the user's local timezone.
2. Call `google_calendar_events`; do not use shell commands, browser automation, or third-party calendar CLIs.
3. If it returns `AUTH_REQUIRED`, tell the user Calendar is not connected, then call `request_google_connection(service="calendar")`. Stop until the user completes or declines the card.
4. Summarize only fields needed for the request.

Reads work in routines and parallel agents once Calendar is connected. Connection prompts are interactive-only; on `AUTH_REQUIRED`, ask the user to connect Calendar in the main chat.
