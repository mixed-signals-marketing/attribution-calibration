# Mixed Signals
## BID SIGNAL OPTIMIZATION (BSO)

*Powered by independent attribution recalibration.*

**Independent research into improving the commercial relevance of conversion signals that inform advertising prediction models, with the objective of helping campaigns convert and scale more efficiently.**

Bid Signal Optimization is the commercial offering. Product-centric attribution calibration, conversion signal evaluation and independent bidding performance auditing form its research foundation.

Our initial focus is mobile app advertising (Android and iOS). Owned media is a separate offering in development.

## Our starting point

An advertiser purchases media exposure to influence customer behavior. The customer independently determines whether, when and how to engage with a commercial product. Attribution is the measurement system's interpretation of the relationship between media exposure and observed customer behavior.

## Our research principles

1. Media partner and attribution event classification are fundamental measurement requirements. Customer classification supports the interpretation of new, existing and reactivated customer events where relevant.
2. Attribution windows should reflect measurable relationships between commercial products, product events and media partners.
3. Media interaction, app installation and commercial conversion represent distinct measurement clocks.
4. Mandatory upstream product events constrain downstream conversion eligibility.
5. Multi-touch behavior does not automatically justify multi-touch attribution.
6. Event granularity should precede increased temporal granularity.
7. Media platforms should report click-through and view-through attribution separately.
8. Advertisers retain ultimate responsibility for measurement accountability.
9. Customer and conversion identifiers, event timestamps and event chronology form the foundation of reliable attribution measurement.

## Our research areas

### Media attribution calibration

Evaluating the relationship between media interactions and initial product events.

### Product event calibration

Evaluating conversion latency, upstream and downstream event dependencies, and product-specific conversion windows.

### Bid Signal Optimization

Investigating the commercial accuracy, temporal relevance and frequency of the conversion signals used by advertising prediction models.

The fundamental unit of evaluation remains **Commercial Product × Product Event × Media Partner**.

We compare empirically observed product event latency with the applicable advertiser measurement, mobile measurement partner (MMP) and advertising platform conversion or optimization windows. Each window's originating event and eligibility rules must be documented; the windows are not interchangeable.

Retrospective evaluation identifies potential opportunities. Changes to live conversion settings, event selection or bidding require advertiser approval, platform feasibility and appropriate validation.

### Independent bidding performance auditing

Evaluating whether improvements in advertising optimization metrics translate into improvements in commercial outcomes.

## Who this research serves

| Offering | Commercial objective | Dedicated FAQ |
|---|---|---|
| [Advertiser — Paid Media](advertiser-paid-media/README.md) | Improve commercial conversions and acquisition efficiency within existing media investment. | [Paid Media FAQ](advertiser-paid-media/FAQ.md) |
| [Advertiser — Owned Media](advertiser-owned-media/README.md) | Evaluate lifecycle communication timing and commercial conversion opportunities. **In progress.** | [Owned Media FAQ](advertiser-owned-media/FAQ.md) |
| [Publishers and advertising platforms](publishers/README.md) | Improve conversion signal suitability and independently evaluate commercial performance. | [Publisher FAQ](publishers/FAQ.md) |
| [Advertising agencies](agencies/README.md) | Complement existing campaign management with independent signal evaluation. | [Agency FAQ](agencies/FAQ.md) |

[Shared vendor assurance and data governance checklist](VENDOR-ASSURANCE.md) — in progress.

Each offering has a dedicated audience, scope and FAQ. The shared research foundation does not imply identical deliverables or implementation across all four offerings.

## Research chapters

1. [The Attribution Measurement Problem](research/01-measurement-problem.md)
2. [Product-Centric Measurement](research/02-product-centric-measurement.md)
3. [Customer Identity](research/03-customer-identity.md)
4. [Measurement Clocks](research/04-measurement-clocks.md)
5. [Attribution Dependencies](research/05-event-dependencies.md)
6. [Attribution Calibration](research/06-attribution-calibration.md)
7. [Rolling Cohorts](research/07-rolling-cohorts.md)
8. [Attribution Deconstruction](research/08-attribution-deconstruction.md)
9. Bid Signal Optimization — **In progress**
10. Bidding Performance Auditing — **In progress**
11. Validation and Limitations — **In progress**

## Research methodology

This repository will contain mathematical frameworks, synthetic datasets, reproducible experiments, SQL examples, analytical notebooks and validation scenarios.

Statistical association is not proof of causality. Insufficient evidence is a valid research finding.

The proposed methodologies are subject to empirical validation. No confidential advertiser or publisher data will be published in this repository.

## Intellectual Property and Licensing

Mixed Signals maintains a public research repository to encourage technical scrutiny, research transparency and informed discussion.

Research documentation is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License, unless otherwise specified.

Software, analytical notebooks, datasets and other materials are governed by their respective licensing notices. Where no additional license is granted, all rights are reserved, subject to applicable law and GitHub's Terms of Service.

Production implementations, proprietary calibration algorithms, commercial auditing workflows and confidential client information are not included in this repository.

For commercial licensing and research partnerships, please contact Mixed Signals.

See [licensing policy](LICENSE.md) and [disclosure boundaries](DISCLOSURE.md).

---

Advertisers can outsource media delivery. They cannot outsource measurement accountability.

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
