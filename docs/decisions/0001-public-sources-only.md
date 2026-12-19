# 0001: Use public sources only

- Date: 2026-11-09
- Status: Accepted

## Context

The most valuable analyst content is paid research from the big firms. It is licensed to subscribers, and firms have rules about how it can be quoted and redistributed. Social platforms such as LinkedIn and X also forbid scraping in their terms.

## Options considered

1. **Include paid research.** It has the highest value, but it would break licensing terms and couldn't be open-sourced.
2. **Scrape social platforms.** Analysts post a lot there, but it breaks the platforms' terms and the scrapers break often.
3. **Public sources only:** analyst blogs, firm newsrooms, press releases, public podcast and event listings. It's lower coverage, but legitimate, stable and shareable.

## Decision

Option 3. A tool for AR professionals has to respect analyst firms' terms, because its users' working relationships with those firms depend on it.

## Consequences

- Coverage may be too thin. The PRD lists this as the top risk, and coverage gets tested against real watchlists before the email is built.
- The project can be fully open-source.
- Revisit if the beta shows public sources aren't enough. An option then would be letting users forward content they're licensed to read.
