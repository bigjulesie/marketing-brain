# marketing-brain

The memory of the marketing system. Plain markdown, one commit per change.

- `company/` rules for every brand.
- `brands/<slug>/` facts about one brand. Only Jules changes these.
- `brands/<slug>/logbook/` one file per ISO week, appended by the app.
- `brands/<slug>/lessons/` one claim per file. Proposed by the app, active only once Jules confirms.
- `departments/<dept>/skills/` how each department does its job.

The app in `marketing-os` reads this repository through the GitHub API and copies it into the `memory_index` table for search.
