# Proposal Form Examples

Concrete examples for the first-run proposal (step 4). Adapt to the actual user data.

## Podcast-heavy listener

User follows Hard Fork, The Daily, Huberman Lab, Pivot, Lenny's Podcast, and 4 others. Listens to jazz (Nubya Garcia, Ezra Collective). Asked for Arsenal scores and Bitcoin price.

```
show_form(type="multi-select", ctaLabel="Looks good", selectedIds=["podcast_episodes", "new_releases", "news", "weather", "arsenal", "bitcoin"], options=[
  { id: "podcast_episodes", text: "What's new in your shows", subtitle: "Latest from Hard Fork, The Daily, Huberman Lab, Pivot, and 5 more" },
  { id: "new_releases", text: "New releases and discoveries", subtitle: "Nubya Garcia, Ezra Collective, Nala Sinephro" },
  { id: "news", text: "News filtered to your interests", subtitle: "Tech, health, music industry" },
  { id: "weather", text: "Weather", subtitle: "Stockholm" },
  { id: "arsenal", text: "Arsenal results", subtitle: "Latest scores and upcoming fixtures" },
  { id: "bitcoin", text: "Bitcoin price", subtitle: "Daily price check" }
])
```

## Music-heavy listener

User follows 40+ artists, heavy on electronic and ambient. No podcast follows. No custom topics. Has a "gym" playlist.

```
show_form(type="multi-select", ctaLabel="Looks good", selectedIds=["new_releases", "music_news", "listening_recap", "weather"], options=[
  { id: "new_releases", text: "New releases and discoveries", subtitle: "Aphex Twin, Boards of Canada, Floating Points, and 12 others" },
  { id: "music_news", text: "Music news", subtitle: "Tours, festivals, and announcements from artists you follow" },
  { id: "listening_recap", text: "What you've been playing", subtitle: "Your listening patterns and deep cuts" },
  { id: "weather", text: "Weather", subtitle: "London" }
])
```

## Cold start

Sparse profile, <10 days of data. User asked for "something about running".

```
show_form(type="multi-select", ctaLabel="Looks good", selectedIds=["news", "weather", "running"], options=[
  { id: "news", text: "News", subtitle: "Headlines filtered to your interests" },
  { id: "weather", text: "Weather and what to expect outside", subtitle: "Based on your profile location" },
  { id: "running", text: "Running", subtitle: "Training tips, race news, gear updates" }
])
```
