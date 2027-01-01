---
name: cm-renewal-forecaster
description: Forecasts renewal outcomes across the portfolio by combining health data, engagement signals, usage trends, and historical patterns into probability-weighted projections. Produces renewal pipeline reports for CS leadership, CRO, and CFO audiences. Use when asked to forecast renewals, predict churn probability, build a retention forecast, assess portfolio renewal risk, project NRR, or when leadership needs forward-looking retention data. Also triggers for questions about renewal probability, churn forecasting, NRR projection, retention pipeline, or revenue risk assessment.
license: MIT
metadata:
  author: Stephen Rogan
  version: "1.0.0"
  pillar: commercial-motion
  category: commercial-ops
---

# Renewal Forecaster

Produces probability-weighted renewal forecasts by combining health signals, usage data, engagement patterns, and historical outcomes. Part of the Commercial Motion pillar.

This is an **analytical and reporting** skill. It produces forecasts and projections. It does not make retention decisions or set strategy -- those are human calls informed by the forecast.

## When to Run

- **Scheduled**: Weekly forecast refresh for all accounts renewing in next 180 days
- **On-demand**: When leadership requests a forecast update
- **Triggered**: When a significant risk or health signal changes on an account within the renewal window

## Core Execution Logic

### Step 1: Identify Renewal Cohort

Pull all accounts with renewal dates in the next 180 days. For each, assemble:
- Current health score and trend (from bi-health-score)
- Risk signal count and severity (from bi-risk-detector)
- Usage trend classification (from bi-usage-monitor)
- Engagement pattern (from ra-engagement-tracker)
- Renewal risk classification (from lo-renewal-manager: On Track / Watch / At Risk / Critical)
- Expansion signals (from bi-expansion-detector -- renewals with expansion opportunity are a different conversation)
- Contract details (ARR, term, auto-renewal clause, notice date)

**Decision date** = the notice date (the last day the customer can give notice) if the contract has one and it has not passed, otherwise the renewal date. Use the renewal date to choose which accounts are in the forecast. Use the decision date for every time limit below.

### Step 2: Assign Renewal Probability

**Default probability model** (use until historical calibration data is available):

| Risk Classification | Base Probability | Positive Adjustments | Negative Adjustments |
|--------------------|-----------------|---------------------|---------------------|
| On Track | 95% | +2% if health >85 and stable for 90+ days | -5% if any single risk signal present; -10% if engagement declining |
| Watch | 75% | +10% if active save play showing health improvement | -10% per additional risk signal; -5% if usage declining; -15% if competitive signal |
| At Risk | 45% | +15% if executive engaged and customer responding to intervention | -10% if competitive signal; -15% if champion departed; -10% if decision date <60 days away with no progress |
| Critical | 15% | +20% if customer explicitly willing to negotiate (not silent) | -10% if decision date <30 days away; -15% if customer stated intent to leave |

**Probability bounds**: Floor at 5% (even "certain" churns occasionally reverse). Cap at 98% (even "certain" renewals occasionally surprise).

**Calibration**: After 12 months of data, replace the default model with historically-calibrated probabilities. See `references/probability-calibration.md`.

### Step 3: Compute Portfolio Forecast

Aggregate individual account probabilities into portfolio-level projections:

| Metric | Computation |
|--------|------------|
| Expected retained ARR | Sum of (account ARR * renewal probability) for all renewing accounts |
| Expected churn ARR | Sum of (account ARR * (1 - renewal probability)) |
| Expected expansion ARR | Sum of (expansion opportunity value * expansion probability) for accounts with both renewal and expansion |
| Forecast retention of renewing ARR | (Expected retained ARR + Expected expansion ARR) / Total renewing ARR |
| Optimistic scenario | For each account, use the higher of its computed probability and its class value: Watch 90%, At Risk 60%, Critical 25%. On Track stays as computed |
| Pessimistic scenario | For each account, use the lower of its computed probability and its class value: Watch 60%, At Risk 30%, Critical 5%. On Track stays as computed |
| Most likely scenario | Use the computed probabilities as-is |

**The scenarios are fixed assumptions, not a statistical range.** Do not give them a confidence level. Keep expected expansion the same in all three. Taking the higher or lower value account by account keeps the scenarios in order, so check that pessimistic <= most likely <= optimistic before you report. Neither scenario tests the loss of an On Track account.

**Check the total.** The retained ARR you report must equal the sum of ARR * probability across the accounts. When you show a probability for a class, weight it by ARR so a reader can multiply it back to the total.

**This is not company NRR.** It covers only the customers renewing in the period. Company NRR covers the whole customer base. The two can differ widely, so never put them side by side or compare them without saying this. To project company NRR, use the starting ARR of every customer as the base.

### Step 4: Identify Actionable Accounts

Flag accounts where intervention could meaningfully change the forecast:

