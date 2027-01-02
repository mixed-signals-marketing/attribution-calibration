# Chapter 03 — Customer Identity

*Product-Centric Attribution Calibration | Mixed Signals Research*

## Contents

- [3.1 — Customer identity as the foundation of commercial measurement](#31--customer-identity-as-the-foundation-of-commercial-measurement)
- [3.2 — Customer identity versus digital identity](#32--customer-identity-versus-digital-identity)
- [3.3 — Customer classification and commercial product relationships](#33--customer-classification-and-commercial-product-relationships)
- [3.4 — The continuity of customer identity](#34--the-continuity-of-customer-identity)
- [3.5 — Customer identity and conversion identity](#35--customer-identity-and-conversion-identity)
- [3.6 — Customer identity and advertising optimization](#36--customer-identity-and-advertising-optimization)
  - [CDP identity matching and audience suppression](#cdp-identity-matching-and-audience-suppression)
- [3.7 — The measurement ecosystem as a unified source of commercial intelligence](#37--the-measurement-ecosystem-as-a-unified-source-of-commercial-intelligence)
- [3.8 — Conversion rate optimization across paid, organic and owned media](#38--conversion-rate-optimization-across-paid,-organic-and-owned-media)
- [3.9 — Reverse-engineering commercial outcomes through event chronology](#39--reverse-engineering-commercial-outcomes-through-event-chronology)
- [3.10 — From advertising effectiveness measurement to advertising effectiveness optimization](#310--from-advertising-effectiveness-measurement-to-advertising-effectiveness-optimization)
- [3.11 — Independent evaluation and re-engineering of marketing optimization](#311--independent-evaluation-and-re-engineering-of-marketing-optimization)
- [3.12 — Deconstruct, optimize and scale](#312--deconstruct,-optimize-and-scale)
- [3.13 — Unresolved customer identities](#313--unresolved-customer-identities)
- [3.14 — Research limitations](#314--research-limitations)

## 3.1 — Customer identity as the foundation of commercial measurement

An advertiser purchases media exposure to influence customer behavior toward a commercial product.

The commercial relationship exists between the customer and the advertiser. The customer's interaction with a media platform, website or mobile application represents an observable component of that relationship.

The identification of a digital interaction does not necessarily establish the identity or commercial history of the customer responsible for that interaction.

Reliable commercial measurement therefore requires an understanding of customer identity that extends beyond individual media platforms, devices and digital properties.

**The customer is the subject of measurement. The device is an instrument of interaction.**

## 3.2 — Customer identity versus digital identity

A customer may be represented by multiple identifiers across advertising, measurement and commercial systems.

| Measurement environment | Illustrative identifier | Measurement context |
|---|---|---|
| Advertising platform | Platform user identifier | Media interaction |
| Advertising platform | Click identifier | Individual media interaction |
| Website | Browser or client identifier | Website activity |
| Mobile application | Application instance identifier | Application activity |
| Mobile measurement partner | MMP identifier | Mobile attribution and activity |
| Advertiser | Customer or SSO identifier | Customer relationship |
| Commercial transaction system | Transaction identifier | Individual commercial conversion |

These identifiers serve different measurement purposes and are not necessarily interchangeable.

Multiple digital identities may represent the same commercial customer. Conversely, a shared digital identifier may represent interactions from multiple customers.

Customer identity reconciliation must account for both possibilities.

## 3.3 — Customer classification and commercial product relationships

Customer classification must reflect the commercial objective of the advertising campaign.

| Customer activity | Classification |
|---|---|
| First-ever commercial transaction with the advertiser | New commercial customer |
| Existing remittance customer opens a savings account | New-to-product customer |
| Existing website customer installs the mobile application | New-to-channel customer |
| Existing customer completes another money transfer | Repeat customer |
| Previously inactive customer resumes commercial activity | Reactivated customer |

Each may represent a legitimate advertising objective. However, they must not be treated as equivalent commercial outcomes.

**Customer classification should reflect the commercial relationship being measured.**

## 3.4 — The continuity of customer identity

A customer's commercial history does not necessarily begin with the installation of a mobile application, the creation of a browser identifier or an interaction with an advertising platform.

| Date | Customer activity |
|---|---|
| January 5 | First commercial transaction on the advertiser's website |
| December 10 | Paid search click |
| December 11 | Mobile application installation |
| December 12 | First mobile application transaction |

The December transaction may represent successful media-driven engagement, subject to attribution eligibility and further validation. However, it does not represent the acquisition of a new commercial customer.

**A new application installation does not reset the commercial customer lifecycle.**

## 3.5 — Customer identity and conversion identity

Customer identity establishes who performed a commercial activity. Conversion identity establishes which commercial activity occurred.

| Customer ID | Transaction ID | Reporting source |
|---|---|---|
| C001 | T001 | Paid search |
| C001 | T001 | Paid social |
| C001 | T001 | Mobile measurement partner |
| C001 | T002 | Paid search |

These four reporting records represent one unique customer and two unique transactions.

Customer deduplication, conversion deduplication and attribution credit allocation represent distinct measurement processes.

The reconciliation of customer and conversion identifiers establishes the commercial measurement foundation upon which attribution claims can subsequently be evaluated.

## 3.6 — Customer identity and advertising optimization

Advertising platforms optimize media delivery against designated objectives and available conversion signals.

Where customer classification forms part of a conversion signal, its accuracy becomes relevant to the commercial suitability of that signal.

If existing customer transactions are incorrectly classified as new customer acquisitions and supplied as acquisition signals, the advertising platform may optimize toward behavior that does not correspond to the advertiser's intended commercial objective.

| Illustrative acquisition signals | Count | Share |
|---|---:|---:|
| Verified new commercial customers | 600 | 60% |
| Existing commercial customers | 300 | 30% |
| Unresolved customer identities | 100 | 10% |
| Total | 1,000 | 100% |

The actual effect on advertising optimization depends on how the platform uses these signals.

**The commercial accuracy of a conversion signal is as important as its technical accuracy.**

An event may be technically implemented correctly, transmitted successfully and received by the advertising platform while still representing an incorrectly classified commercial outcome.

**Campaign optimization should extend beyond changing what the customer sees to evaluating what the advertising platform learns.**

### CDP identity matching and audience suppression

The advertiser's CDP identity matrix and the advertising platform's identity matrix are not identical. The CDP may reconcile SSO IDs, email addresses, telephone numbers, permitted device identifiers and commercial history. The media partner maintains its own user and device identities.

When an advertiser submits an existing-customer suppression audience, the media partner may match only part of that audience. Match rates vary with the available identifiers, consent, data quality and platform matching rules.

| Illustrative suppression audience | Unique customers |
|---|---:|
| Customers submitted | 1 million |
| Customers matched | 700,000 |
| Customers unmatched | 300,000 |
| Match rate | 70% |

This hypothetical example assumes comparable customer-level counts. Actual match-rate denominators and reporting units must be verified with each media partner.

Unmatched customers may remain eligible for acquisition advertising. A successful match does not itself guarantee effective suppression across all campaign inventory, and an unmatched customer is not necessarily exposed to an advertisement.

**Audience suppression is a preventive mechanism, not proof of new customer acquisition.**

The advertiser must independently reconcile commercial conversion events with its authorized customer history. Audience matching, suppression eligibility and conversion classification are distinct measurement requirements.

## 3.7 — The measurement ecosystem as a unified source of commercial intelligence

Consider a large enterprise advertiser spending more than $8 million annually on SaaS products across its marketing and measurement ecosystem, in addition to substantial investments in engineering, data science, analytics, marketing operations and campaign management personnel.

The financial commitment extends beyond software licensing. It includes implementation, integration, maintenance, data processing, infrastructure and recurring personnel costs.

As software subscription costs, data volumes and operational requirements increase, advertisers must continually evaluate the commercial value generated by these investments.

| Measurement system | Contribution to commercial measurement |
|---|---|
| Web analytics | Website behavior, event sequences and conversion journeys |
| Mobile measurement | Application activity, acquisition and in-app event chronology |
| CDP | Customer profiles, identity relationships and cross-channel behavioral records |
| CRM | Customer history, lifecycle classification and commercial relationships |
| CEM | Customer experience, communication interactions and potential friction points |
| Advertising platforms | Media exposure, interaction and platform-reported attribution |
| Commercial backend | Verified transactions, revenue and commercial conversion history |

Web and app measurement, customer data platforms (CDP), customer relationship management (CRM) and customer experience management (CEM) provide complementary records. Their collective value cannot be fully realized if each platform is utilized primarily as an independent reporting, measurement or activation system.

Reconcile customer and conversion identifiers across these systems using permitted identity relationships, authenticated sessions, historical commercial records and event timestamps. Reconstruct customer journeys and evaluate their sequence, latency, dependencies and conversion efficiency.

This intelligence should inform the optimization of paid, organic and owned media.

**An advertiser investing millions of dollars in its own measurement ecosystem should be capable of independently evaluating the optimization performed by its advertising partners.**

The objective is not to introduce another measurement platform or replace existing technology investments. It is to increase the commercial return on existing technology and human capital investments.

The expenditure figure is an illustrative enterprise scenario, not an industry benchmark.

## 3.8 — Conversion rate optimization across paid, organic and owned media

Conversion rate optimization should not be restricted to the advertiser's website or mobile application experience.

The principles of conversion rate optimization can also be applied to customer journeys originating from paid, organic and owned media interactions.

| Marketing environment | Interaction | Commercial objective |
|---|---|---|
| Paid search | Advertisement click | New customer acquisition |
| Paid social | Advertisement interaction | Product adoption |
| Organic search | Search result click | Commercial conversion |
| Organic social | Content interaction | Product engagement |
| CRM email | Email link click | Repeat transaction |
| Push notification | Notification interaction | Customer reactivation |
| In-app messaging | Message interaction | Product adoption |
| Website personalization | Personalized offer interaction | Conversion completion |

Each marketing environment may exhibit different customer classifications, product event sequences, conversion latency distributions and commercial outcomes.

These differences should inform the evaluation and optimization of individual marketing channels. The objective is to establish measurement rules appropriate to the commercial product, product event, customer classification and media source.

**Conversion rate optimization should extend beyond the digital property to encompass the measurable customer journey.**

## 3.9 — Reverse-engineering commercial outcomes through event chronology

Commercial conversions represent observable outcomes of customer behavior. Reconciled identities, product event sequences and event timestamps enable advertisers to deconstruct these outcomes and investigate the conditions preceding them.

Rather than evaluating marketing performance exclusively through aggregate conversion counts, advertisers should investigate the progression of customers through individual product events.

Consider an illustrative remittance acquisition campaign with 1,000 verified new prospects starting registration per channel.

| Product event | Paid search | Organic search | Owned email |
|---|---:|---:|---:|
| Registration started | 1,000 | 1,000 | 1,000 |
| KYC started | 850 | 900 | 800 |
| KYC completed | 700 | 820 | 740 |
| Registration completed | 650 | 780 | 700 |
| Transfer started | 500 | 650 | 630 |
| Transfer completed | 300 | 520 | 550 |
| Registration-start-to-transfer conversion rate | 30% | 52% | 55% |

Aggregate conversion counts identify differences in observed outcomes. Event-level deconstruction identifies where those differences emerge.

| Measurement interval | Paid search | Organic search | Owned email |
|---|---:|---:|---:|
| Registration started → KYC started | 15 min | 8 min | 5 min |
| KYC started → KYC completed | 6 hrs | 2 hrs | 1 hr |
| KYC completed → Registration completed | 30 min | 15 min | 10 min |
| Registration completed → Transfer started | 36 hrs | 18 hrs | 8 hrs |
| Transfer started → Transfer completed | 45 min | 25 min | 15 min |

Illustrative median event-to-event latency among customers completing each respective transition. All figures are synthetic; differences do not establish relative channel effectiveness or causality.

The combination of event progression, conversion efficiency and conversion latency enables advertisers to investigate where customers discontinue their journey, where latency increases, whether behavior differs across media sources, whether customer classification explains differences, whether observation windows adequately represent behavior and which events may provide commercially relevant optimization signals.

**Deconstruct the conversion. Understand the customer journey. Optimize the measurement and engagement framework.**

## 3.10 — From advertising effectiveness measurement to advertising effectiveness optimization

Advertising effectiveness measurement, creative testing and geographic experiments can provide valuable evidence concerning performance and incremental impact.

However, measuring advertising effectiveness should be distinguished from diagnosing the underlying customer behavior associated with that effectiveness.

An experiment may establish that a campaign generated incremental commercial conversions without necessarily identifying the product events, customer classifications or conversion latency patterns associated with those outcomes.

| Measurement approach | Primary question |
|---|---|
| Creative testing | Which creative treatment performs differently? |
| Geographic or DMA testing | What incremental impact did the intervention generate across test and control markets? |
| Advertising effectiveness measurement | Did advertising achieve its designated objective? |
| Product event deconstruction | Where and when did customer progression change? |
| Conversion signal evaluation | Are optimization inputs commercially appropriate? |
| Product-centric attribution calibration | Are attribution rules supported by observed customer behavior? |

These approaches address complementary rather than interchangeable questions. Event-level diagnostic intelligence can inform more specific optimization hypotheses, which can subsequently be evaluated through controlled experimentation.

**Measuring advertising effectiveness is not the same as understanding how to improve advertising effectiveness.**

## 3.11 — Independent evaluation and re-engineering of marketing optimization

Advertisers invest substantial financial and human capital in marketing technology, measurement infrastructure, data science, analytics and media management.

Product event timestamps introduce the ability to examine not only what the customer did, but also when the customer did it, in what sequence and following which observable marketing interactions.

### Understanding publisher optimization routines

Individual advertising platforms employ different prediction models, optimization objectives, conversion observation windows, attribution rules and delivery mechanisms.

Advertisers should develop an understanding of these routines through available platform documentation, observable campaign behavior and independent empirical analysis.

- Which product events are being used as optimization signals?
- Do those events represent commercially relevant customer behavior?
- How may conversion latency affect the availability and usefulness of optimization signals?
- Does optimization toward upstream events translate into improved downstream commercial conversions?
- Do existing attribution and conversion observation windows appropriately represent the customer journey?
- Do changes to measurement configurations improve actual commercial performance?

Default measurement and optimization configurations should be independently evaluated, challenged and, where supported by empirical evidence, recalibrated.

### Drilling down into product events and timestamps

Consider an illustrative remittance customer journey for customer C001.

| Event timestamp | Event | Measurement source |
|---|---|---|
| 09:00:00 | Paid search click | Advertising platform |
| 09:04:00 | Registration started | Web analytics |
| 09:12:00 | KYC started | Product measurement |
| 14:30:00 | KYC completed | Commercial backend |
| 14:35:00 | Registration completed | CRM / CDP |
| 16:00:00 | Onboarding email delivered | Owned media / CEM |
| 16:08:00 | Email link clicked | Owned media measurement |
| 16:15:00 | Money transfer started | App measurement |
| 16:22:00 | Receiver added | App measurement |
| 16:28:00 | Transaction reviewed | App measurement |
| 16:30:00 | Money transfer completed | Commercial backend |

| Event transition | Elapsed time |
|---|---:|
| Paid click → Registration started | 4 min |
| Registration started → KYC started | 8 min |
| KYC started → KYC completed | 5 hrs 18 min |
| KYC completed → Registration completed | 5 min |
| Registration completed → Email delivered | 1 hr 25 min |
| Email delivered → Email clicked | 8 min |
| Email clicked → Transfer started | 7 min |
| Transfer started → Transfer completed | 15 min |
| Paid click → Transfer completed | 7 hrs 30 min |
| Email click → Transfer completed | 22 min |

An aggregate advertising report may classify this customer as a successful paid media conversion. An owned media reporting system may classify the same customer as a successful email conversion.

The reconciled customer journey provides additional diagnostic intelligence that neither reporting system necessarily provides independently. Neither interval establishes causal contribution.

When evaluated across statistically sufficient customer cohorts, these observations can inform optimization hypotheses beyond creative testing, campaign reporting and aggregate conversion measurement.

### Challenging existing optimization routines

| Paid media optimization | Owned media optimization |
|---|---|
| Optimization event selection | Communication trigger selection |
| Attribution window calibration | Communication timing calibration |
| Conversion observation windows | Customer response observation windows |
| Upstream versus downstream signals | Lifecycle event dependencies |
| Commercial customer classification | Lifecycle audience classification |
| Platform bidding signal evaluation | Customer engagement signal evaluation |

The objective is to reverse-engineer observable commercial outcomes, not proprietary algorithms. Both marketing environments should ultimately be evaluated against their contribution to the advertiser's commercial objectives.

This work deserves a dedicated, systematic and independent measurement discipline rather than a fragmented responsibility distributed across multiple teams.

**The advertiser should not merely consume the output of an optimization system. The advertiser should deconstruct, evaluate and continuously challenge that output.**

## 3.12 — Deconstruct, optimize and scale

Advertisers seek to optimize marketing campaigns before scaling their investment in those campaigns.

The commercial objective of scaling is to increase customer acquisition and commercial conversion volumes while maintaining or improving acquisition efficiency.

Advertising platforms continuously optimize media delivery against designated objectives and available conversion signals. Advertisers should independently investigate the observable commercial outcomes of these optimization routines.

The reconciliation of customer identities, product events and event timestamps across the advertiser's measurement ecosystem enables the deconstruction of these outcomes.

By examining individual product events, their chronological dependencies, conversion efficiencies and latency distributions, advertisers can develop a more granular understanding of the customer behavior associated with existing marketing optimization routines.

This understanding enables advertisers to challenge existing optimization configurations, develop alternative approaches and evaluate their commercial impact.

The methodology applies to both paid and owned media optimization.

The objective is not simply to understand why a campaign performed differently. The objective is to identify opportunities to improve its commercial performance and establish whether those improvements can be sustained at scale.

**Deconstruction should lead to optimization. Optimization should lead to commercially sustainable scaling.**

| Metric | Baseline | Optimized | Scaled |
|---|---:|---:|---:|
| Media spend | $100,000 | $100,000 | $150,000 |
| Registration started | 10,000 | 10,000 | 15,000 |
| KYC completed | 7,000 | 8,000 | 12,000 |
| Registration completed | 6,500 | 7,500 | 11,250 |
| Verified new customers | 1,000 | 1,250 | 1,875 |
| Media CAC | $100 | $80 | $80 |

In this synthetic scenario, media investment increases by 50%, verified new customer acquisition increases by 87.5% and media CAC decreases by 20% relative to baseline. Media CAC represents media spend per verified new customer. Sustained acquisition efficiency at scale is an illustrative assumption, not a guaranteed outcome.

### The Mixed Signals optimization cycle

1. **Reconcile:** Customer and conversion identities across the measurement ecosystem.
2. **Deconstruct:** Reconstruct journeys and examine event progression, dependencies and latency.
3. **Understand:** Evaluate observable outcomes of publisher and owned media optimization routines.
4. **Challenge:** Question existing objectives, signals, triggers and measurement configurations.
5. **Optimize:** Develop evidence-based improvements and validate them through appropriate experimentation.
6. **Scale:** Increase investment where commercial performance supports it, while continuously measuring and recalibrating.

Scaling itself introduces new measurement requirements. As media investment increases, advertisers may reach different audiences, encounter different conversion latency distributions and experience diminishing marginal returns.

Consequently, optimization and attribution calibration should be treated as continuous measurement disciplines rather than one-time exercises.

**Optimize before you scale. Understand before you optimize.**

## 3.13 — Unresolved customer identities

Not every digital interaction or conversion record can be reliably reconciled with a commercial customer identity.

Identity resolution may be constrained by consent, privacy requirements, platform restrictions, incomplete records and technical limitations.

An unresolved customer identity should not automatically be classified as a new or existing commercial customer. Verified new, verified existing and unresolved identities should be separately disclosed and evaluated.

**The absence of customer history in a measurement system is not evidence of the absence of a commercial relationship.**

## 3.14 — Research limitations

Customer identity reconciliation does not establish the causal contribution of an advertising interaction.

The identification of a commercial customer does not establish attribution eligibility. The identification of a unique commercial transaction does not determine how attribution credit should be allocated.

Customer identity, conversion identity, attribution eligibility and incremental commercial impact must be evaluated as distinct measurement dimensions.

The proposed methodologies remain subject to data availability, privacy requirements, identity resolution accuracy, statistical sufficiency and empirical validation.

All numerical examples are illustrative. Optimization hypotheses require appropriate experimentation before commercial impact is established.

Insufficient evidence is a valid research finding.

---

**Customer-centric marketing deserves customer-centric measurement.**

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
