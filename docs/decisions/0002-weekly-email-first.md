# 0002: Ship a weekly email before any dashboard

- Date: 2026-11-09
- Status: Accepted, to be tested in beta (see hypothesis H5)

## Context

The target user handles AR alongside other work. A dashboard only helps if people remember to open it. An email arrives whether they remember or not.

## Options considered

1. **Dashboard first.** It's flexible and familiar, but it relies on users building a new habit.
2. **Real-time alerts.** They're timely, but noisy, and most analyst output isn't urgent.
3. **Weekly email first,** with a minimal watchlist page for setup.

## Decision

Option 3. It's the fastest way to test whether the content itself is useful, and email opens give a clean engagement measure.

## Consequences

- Engagement is easy to measure through opens and 👍/👎 clicks.
- Exploring past items is limited in v1.
- Revisit if interviews contradict H5, or if beta users ask to see items between emails.