| Category | Criteria | Why Actionable |
|----------|----------|---------------|
| Saveable At Risk | At Risk, decision date >60 days away, no competitive signal, root cause is addressable | Enough time and a path to resolution exists |
| At Risk, little time | At Risk, decision date 60 days away or less | The customer decides soon. CSM and manager agree the plan this week |
| Critical but engaged | Critical, customer is still communicating and willing to discuss | Window is closing but customer has not fully disengaged |
| Watch trending down | Watch, health declining for 2+ consecutive periods | Currently probable renewal, but trajectory suggests it may become At Risk without intervention |
| Expansion at renewal | On Track with active expansion signal and decision date in next 90 days | Opportunity to convert a renewal into a growth event |

### Step 5: Generate Forecast Report

The figures below are invented. They reconcile: 2,100,000 * 0.94 + 680,000 * 0.72 + 340,000 * 0.41 + 80,000 * 0.13 = 2,613,400 retained. Adding 180,000 of expected expansion and dividing by 3,200,000 gives 0.873. In this example no account's own probability falls outside its class values, so each scenario uses the class value for every Watch, At Risk and Critical account.

```json
{
  "forecast_date": "2026-03-10",
  "horizon": "next_180_days",
  "portfolio": {
    "renewing_accounts": 42,
    "renewing_arr": 3200000
  },
  "forecast": {
    "most_likely": {
      "retained_arr": 2613400,
      "churn_arr": 586600,
      "expansion_arr": 180000,
      "renewing_arr_retention": 0.873
    },
    "optimistic": { "retained_arr": 2810000, "renewing_arr_retention": 0.934 },
    "pessimistic": { "retained_arr": 2488000, "renewing_arr_retention": 0.834 }
  },
  "by_classification": {
    "on_track": { "count": 28, "arr": 2100000, "arr_weighted_probability": 0.94 },
    "watch": { "count": 8, "arr": 680000, "arr_weighted_probability": 0.72 },
    "at_risk": { "count": 4, "arr": 340000, "arr_weighted_probability": 0.41 },
    "critical": { "count": 2, "arr": 80000, "arr_weighted_probability": 0.13 }
  },
  "actionable_accounts": [
    {
      "account": "Acme Corp",
      "arr": 85000,
      "renewal_date": "2026-05-15",
      "notice_date": null,
      "days_to_decision": 66,
      "classification": "at_risk",
      "probability": 0.30,
      "category": "saveable_at_risk",
      "top_risk": "Champion departed February, usage declining since",
      "intervention_opportunity": "New VP Engineering hired last week -- window to establish relationship before renewal window",
      "csm": "Jane Doe"
    }
  ],
  "period_over_period": {
    "renewing_arr_retention_change_vs_last_week": -0.003,
    "accounts_worsened": 2,
    "accounts_improved": 1,
    "new_at_risk": 1
  }
}
```

## Handoff to Human

| Decision Point | Context Provided | What the Human Decides |
|---------------|-----------------|----------------------|
| Forecast review | Full forecast with scenarios and actionable accounts | Whether the probabilities match their qualitative intelligence. CSM managers override individual account probabilities based on relationship context |
| Resource allocation | Actionable accounts ranked by save potential and ARR | Which accounts to invest save effort in, given limited CSM capacity |
| Executive communication | Forecast with three scenarios and the assumptions behind them | How to present the forecast to the CRO/CFO -- which scenario to emphasise, what narrative to frame around the numbers |
| Expansion timing | Accounts with both renewal and expansion signals | Whether to pursue expansion at renewal (efficient) or separate the conversations (less risky) |

## Confidence and Limitations

- **High confidence** for timeline tracking and milestone computation -- deterministic calendar logic
- **Medium confidence** for probability estimation using the default model -- health and signal data are strong predictive inputs, but the model has not been calibrated against your specific portfolio's churn patterns until you have 12 months of data
- **Medium confidence** for portfolio aggregation -- individual account probabilities may be off, but errors tend to cancel out at the portfolio level (some pessimistic, some optimistic). The aggregate forecast is more reliable than any individual account prediction
- **Low confidence** for accounts with limited data history (<6 months) or accounts where the risk is purely relationship-based with no data signal
- Probability estimates should be treated as directional, not precise. "75% renewal probability" means "more likely than not with moderate risk," not a guarantee
- The forecast does not account for portfolio-level events (pricing changes, product launches, market shifts) that may move multiple renewals simultaneously. The human must factor these in
- The optimistic and pessimistic scenarios are fixed assumptions. They are not a confidence interval, and they are not the best and worst case. A true worst case (major product failure, market crash) is outside the model

## Dependencies

**Required:**
- lo-renewal-manager (renewal classifications, timeline data)
- bi-health-score (health data for probability computation)
- CRM API (contract data, ARR, renewal dates)

**Strongly recommended:**
- bi-risk-detector (risk signal count and severity)
- bi-usage-monitor (usage trend for trajectory assessment)
- bi-expansion-detector (expansion signals for combined renewal-expansion opportunities)
- ra-engagement-tracker (engagement pattern for probability adjustment)

**Downstream consumers:**
- CS leadership (weekly forecast review)
- CRO/CFO (monthly/quarterly revenue planning)
- Board reporting (quarterly forecast retention of renewing ARR, labelled as such)
- ic-cross-func-prep (pipeline review materials)

## References

- `references/probability-calibration.md` -- Historical calibration methodology, minimum data requirements, and model validation process
