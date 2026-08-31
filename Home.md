# conda-forge-dashboard

Personal conda-forge feedstock dashboard for current ownership, platform coverage, recipe format, and maintenance follow-ups.

## Current Status

Current row counts and grouped feedstock status live in the overview at the top of [Feedstock Inventory](Feedstock-Inventory). Keep that overview as the only totals table so counts do not drift across pages.

## Pages

| Page | Purpose |
| --- | --- |
| [Feedstock Inventory](Feedstock-Inventory) | Canonical table of tracked feedstocks, status badges, recipe state, and platform coverage. |
| [Maintenance Notes](Maintenance-Notes) | Evidence-backed decisions, merged PR context, intentional platform limits, and follow-ups. |
| [Dashboard Conventions](Dashboard-Conventions) | Status definitions, platform tokens, recipe states, and update rules for keeping the dashboard consistent. |

## Operating Principles

- Keep `Home` small: it is the index and summary, not the data store.
- Keep high-volume rows in [Feedstock Inventory](Feedstock-Inventory).
- Keep explanatory history in [Maintenance Notes](Maintenance-Notes) only when it affects a current row, follow-up, or decision.
- Use [Dashboard Conventions](Dashboard-Conventions) as the source of truth for status labels, platform tokens, and update workflow.

## External Links

- [Repository](https://github.com/jeongseok-meta/conda-forge-dashboard)
- [conda-forge feedstocks](https://github.com/conda-forge)
- [Anaconda conda-forge channel](https://anaconda.org/conda-forge)
