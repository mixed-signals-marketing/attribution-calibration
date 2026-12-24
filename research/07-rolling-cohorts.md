# Chapter 07 — Rolling Cohorts

Mixed Signals — Attribution, Audited

Advertising expenditure and commercial conversion activity do not necessarily occur within the same reporting period.

The independent evaluation of advertising performance requires the temporal alignment of media expenditure, media interactions, customer classification and commercial product events.

Rolling measurement cohorts establish the foundation for this alignment.

## Contents

- [7.1 — Evergreen campaigns and continuous measurement](#71--evergreen-campaigns-and-continuous-measurement)
- [7.2 — Rolling cohorts and temporal alignment of commercial performance](#72--rolling-cohorts-and-temporal-alignment-of-commercial-performance)
- [7.3 — Customer classification and independent attribution calibration](#73--customer-classification-and-independent-attribution-calibration)
- [7.4 — Limitations of audience suppression](#74--limitations-of-audience-suppression)
- [7.5 — Cohort maturity and conversion reconciliation](#75--cohort-maturity-and-conversion-reconciliation)

## 7.1 — Evergreen campaigns and continuous measurement

Advertising campaigns, particularly evergreen campaigns, continuously generate media exposure and media interactions.

However, customers independently determine when, whether and how they engage with the advertiser's commercial product.

Media expenditure incurred on a particular day may generate commercial conversions across several subsequent days.

Consequently, the reporting period within which media expenditure occurs does not necessarily correspond to the reporting period within which the resulting commercial conversions occur.

Each day's media activity establishes a new measurement cohort, subject to the calibrated attribution windows of the commercial product, product event and media source.

### Illustrative rolling cohort matrix

| Measurement dimension | Configuration |
|---|---|
| Commercial product | Remittance |
| Media source | Paid Search |
| Campaign type | Evergreen |
| Daily media expenditure | $1,000 |
| Upstream event | Registration completed |
| Upstream window | 2 days |
| Downstream event | Send Money Completed |
| Downstream window | 3 days |

| Spend cohort | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Mon | Tue | Wed | Thu |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mon — $1,000 | REG | REG | NCA | NCA | NCA | | | | | | |
| Tue — $1,000 | | REG | REG | NCA | NCA | NCA | | | | | |
| Wed — $1,000 | | | REG | REG | NCA | NCA | NCA | | | | |
| Thu — $1,000 | | | | REG | REG | NCA | NCA | NCA | | | |
| Fri — $1,000 | | | | | REG | REG | NCA | NCA | NCA | | |
| Sat — $1,000 | | | | | | REG | REG | NCA | NCA | NCA | |
| Sun — $1,000 | | | | | | | REG | REG | NCA | NCA | NCA |

REG: Registration. NCA: New customer acquisition.

Illustrative calendar-day distribution. Actual downstream eligibility begins at the individual customer's upstream event completion timestamp. Earlier conversions are possible.

New measurement cohorts are continuously established while preceding measurement cohorts mature.

The weekly or monthly reporting cutoff does not terminate the measurement eligibility periods of these cohorts.

**Media delivery is continuous. Measurement is rolling.**

## 7.2 — Rolling cohorts and temporal alignment of commercial performance

The independent evaluation of customer acquisition efficiency requires the reconciliation of media expenditure with the commercial conversions attributed to that expenditure.

Conventional periodic reporting may aggregate media expenditure and commercial conversions occurring within the same reporting period without establishing whether they originate from the same measurement cohorts.

### Illustrative commercial conversion matrix

Commercial product: Remittance

Commercial conversion: New customer acquisition

Media source: Paid Search

| Spend cohort | Wed | Thu | Fri | Sat | Sun | Mon | Tue | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Mon | 5 | 7 | 8 | — | — | — | — | 20 |
| Tue | — | 6 | 8 | 11 | — | — | — | 25 |
| Wed | — | — | 4 | 7 | 9 | — | — | 20 |
| Thu | — | — | — | 5 | 8 | 12 | — | 25 |
| Fri | — | — | — | — | 7 | 10 | 13 | 30 |
| **Total** | **5** | **13** | **20** | **23** | **24** | **22** | **13** | **120** |

Of the 120 new customer acquisitions attributed to the five originating media expenditure cohorts, only 38 occur within the originating reporting week. The remaining 82 occur subsequently.

Conversely, conversions occurring within the reporting week may originate from media activity in preceding reporting periods.

### Periodic reporting versus cohort-based reporting

Consider the following illustrative weekly report.

| Measurement | Reported value |
|---|---:|
| Weekly media expenditure | $5,000 |
| New customers converting during the week | 100 |
| Reported media CAC | $50.00 |

Further reconciliation establishes that 62 of the 100 conversions originate from preceding measurement cohorts, while 38 originate from the current week's media activity.

| Deconstruction of weekly reporting | New customers |
|---|---:|
| Conversions during the reporting week originating from preceding weeks | 62 |
| Conversions during the reporting week originating from the current week | 38 |
| Total conversions during the reporting week | 100 |
| Conversions beyond the reporting week originating from the current week | 82 |
| Total eventual conversions attributed to the current week's expenditure | 120 |

Upon maturity and reconciliation of the originating measurement cohorts, the commercial performance is evaluated as follows:

| Originating cohort | Media spend | New customers | Media CAC |
|---|---:|---:|---:|
| Monday | $1,000 | 20 | $50.00 |
| Tuesday | $1,000 | 25 | $40.00 |
| Wednesday | $1,000 | 20 | $50.00 |
| Thursday | $1,000 | 25 | $40.00 |
| Friday | $1,000 | 30 | $33.33 |
| **Total** | **$5,000** | **120** | **$41.67** |

| Reporting methodology | Calculation | Media CAC |
|---|---|---:|
| Periodic reporting | Media spend / conversions occurring within the reporting week | $50.00 |
| Reconciled cohort reporting | Media spend / new customers attributed to originating cohorts | $41.67 |

The difference arises from the temporal alignment of media expenditure and commercial conversion activity.

All figures are synthetic. The example assumes that the commercial conversions have been independently reconciled and that the expenditure relates to the acquisition campaign being evaluated.

Periodic reporting remains useful for monitoring expenditure and conversion volumes. However, its suitability for evaluating acquisition efficiency depends on the underlying reporting methodology.

**Media expenditure and its attributed commercial outcomes must be evaluated within the same originating measurement cohort.**

## 7.3 — Customer classification and independent attribution calibration

Temporal alignment alone is insufficient to establish commercial measurement accuracy.

Customer classification must precede attribution, as established in the preceding chapters.

New and existing customers may engage with the same commercial product through the same media source while exhibiting substantially different product event dependencies and conversion latencies.

### Customer-specific product event dependencies

| Measurement dimension | New customer | Existing customer |
|---|---|---|
| Origin | Media interaction | Media interaction |
| Upstream window | 2 days | 2 hours |
| Upstream event | Sign-up completed | Sign-in completed |
| Downstream window from upstream completion | 3 days | 1 hour |
| Downstream event | Send Money Completed | Send Money Completed |
| Commercial outcome | First transaction | Repeat transaction |

All attribution windows are hypothetical. Applicable upstream events depend on the actual commercial journey, including whether an existing authenticated session is available.

The attribution calibration process must independently evaluate the respective upstream and downstream product events associated with each customer classification.

The fundamental unit of attribution calibration remains unchanged.

<div align="center">
<p>Mixed Signals — Fundamental Unit of Attribution Calibration</p>
<h2>Commercial Product</h2>
<h3>×</h3>
<h2>Product Event</h2>
<h3>×</h3>
<h2>Media Source</h2>
<p>Additional analytical dimension</p>
<h3>Customer Classification</h3>
</div>

### Customer-specific conversion latency

The aggregation of new and existing customer conversion activity may conceal the respective temporal characteristics of each customer population.

| Elapsed interval | New customers | Existing customers |
|---|---:|---:|
| Same day | 5% | 65% |
| Day 1 | 15% | 85% |
| Day 2 | 25% | 90% |
| Day 3 | 35% | 92% |
| Day 4 | 45% | 94% |
| Day 5 | 55% | 96% |
| Day 6 | 63% | 98% |
| Day 7 | 70% | 99% |

Synthetic cumulative distributions of eventual conversions among observed converting customers. Not empirical findings.

Once customers are classified, their respective conversion latencies can be independently evaluated and their attribution windows calibrated.

The aggregation of commercially distinct customer populations before attribution calibration may produce measurement configurations that do not adequately represent either population.

**Customer classification should precede not only attribution, but also attribution window calibration.**

### Commercial implications of blended acquisition reporting

Consider the following illustrative matured measurement cohorts containing both new customer acquisitions and existing customer transactions.

| Cohort | Media spend | New customers | Repeat transactions | Total conversions |
|---|---:|---:|---:|---:|
| Monday | $1,000 | 20 | 80 | 100 |
| Tuesday | $1,000 | 25 | 100 | 125 |
| Wednesday | $1,000 | 20 | 130 | 150 |
| Thursday | $1,000 | 25 | 150 | 175 |
| Friday | $1,000 | 30 | 170 | 200 |
| **Total** | **$5,000** | **120** | **630** | **750** |

| Cohort | Blended conversion CPA | Total spend per new customer |
|---|---:|---:|
| Monday | $10.00 | $50.00 |
| Tuesday | $8.00 | $40.00 |
| Wednesday | $6.67 | $50.00 |
| Thursday | $5.71 | $40.00 |
| Friday | $5.00 | $33.33 |
| **Total** | **$6.67** | **$41.67** |

Between Tuesday and Wednesday, the blended conversion CPA improves while expenditure per new customer increases.

The blended metric conceals the deterioration in new customer acquisition efficiency.

Where advertising expenditure supports both new and existing customer transactions, the independent determination of acquisition-specific cost requires a defensible expenditure allocation methodology.

**The acquisition of a new customer and the generation of an existing customer transaction represent distinct commercial outcomes. Their aggregation should not be presented as customer acquisition cost.**

## 7.4 — Limitations of audience suppression

Audience suppression represents an important preventive mechanism within advertising delivery.

Advertisers may utilize customer relationship management platforms, customer data platforms, customer identifiers and permitted device identifiers to reduce media exposure among existing customers within acquisition campaigns.

However, audience suppression is subject to identity resolution, audience coverage, synchronization frequency, privacy requirements and media platform capabilities.

Existing customers may therefore continue to receive advertising intended for new customer acquisition despite the implementation of audience suppression mechanisms.

Furthermore, advertising platforms may influence customer behavior through media exposure but cannot determine when, whether or how individual customers engage with the advertiser's commercial product.

### Complementary measurement controls

| Stage | Control or measurement |
|---|---|
| Before media delivery | Audience suppression — preventive control |
| Media delivery | Exposure to new prospects and residual exposure to existing customers |
| After media delivery | Customer classification |
| Customer-specific measurement | Sign-up calibration for new prospects; sign-in calibration for existing customers |
| Attribution evaluation | Independent attribution eligibility — evaluative control |

Audience suppression and attribution calibration address distinct measurement and delivery problems.

The limitations of audience suppression reinforce the importance of customer classification and independently calibrated attribution windows.

### Illustrative existing customer journey

| Event | Timestamp |
|---|---|
| Paid Search click | Monday, 9:00 AM |
| Sign-in completed | Saturday, 10:00 AM |
| Send Money Completed | Saturday, 10:10 AM |

Under a conventional seven-day click-through attribution window, the commercial conversion may qualify for attribution.

However, consider the independently calibrated event-specific windows:

| Measurement interval | Actual latency | Calibrated window | Eligibility |
|---|---:|---:|---|
| Click → Sign-in | 121 hours | 2 hours | Ineligible |
| Sign-in → Transfer | 10 minutes | 1 hour | Eligible |

Under the proposed event-dependent attribution framework, the originating media interaction fails upstream attribution eligibility and consequently cannot claim the dependent downstream conversion through this journey.

The commercial conversion remains valid. The media attribution claim does not satisfy the proposed eligibility rules.

All windows are hypothetical and subject to empirical validation.

The objective of attribution calibration is not to compensate for audience suppression limitations by arbitrarily restricting attribution eligibility. It is to establish measurement configurations supported by historical statistical relationships and observed customer behavior.

**Audience suppression filters media delivery. Attribution calibration filters attribution eligibility.**

## 7.5 — Cohort maturity and conversion reconciliation

Rolling measurement cohorts may overlap in time.

A customer may interact with the same media source on multiple occasions before completing a commercial product event.

Overlapping measurement eligibility periods must not result in the duplication of commercial conversions across originating measurement cohorts.

### Illustrative overlapping measurement cohorts

| Day | Customer ID | Event |
|---|---|---|
| Monday | C001 | Paid Search click |
| Tuesday | C001 | Paid Search click |
| Wednesday | C001 | Registration completed |
| Thursday | C001 | Send Money Completed |

Subject to individual event timestamps, both media interactions may satisfy the calibrated upstream attribution window.

However, only one registration and one commercial conversion have occurred.

| Measurement | Count |
|---|---:|
| Eligible media interactions | 2 |
| Unique registrations completed | 1 |
| Unique commercial conversions | 1 |

Customer identity, unique product event identifiers, commercial transaction identifiers and calibrated attribution eligibility rules provide the foundation for independent conversion reconciliation.

The existence of multiple eligible media interactions does not establish multiple commercial conversions or independently establish causal contribution.

### Measurement cohort maturity

| Cohort state | Measurement characteristic |
|---|---|
| Open | Applicable attribution eligibility periods remain active |
| Matured | Applicable attribution eligibility periods have expired |
| Reconciled | Available commercial conversion records and attribution claims have been independently evaluated |

A matured measurement cohort is not necessarily a reconciled measurement cohort.

Where media expenditure and commercial outcomes are evaluated across comparable, matured and reconciled measurement cohorts, advertisers can independently monitor the observable commercial performance of their advertising optimization routines.

The objective is not to reverse-engineer proprietary advertising algorithms but to independently evaluate the commercial outcomes generated under their observable measurement configurations.

Unresolved identities, incomplete event records and insufficient measurement evidence must be explicitly acknowledged.

**Media delivery is continuous. Measurement is rolling. Commercial conversions must remain unique.**

---

Customer-centric marketing deserves customer-centric measurement.

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
