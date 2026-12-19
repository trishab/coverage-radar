# PRD: Coverage Radar v1

_Draft. Sections marked **after discovery** get finished in week 2._

## Summary

A weekly email that summarizes what the analysts on a user's watchlist said publicly, links every item to its source, and suggests whom to brief next with a stated reason.

## Problem

See the [problem brief](problem-brief.md).

## Users

**Primary:** an AR manager or product marketer at a mid-size B2B software company. **After discovery:** confirm, and note any secondary readers such as managers or sales.

## User stories

1. As an AR manager, I add the analysts, firms and topics I care about, so the tool knows what to watch.
2. As an AR manager, I get one email a week with what my analysts said publicly, so I can keep up in minutes.
3. As an AR manager, I see a short summary of each item and a link to the original, so I can trust it and dig in when I need to.
4. As an AR manager, I see a short list of analysts to brief next, with the reason for each, so my choice is based on what they're working on.
5. As an AR manager, I mark items as useful or not, so the email gets better.

**After discovery:** reorder by what interviewees cared about most, and cut anything nobody asked for.

## Scope

**In v1:**

- Watchlist of analysts and firms, plus up to 5 topics
- 10–20 public feed sources (analyst blogs, firm newsrooms, press releases)
- AI tagging by analyst, topic and vendors mentioned
- AI summary for each item, always with a source link
- Weekly email
- "Brief next" list with a plain-language reason for each pick
- 👍/👎 on each item

**Not in v1, on purpose:**

| Left out | Why |
|---|---|
| Paywalled research | Licensing; see [decision 0001](decisions/0001-public-sources-only.md) |
| LinkedIn and X scraping | Their terms forbid it |
| Teams and permissions | Not needed to test whether the core is useful |
| Billing | Not needed until there's evidence people would pay |
| Real-time alerts | Weekly is the hypothesis; revisit if the beta disagrees |

## Requirements

| Area | Requirement |
|---|---|
| Accuracy | Every summary links to its source. Users can flag a wrong summary. |
| Freshness | Sources are checked daily; the email covers the past 7 days. |
| Ranking | Each "brief next" pick shows why it was chosen. No unexplained scores. |
| Privacy | Store only the user's email and watchlist. |
| Cost | Track AI cost per email sent. Target under $0.25. |

## Success metrics

See [metrics](metrics.md).

## Risks

| Risk | Mitigation |
|---|---|
| Public sources are too thin to be useful | Test source coverage against interviewees' real watchlists before building the email |
| AI summaries get facts wrong | Source link on every item, a flag button, and a guardrail metric |
| People distrust an automated "brief next" pick | Always show the reason; measure whether they act on it |
| Beta users drift off after week one | Recruit from interviewees who described the pain clearly |

## Open questions

**After discovery:** fill in from the [synthesis](discovery/synthesis.md).
