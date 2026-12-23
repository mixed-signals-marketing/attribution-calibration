# Chapter 02 — Product-Centric Measurement

*Product-Centric Attribution Calibration | Mixed Signals Research*

## Contents

- [2.1 — The commercial product as the foundation of measurement](#21--the-commercial-product-as-the-foundation-of-measurement)
- [2.2 — The fundamental unit of attribution calibration](#22--the-fundamental-unit-of-attribution-calibration)
- [2.3 — Commercial product differentiation](#23--commercial-product-differentiation)
- [2.4 — Product event differentiation](#24--product-event-differentiation)
- [2.5 — Media source differentiation](#25--media-source-differentiation)
- [2.6 — Deconstructing media optimization through product events](#26--deconstructing-media-optimization-through-product-events)
- [2.7 — Beyond conventional campaign optimization](#27--beyond-conventional-campaign-optimization)
- [2.8 — The attribution calibration matrix](#28--the-attribution-calibration-matrix)
- [2.9 — The granularity of measurement](#29--the-granularity-of-measurement)
- [2.10 — Research limitations](#210--research-limitations)

## 2.1 — The commercial product as the foundation of measurement

An advertiser purchases media exposure to influence customer behavior toward a commercial product.

The commercial product determines the nature of the customer journey, the sequence of product events and the definition of a successful commercial conversion.

Attribution measurement should therefore begin with an understanding of the commercial product rather than the advertising platform.

A customer applying for an auto loan, ordering food and completing an international money transfer is engaging in three fundamentally different commercial journeys.

The fact that these customers interact with the same advertising platform does not establish that their attribution windows should be identical.

## 2.2 — The fundamental unit of attribution calibration

<div align="center">
<p>Mixed Signals — Fundamental Unit of Attribution Calibration</p>
<h2>Commercial Product</h2>
<h3>×</h3>
<h2>Product Event</h2>
<h3>×</h3>
<h2>Media Source</h2>
</div>

Each combination represents a distinct unit of measurement.

The objective of product-centric measurement is to evaluate the relationship between these three dimensions and establish empirically defensible attribution rules.

## 2.3 — Commercial product differentiation

A single advertiser may offer multiple commercial products, each with distinct customer journeys and conversion requirements.

Consider the following illustrative examples:

| Industry | Commercial product | Commercial conversion |
|---|---|---|
| Remittance | International money transfer | Transfer completed |
| Banking | Savings account | Account funded |
| Lending | Auto loan | Loan disbursed |
| Insurance | Auto insurance | Policy purchased |
| Retail | Consumer electronics | Order completed |
| Investment | Brokerage account | First investment completed |

The advertiser's industry provides commercial context. The commercial product provides the specific measurement context.

Industry-level attribution benchmarks may provide a useful reference, but they cannot automatically substitute for product-specific measurement.

## 2.4 — Product event differentiation

A commercial conversion is frequently preceded by a sequence of product events.

These events may represent different stages of customer engagement, commercial intent and conversion eligibility.

Consider an illustrative remittance product:

**Upstream product events**

- Registration started.
- Identity verification started.
- Identity verification completed.
- Registration completed.

**Downstream product events**

- Money transfer started.
- Receiver added.
- Transaction reviewed.
- Money transfer completed.

Each event represents a distinct measurement opportunity.

Where mandatory event dependencies exist, the chronology of upstream and downstream events must be preserved.

The attribution window applicable to an initial product event should not automatically determine the attribution window applicable to a subsequent commercial conversion.

## 2.5 — Media source differentiation

Customers may interact with different media sources before engaging with the same commercial product.

Paid search, paid social, digital audio, connected television and display advertising represent different advertising environments.

These environments may exhibit different relationships with initial product engagement and subsequent commercial conversion.

Product-centric measurement evaluates these relationships independently rather than assuming that identical commercial products require identical attribution windows across media sources.

Click-through and view-through relationships must also be evaluated separately.

Whether these relationships warrant different attribution windows remains an empirical question.

## 2.6 — Deconstructing media optimization through product events

Advertising platforms optimize media delivery against designated optimization objectives and available conversion signals.

An improvement in the designated optimization metric does not necessarily represent an improvement in the advertiser's commercial performance.

Just as conversion rate optimization evaluates individual stages of a customer journey to identify opportunities for product experience improvement, product-centric measurement evaluates individual product events to identify opportunities for advertising optimization improvement.

Product event identifiers, event sequences and event timestamps enable advertisers to independently examine the observable outcomes of media optimization.

The deconstruction of these outcomes enables the evaluation of:

- Customer progression through mandatory product events.
- Conversion efficiency between consecutive product events.
- Conversion latency distributions.
- The relationship between designated optimization objectives and downstream commercial outcomes.
- The commercial relevance of conversion signals supplied to advertising platforms.

The objective is not to replicate or reverse-engineer the advertising platform's proprietary optimization algorithms. The objective is to independently evaluate their observable commercial outcomes and identify opportunities to improve the measurement signals that inform optimization.

Such opportunities must subsequently be validated through appropriate experimentation.

**Advertisers can delegate campaign optimization. They should not delegate the evaluation of that optimization.**

## 2.7 — Beyond conventional campaign optimization

Campaign optimization is frequently associated with the introduction of fresh creatives, revised headlines, alternative messaging hooks, promotional incentives and audience variations.

While these activities represent important components of advertising optimization, they do not constitute the entirety of the optimization process.

Advertising platforms employ different prediction models, delivery mechanisms and optimization routines. Consequently, the relationship between media activity, product engagement and commercial conversion must be independently evaluated for each media source.

A data-driven approach to campaign optimization should extend beyond creative and promotional experimentation to include the evaluation and, where justified, re-engineering of the measurement framework that informs advertising optimization.

This includes:

- The selection of commercially relevant optimization events.
- The granularity of product events supplied as conversion signals.
- The calibration of attribution and conversion observation windows.
- The evaluation of upstream and downstream conversion dependencies.
- The analysis of event latency and customer progression.
- The alignment of platform optimization objectives with advertiser commercial objectives.

The measurement requirements of individual media platforms should be established through the analysis of observed customer behavior and commercial outcomes, rather than through the indiscriminate application of standardized measurement configurations.

Changes to conversion signals and measurement configurations must be evaluated through appropriate experimentation to establish whether they improve commercial performance.

**Campaign optimization should extend beyond changing what the customer sees to evaluating what the advertising platform learns.**

## 2.8 — The attribution calibration matrix

The combination of commercial products, product events and media sources establishes a multidimensional attribution calibration matrix.

The following example is illustrative and does not represent empirically validated attribution windows.

| Commercial product | Product event | Paid search | Paid social |
|---|---|---|---|
| Remittance | Registration completed | 2 days | 3 days |
| Remittance | Money transfer completed | 3 additional days | 4 additional days |

In this example, the downstream measurement interval begins at the actual completion timestamp of the mandatory upstream registration event.

The maximum combined eligibility interval is five days for paid search and seven days for paid social.

The actual downstream eligibility deadline depends on the observed registration completion timestamp.

Attribution eligibility is therefore determined by event chronology and calibrated measurement intervals, rather than by a single fixed attribution window applied indiscriminately across the customer journey.

## 2.9 — The granularity of measurement

Increasing the temporal granularity of attribution measurement does not necessarily improve its commercial relevance.

A more granular understanding of product events and their dependencies may provide greater measurement value than simply reducing attribution intervals from days to hours or minutes.

**Event granularity should precede increased temporal granularity.**

The appropriate level of event and temporal granularity must be determined by commercial relevance, data availability and empirical evidence.

## 2.10 — Research limitations

Product-centric measurement does not presume that every commercial product, product event or media source requires a unique attribution window.

Identical attribution windows may be appropriate where supported by empirical evidence.

The framework establishes the unit of investigation, not a predetermined measurement outcome.

Statistical association is not proof of causality. Insufficient evidence is a valid research finding.

---

**Customer-centric marketing deserves customer-centric measurement.**

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
