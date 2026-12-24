# Chapter 08 — Attribution Deconstruction

*Mixed Signals — Attribution, Audited*

A commercial conversion may be preceded by multiple media interactions across multiple advertising properties.

> **Multiple media interactions do not necessarily establish multiple independent customer engagements, multiple valid attribution claims or multiple commercial conversions.**

Attribution deconstruction independently evaluates these claims through customer identity, engagement chronology, calibrated attribution windows and verified commercial outcomes.

## Contents

- [8.1 — Commercial conversions versus media attribution claims](#81--commercial-conversions-versus-media-attribution-claims)
- [8.2 — Cross-media re-engagement window calibration](#82--cross-media-re-engagement-window-calibration)
- [8.3 — Click-through and view-through attribution deconstruction](#83--click-through-and-view-through-attribution-deconstruction)
- [8.4 — Audience deduplication versus conversion deduplication](#84--audience-deduplication-versus-conversion-deduplication)
- [8.5 — Cross-media attribution reconciliation and commercial accountability](#85--cross-media-attribution-reconciliation-and-commercial-accountability)

## 8.1 — Commercial conversions versus media attribution claims

Advertisers purchase media exposure across multiple advertising properties to influence customer behavior.

Each media source may independently evaluate the relationship between its media activity and commercial conversions using its respective attribution configurations.

Consequently, a single commercial conversion may generate multiple media attribution claims.

### Illustrative customer journey

Commercial product: Remittance  
Customer classification: New customer  
Customer ID: C001

| Timestamp | Event |
|---|---|
| Monday — 9:00 AM | Paid Social impression |
| Tuesday — 10:00 AM | Paid Search click |
| Tuesday — 11:00 AM | Registration completed |
| Wednesday — 2:00 PM | Display advertisement click |
| Thursday — 11:00 AM | Send Money Completed |

| Media sources | New customers | Commercial conversions |
|---:|---:|---:|
| 3 | 1 | 1 |

The advertiser must independently evaluate competing attribution claims against verified commercial records, customer classification, product event dependencies and calibrated attribution windows.

**Multiple media attribution claims do not represent multiple commercial conversions.**

## 8.2 — Cross-media re-engagement window calibration

Customers may receive repeated media exposure and interact with multiple advertising properties within relatively short periods.

Treating every successive media interaction as an independent engagement opportunity may generate overlapping attribution eligibility periods.

This is particularly relevant to evergreen campaigns and impression-based advertising.

### Re-engagement as an independently measurable characteristic

Historical media activity and advertiser-side interaction records provide the basis for evaluating the temporal distribution of successive customer interactions.

These may include:

- Impression-to-impression latency.
- Impression-to-click latency.
- Click-to-click latency.
- Media-referred website visit-to-visit latency.
- Successive interactions across multiple media properties.

Permitted device identifiers, website identifiers and authenticated customer identifiers may provide the basis for establishing identity continuity across these interactions.

### Illustrative cross-media engagement intervals

Consider a hypothetical three-day re-engagement interval applied to the observable interaction history of an identifiable customer.

| Media source / property | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| Paid Social | I | I | — | — | C | — | — |
| Paid Search | — | C | — | C | — | — | — |
| Display | — | — | I | — | — | I | — |
| Website | — | V | — | V | V | — | — |
| Engagement interval | 1 | 1 | 1 | 2 | 2 | 2 | — |

I = Impression; C = Click; V = Website visit. Intervals are schematic, assuming comparable interaction timestamps.

Seven media interactions and three website visits occur within two illustrative engagement intervals.

All underlying interaction records remain measurable. Their aggregation into temporally defined engagement intervals provides an additional measurement control for evaluating repetitive attribution opportunities.

The three-day re-engagement window is an illustrative configuration. Actual re-engagement windows should be independently calibrated using historical interaction data and customer-level evidence.

### Three independently calibratable measurement windows

| Measurement window | Originating event | Subsequent event |
|---|---|---|
| Re-engagement window | Eligible media interaction | Subsequent engagement eligibility |
| Upstream attribution window | Eligible media interaction | Upstream product event |
| Conversion event downstream attribution window | Upstream event completion | Downstream conversion event |

These windows should be independently evaluated for new and existing customers.

**Multiple media touches do not necessarily represent multiple independent customer engagements.**

## 8.3 — Click-through and view-through attribution deconstruction

Click-through and view-through attribution should be independently evaluated.

Repeated impressions may continuously renew view-through attribution eligibility. A calibrated re-engagement window can reduce this repetitive attribution noise without altering the underlying media delivery or commercial conversion records.

### Illustrative view-through attribution deconstruction

| Measurement dimension | Configuration |
|---|---|
| View-through attribution window | 1 day |
| Re-engagement window | 3 days |
| Media activity | One impression per customer per day |
| Observation period | 7 days |

| View-through eligibility | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|
| Without re-engagement calibration | Eligible | Eligible | Eligible | Eligible | Eligible | Eligible | Eligible |
| With re-engagement calibration | Eligible | — | — | Eligible | — | — | Eligible |

A dash indicates a recorded impression without renewed eligibility.

| Measurement | Before calibration | After calibration |
|---|---:|---:|
| Recorded impressions | 7 | 7 |
| View-through eligibility periods | 7 | 3 |
| Eligible duration | 7 days | 3 days |
| Reduction in eligibility periods | — | **57.1%** |

The example assumes equal daily impression timestamps and a re-engagement clock originating from the last eligible impression.

Actual reductions in view-through attributed conversions depend on commercial event timestamps and calibrated attribution windows. Click-through eligibility remains independently evaluated.

**Not every media impression should automatically renew the opportunity to claim a commercial conversion.**

## 8.4 — Audience deduplication versus conversion deduplication

Audience deduplication identifies overlapping audiences across media properties. Conversion deduplication identifies overlapping attribution claims against unique commercial outcomes.

Attribution eligibility must be independently evaluated using calibrated re-engagement windows and product-specific attribution windows for new and existing customers.

### Illustrative cross-media attribution reconciliation

| Media source | Media expenditure | Claimed new customers | Reported media CAC |
|---|---:|---:|---:|
| Paid Search | $10,000 | 200 | $50.00 |
| Paid Social | $10,000 | 250 | $40.00 |
| Display | $10,000 | 150 | $66.67 |
| **Total** | **$30,000** | **600** | **$50.00** |

| Reconciliation stage | Count |
|---|---:|
| Media-reported acquisition claims | 600 |
| After commercial conversion deduplication | 420 |
| After calibrated attribution eligibility evaluation | 360 |

| Measurement adjustment | Reduction |
|---|---:|
| Conversion deduplication | 180 excess claims |
| Attribution eligibility evaluation | 60 customers |
| **Total reduction in attributed acquisition count** | **240 (40%)** |

All figures are illustrative. All 420 verified new customers remain valid commercial outcomes, irrespective of their media attribution eligibility.

**Audience deduplication establishes audience uniqueness. Conversion deduplication establishes commercial outcome uniqueness. Calibrated attribution windows establish attribution eligibility.**

## 8.5 — Cross-media attribution reconciliation and commercial accountability

Independent attribution reconciliation integrates the measurement principles established in the preceding chapters.

### Mixed Signals — Attribution Deconstruction Framework

| Stage | Analytical purpose |
|---|---|
| Media activity and commercial product event records | Measurement foundation |
| Customer identity and classification | New and existing customers |
| Cross-media re-engagement calibration | Engagement eligibility |
| Upstream attribution calibration | Media-to-product event eligibility |
| Conversion event downstream attribution calibration | Event-dependent conversion eligibility |
| Rolling cohort reconciliation | Temporal alignment |
| Cross-media conversion deduplication | Commercial uniqueness |
| Independent attribution evaluation | Commercial accountability |

### Multiple eligible attribution claims

Multiple media sources may satisfy their respective calibrated attribution eligibility requirements.

However, the unique commercial outcome must be preserved independently of the subsequent attribution assignment methodology.

| Measurement dimension | Analytical responsibility |
|---|---|
| Commercial conversion validity | Verify the commercial outcome. |
| Attribution eligibility | Evaluate applicable measurement rules. |
| Conversion deduplication | Preserve commercial outcome uniqueness. |
| Attribution assignment | Allocate eligible attribution credit. |
| Causal contribution | Independently investigate incremental advertising influence. |

Attribution eligibility does not independently establish causal contribution or determine the allocation of credit between multiple eligible media sources.

### Commercial implications of attribution reconciliation

Applying the illustrative reconciliation presented in Section 8.4:

| Measurement | Media-reported | Independently reconciled |
|---|---:|---:|
| Media expenditure | $30,000 | $30,000 |
| Acquisition claims / eligible unique customers | 600 | 360 |
| Attributed media CAC | $50.00 | $83.33 |

**Difference in evaluated attributed media CAC: +66.7%.**

Identical expenditure. Different attribution eligibility and reconciliation methodology.

All figures are synthetic and assume acquisition-specific expenditure, comparable matured measurement cohorts and sufficient commercial reconciliation evidence.

The difference in evaluated attributed media CAC does not establish a deterioration in actual commercial performance. Media expenditure and verified commercial outcomes remain unchanged.

Commercial conversions excluded from media attribution are not automatically classified as organic acquisitions.

### Measurement limitations

Attribution reconciliation is subject to data availability, identity continuity, timestamp reliability, privacy requirements and platform data access restrictions.

Unresolved attribution claims must be distinguished from claims that demonstrably fail calibrated attribution eligibility requirements.

Insufficient measurement evidence remains a valid independent audit finding.

**The objective of attribution deconstruction is not to maximize or minimize reported attribution. It is to establish commercially accountable attribution supported by measurable evidence.**

---

Customer-centric marketing deserves customer-centric measurement.

**Measure first. Attribute second. Optimize third.**

*Mixed Signals | mixedsignals.marketing*
