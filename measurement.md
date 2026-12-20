# Customer Advocacy Measurement Framework

[Back to the playbook](README.md) · [Reusable templates](templates.md)

The purpose of measurement is to improve the program and understand how customer evidence contributes to business outcomes, not simply to maximize requests to customers. Define metrics with Sales Operations / RevOps before launch. The examples below are fictional and do not represent any company's performance.

## 1. Four dimensions of program health

| Dimension | Example measures | Why it matters |
| --- | --- | --- |
| Supply and execution | Eligible champions, new opt-ins, stories published, speaker placements, review invitations, reference requests completed, median approval time | Is there a consistent and diverse pipeline of customer evidence? |
| Advocate experience | Participation by preference, declines, opt-outs, repeat request frequency, time since last ask, qualitative feedback | Are relationships healthy and requests respectful? |
| Reach and use | Unique case study users, video engagement, asset shares, sales usage, reference fulfillment, proof gaps covered | Is evidence reaching the people who need it? |
| Business outcomes | Influenced open pipeline, influenced closed-won recurring revenue, win rate, sales cycle, renewal and expansion outcomes | How does advocacy engagement relate to the business's goals? |

## 2. Establish the data model

Assign stable IDs to advocates, accounts, opportunities, assets, campaigns and events. Log dated touchpoints with a contact or account ID, asset ID, activity type, channel, permission status and relevant opportunity when known. Separate customer consent/relationship records from reporting data and restrict access to personal information. Record anonymous website activity separately unless it can be connected lawfully and reliably to an account.

Agree on a lookback window and what counts as a qualifying touch. Examples: a verified story share on a sales opportunity, confirmed customer reference call, live customer speaker webinar attendance, or opted-in prospect engagement. A page view from an unknown visitor does not prove a specific deal was influenced.

Use a documented mapping rule for touches and opportunities. A touch may be associated with an opportunity only if it happened in a relevant period before the decision. For accounts with multiple opportunities, prefer direct opportunity association and define fallback rules. Deduplicate opportunities within each report, even when several assets or touchpoints contributed.

## 3. Metric definitions and interpretation

| Metric | Definition |
| --- | --- |
| Active advocates | Unique opted-in advocates who participated in at least one approved activity within a defined period; track the wider eligible pool separately. |
| Story throughput | Number of distinct approved full stories published during the period; count derivatives separately. |
| Approval cycle time | Median calendar days from first complete draft shared to final approval, excluding currently unapproved stories. Track backlog separately. |
| Reference fulfillment rate | Completed reference requests divided by eligible requests in a defined request cohort; distinguish pending and withdrawn requests. |
| Proof coverage | Priority evidence gaps served by at least one relevant, current, approved asset divided by total priority gaps. |
| Request burden | Number of advocacy requests per advocate in a rolling period, including declined requests; monitor the distribution, not just the average. |
| Influenced open pipeline | Sum of deduplicated open opportunity values with a qualifying touch before the reporting cutoff. Not booked revenue. |
| Influenced closed-won ARR | Sum of deduplicated annual recurring revenue for signed opportunities with a qualifying pre-close touch. Not necessarily causal or incremental revenue. |
| Opportunity win rate | Closed-won opportunities divided by all closed opportunities (won plus lost); exclude open opportunities and disclose counts. |
| Sales cycle | Median days from opportunity creation to close, with cohort and closed-won versus all-closed scope specified. |
| Renewal rate | Renewed contracts divided by eligible renewal decisions in the cohort; identify open, overdue and not-yet-due renewals separately. |
| Expansion | Report closed expansion value and count separately from new business; use the same timing and association rules. |

### Influence is not the same as attribution

An asset may have contributed to a deal alongside many other touchpoints. Use "influenced" for qualifying associations. Reserve "attributable" or "incremental" for a defensible causal methodology (for example, controlled testing or explicitly defined attribution models, with limitations). Do not sum asset-level influenced revenue if one opportunity appears under multiple assets.

Break out opportunities opened before versus on or after the first qualifying touch. An opportunity opened after engagement is a useful timing signal, not proof advocacy caused its creation. Keep opportunity creation, touch and close dates distinct, and define the reporting cutoff.

### Comparing cohorts

Compare opportunities with a qualifying touch to otherwise comparable opportunities without one. Where possible, match by segment, opportunity stage at engagement, ACV, region, acquisition source and timing. Use the same eligibility window, decision cutoff, and metrics across cohorts. Include denominator counts and note selection bias; engaged prospects may already be more likely to buy. Never claim that advocacy alone caused the difference.

## 4. Worked example (fictional data)

Assume a 90-day reporting window with a defined qualifying-touch rule and a snapshot of 18 distinct opportunities with advocacy engagement. All values below are illustrative recurring revenue amounts.

| Status | Opps | ARR value |
| --- | ---: | ---: |
| Closed won | 6 | $180,000 |
| Closed lost | 4 | Not reported |
| Open | 8 | $240,000 |

- Closed-won influenced ARR: $180,000, not $420,000.
- Open influenced pipeline: $240,000 (not guaranteed revenue).
- Closed opportunity win rate: 6 / (6 + 4) = 60% (10 closed opportunities).
- If three signed opportunities worth $80,000 were created after their first qualifying touch, report $80,000 as the post-touch-created closed-won subset of the $180,000, not additional revenue.
- If two published assets were associated with the same $40,000 opportunity, both may be connected at the asset level, but the opportunity contributes only once to the program total.

Suppose a matched non-engaged comparison cohort had 8 won and 12 lost closed opportunities: 40% win rate (20 closed opportunities). Report the observed 20-percentage-point difference with counts and selection limitations. Do not call it a proven 20-point lift without a causal design.

## 5. Monthly operating scorecard

| Measure | Prior period | Current period | Target / benchmark | Interpretation / next action |
| --- | --- | --- | --- | --- |
| Eligible and opted-in advocates | | | | |
| Advocacy participation / request burden | | | | |
| Full stories published / derivatives | | | | |
| Approval cycle and backlog | | | | |
| Speaker opportunities / references completed | | | | |
| Review activity and themes | | | | |
| Priority proof coverage and asset use | | | | |
| Influenced new-business ARR | | | | |
| Influenced open new-business pipeline | | | | |
| Closed-opportunity win rate and cycle time | | | | |
| Renewal / expansion by eligible cohort | | | | |

Keep the report transparent: scope, date range, data sources, definitions, deduplication, denominators, missing information and limitations. Share only aggregated, authorized results with external audiences.

## 6. Review cadence

- **Weekly:** Review champion pipeline, upcoming asks, approvals, and production blockers with relevant account owners.
- **Monthly:** Review the scorecard, asset use, customer feedback, and advocate burden. Decide which bottleneck to fix rather than indiscriminately increasing output.
- **Quarterly:** Revisit evidence gaps with Sales, CS, and Product Marketing. Review attribution assumptions with RevOps, refreshed or retired assets, and the customer value of participation. Set priorities and a sustainable capacity for the next quarter.
- **Continuously:** Respect permissions, opt-outs, changed preferences, stale claims, and information governance. Close the loop with advocates and recognize their contributions.
