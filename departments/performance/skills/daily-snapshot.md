---
kind: skill
department: performance
---
# Skill: daily snapshot

Every morning (UTC):

1. For each publication live in the last 30 days, pull its numbers from the publisher, where the platform provides them, into `metric_snapshots`.
2. For each brand with a funnel source, read yesterday's conversion event count grouped by `utm_source` into `funnel_daily`. Kybernaut: `game_started` in PostHog project 405073.
3. Append one line per brand to the week's logbook: yesterday's total and the top source.
