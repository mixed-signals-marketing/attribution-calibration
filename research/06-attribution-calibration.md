# Chapter 06 — Attribution Calibration

Mixed Signals — Attribution, Audited

Attribution windows should be established through the independent evaluation of historical media activity and commercial product events rather than exclusively through predetermined measurement configurations.

The objective of attribution calibration is to establish empirically defensible measurement windows for each commercial product, product event and media source.

## Contents

- [6.1 — Historical measurement data](#61--historical-measurement-data)
- [6.2 — Statistical estimation of attribution windows](#62--statistical-estimation-of-attribution-windows)
- [6.3 — Customer-level empirical validation](#63--customer-level-empirical-validation)
- [6.4 — The attribution calibration matrix](#64--the-attribution-calibration-matrix)

## 6.1 — Historical measurement data

Attribution calibration begins with historical measurement data available within the advertiser's existing measurement ecosystem.

The fundamental unit of attribution calibration remains:

<div align="center">
<p>Mixed Signals — Fundamental Unit of Attribution Calibration</p>
<h2>Commercial Product</h2>
<h3>×</h3>
<h2>Product Event</h2>
<h3>×</h3>
<h2>Media Source</h2>
</div>

For each unit of calibration, historical media activity and corresponding product event activity are independently evaluated.

The principal measurement inputs include:

| Measurement input | Measurement purpose |
|---|---|
| Daily media impressions | Media exposure |
| Daily media clicks | Media interaction |
| Daily attributed product events | Historical attribution activity |
| Actual commercial product events | Commercial outcome validation |
| Customer identifiers | Customer continuity |
| Event timestamps | Temporal continuity |
| Upstream attribution records | Attribution continuity |

Impression and click data represent distinct forms of media activity and should be evaluated independently wherever the necessary data is available.

### Illustrative historical measurement data

Commercial product: Remittance

Product event: Registration completed

Media source: Paid Search

| Day | Impressions | Clicks | Attributed registrations |
|---|---:|---:|---:|
| 1 | 120,000 | 1,200 | 82 |
| 2 | 135,000 | 1,450 | 95 |
| 3 | 115,000 | 1,100 | 120 |
| 4 | 160,000 | 1,800 | 145 |
| 5 | 130,000 | 1,350 | 110 |

The data presented is synthetic and intended solely to illustrate the measurement inputs.

Daily aggregation provides the basis for statistical estimation. Individual customer event records provide the basis for subsequent empirical validation.

**The availability of historical measurement data creates an opportunity to independently evaluate existing attribution configurations.**

## 6.2 — Statistical estimation of attribution windows

Media exposure, media interaction and commercial product events do not necessarily occur within the same measurement period.

Historical media activity may exhibit different statistical relationships with product event activity across different temporal intervals.

Mixed Signals evaluates these relationships using lag-based statistical analysis.

### Historical media activity and product event activity

| Day | Media activity index | Product event activity index |
|---|---:|---:|
| 1 | 35 | 30 |
| 2 | 65 | 33 |
| 3 | 100 | 35 |
| 4 | 75 | 62 |
| 5 | 50 | 100 |
| 6 | 30 | 76 |
| 7 | 40 | 51 |
| 8 | 70 | 32 |
| 9 | 45 | 42 |
| 10 | 30 | 71 |

Synthetic normalized activity series illustrating a potential delayed relationship between media activity and product event activity. Not an empirical finding.

The objective of statistical estimation is to identify candidate temporal relationships supported by historical measurement data.

Statistical estimation is conducted independently for each commercial product, product event and media source.

Where available, impression-based and click-based relationships are separately evaluated.

Statistical significance, relationship magnitude and consistency provide different dimensions of analytical evidence. Historical attribution configurations, seasonality and other commercial influences must also be considered.

A statistically supported temporal relationship does not independently establish causality or a final attribution window.

**Statistical estimation establishes a candidate for empirical investigation, not an automatic attribution decision.**

### Commercial responsiveness to media exposure

Where impression data and verified commercial conversion data are available, their statistical relationship may provide additional insight into commercial responsiveness to media exposure.

The magnitude and temporal characteristics of this relationship may contribute to an evaluation of brand strength, subject to other commercial influences.

Brand strength cannot be independently isolated from this relationship alone.

**Brand measurement should not end with what customers remember. It should also examine what customers do.**

## 6.3 — Customer-level empirical validation

Statistically estimated attribution windows must be evaluated against actual customer behavior.

Customer identifiers, media interaction records, product event timestamps and commercial transaction records provide the foundation for this validation.

The measurement process must respect the principles established in the preceding chapters:

- Customer classification must precede attribution.
- Event timestamps establish chronological continuity.
- Mandatory upstream events establish downstream event dependencies.
- Attribution continuity must be maintained across dependent acquisition events.

Statistical relationships derived from aggregated historical data must be reconciled with individual customer journeys wherever the necessary records are available.

### Illustrative customer conversion latency

Commercial product: Remittance · Event: Registration completed

| Elapsed interval | Cumulative observed registrations |
|---|---:|
| Day 1 | 35% |
| Day 2 | 83% |
| Day 3 | 93% |
| Day 4 | 98% |
| Day 5+ | 100% |

Synthetic cumulative distribution of observed customer conversion latency.

The objective is not to maximize the number of attributed conversions or necessarily minimize the attribution window.

The objective is to establish an attribution window supported by statistical evidence and observed customer behavior.

Where historical attributed event records are constrained by existing attribution configurations, underlying commercial event records should be evaluated to identify potential measurement limitations.

Where sufficient evidence cannot be established, an attribution window should not be presented as empirically validated.

**Statistical estimation proposes the candidate. Customer-level measurement provides the basis for validation.**

## 6.4 — The attribution calibration matrix

Attribution calibration is performed independently across commercial products, product events and media sources.

The resulting measurement recommendations are consolidated into an attribution calibration matrix.

### Illustrative attribution calibration matrix

Commercial product: Remittance

| Product event | Paid Search | Paid Social |
|---|---:|---:|
| Registration started | 1 day | 2 days |
| KYC started | 1 day | 2 days |
| KYC completed | 2 days | 3 days |
| Registration completed | 2 days | 3 days |
| Transfer completed | 3 days* | 4 days* |

*Downstream measurement interval from mandatory upstream completion. Upstream intervals in this illustration originate from the applicable media interaction. All values are hypothetical and are not empirically established recommendations.*

The matrix illustrates how different product events and media sources may require different attribution configurations.

Impression-based and click-based calibration results should be documented separately where supported by the available measurement data.

The proposed attribution windows remain subject to customer classification, event chronology, attribution dependencies, data availability and empirical validation.

The calibration matrix represents the outcome of independent measurement rather than the acceptance of a predetermined attribution configuration.

**Attribution windows should be an outcome of the measurement process, not an assumption imposed upon it.**

---

Customer-centric marketing deserves customer-centric measurement.

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
