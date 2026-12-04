# Onboarding Lifecycle Executive Summary

Generated from the master lifecycle dataset with 12760 lifecycle sites and 500 returned sites.

## Headline Metrics

- Re-engagement rate: 3.9%
- Install/conversion rate across filtered lifecycle sites: 68.0%
- Median days to return: 238.5
- Returned after 3, 5, or 7 day follow up cadence: 36/12760

## Strongest Cohorts

- Previous Ad Network = Custom ad placements on the sidebar: 100.0% re-engagement (1/1).
- Previous Ad Network = BlogHer: 33.3% re-engagement (1/3).
- Previous Ad Network = Newor Media: 25.0% re-engagement (1/4).
- Vertical = Pregnancy: 20.0% re-engagement (1/5).
- Macro Cadence = 7 day follow up: 16.4% re-engagement (10/61).
- Previous Ad Network = Mediavine: 15.4% re-engagement (308/2005).
- Onboarding Owner = Antoinette Smith: 15.0% re-engagement (115/768).
- Onboarding Owner = Whitney Harrist: 12.8% re-engagement (97/759).

## Creator Growth

- Assisted: 10.6% re-engagement across 652 creators.
- Not Assisted: 3.6% re-engagement across 12108 creators.

## Rise Creators

- All Rise: 3.6% re-engagement and 60.3% install rate.
- Onboarding Call Offered: 0.0% re-engagement and 0.0% install rate.
- No Onboarding Call Offered: 3.6% re-engagement and 60.3% install rate.
- Salesloft Meeting Detected: 0.0% re-engagement and 0.0% install rate.
- Slack Intervention Detected: 0.0% re-engagement and 0.0% install rate.

## Data Notes

- `master_creator_lifecycle.csv` is the single source of truth for downstream lifecycle analysis.
- The table grain is one row per site from the full Snowflake site-history dataset.
- Returned date is the latest `INSTALL_DATE` after the most recent dropped/cancelled date.
- Cadence filters use `HAS_3_DAY_FOLLOWUP`, `HAS_5_DAY_FOLLOWUP`, and `HAS_7_DAY_FOLLOWUP` from the source dataset.
- Dropped reasons are normalized into the approved dashboard buckets, with unmatched freeform text grouped under `Everything Else`.
- Missing dashboard values are displayed as `N/A`.
