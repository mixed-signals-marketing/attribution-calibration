# FAQ | Advertiser — Paid Media

Bid Signal Optimization (BSO) for app advertising.

**Status:** Working FAQ. Questions with settled response directions are answered below. Items marked **In progress** require further product, technical or commercial decisions.

[Offering overview](README.md) · [Research repository](../README.md) · [Vendor assurance](../VENDOR-ASSURANCE.md)

## The product and its commercial value

### What is Bid Signal Optimization (BSO)?

BSO independently evaluates the commercial accuracy, temporal relevance and frequency of conversion signals informing advertising prediction models. Its objective is to identify practical opportunities for improving conversions and acquisition efficiency. Independent attribution recalibration is the underlying methodology.

### How is BSO different from conversion rate optimization (CRO)?

CRO generally improves the customer experience and progression through a conversion journey. BSO evaluates the measurement and conversion signals that inform advertising optimization. The two are complementary.

### My media agency already takes care of bidding. Why do I need BSO?

BSO complements the agency's campaign optimization. We independently evaluate which product events are commercially relevant, whether their timing aligns with existing measurement and optimization settings and whether observable outcomes match the advertiser's objectives.

### Can I attach an MCP to my advertising and measurement systems and obtain the same results?

An MCP integration can provide access to tools and data. Access alone does not establish product event definitions, measurement clock alignment, calibrated attribution eligibility or validation of commercial outcomes. These are separate analytical requirements.

### Have you reverse-engineered an advertising platform's prediction algorithm?

No. We evaluate observable campaign configurations, conversion signals and commercial outcomes. We do not claim access to proprietary prediction-model logic.

### Does brand lift testing replace BSO?

No. Brand lift addresses a different question about brand-related outcomes. BSO evaluates the commercial and temporal suitability of conversion signals.

### Does incrementality testing, with or without a holdout, replace BSO?

No. Incrementality and signal suitability are distinct measurement questions. Appropriate experimental designs can help validate the commercial effect of any recommended optimization change.

### Can BSO increase conversions without increasing my media budget?

Identifying opportunities within the existing media budget is the objective of the initial analysis. More conversions at unchanged spend is a hypothesis to validate, not a guaranteed outcome.

### Does BSO replace blended CAC reporting?

No. Existing management reporting can be retained. We distinguish verified new customer acquisition from existing customer activity and examine their respective event timing and signal eligibility alongside the familiar blended KPI. Spend and conversion denominators must be defined consistently.

## Measurement, events and advertising partners

### What measurement windows do you evaluate?

For each commercial product, product event and media partner, we evaluate the observed event-latency distribution against the applicable MMP attribution and advertising platform conversion or optimization configuration. Media interaction, first open or installation, and downstream product events have different originating timestamps. We document the applicable reference points before comparing windows.

### Do you use click-through and view-through attribution?

We evaluate them separately when the relevant data is available. Eligibility, conversion deduplication and causal contribution are separate questions.

### Do installs and downstream product events have the same role in optimization?

No. An install, registration and first commercial transaction represent different stages. A high volume of installs does not establish an equally high volume of commercially relevant downstream signals. We assess observed counts, timing, event sequencing and applicable eligibility constraints.

### How do you account for new and existing customers?

We evaluate product event definitions and, where supported by authorized records, distinguish genuinely new customers from repeat or reactivated customers. Sign-up and sign-in, first transaction and repeat transaction are distinct analytical events where the product supports those distinctions.

### Will you change our existing customer suppression lists?

Not as part of the retrospective assessment. Audience suppression and attribution eligibility are different problems. We assess observed event outcomes without assuming that suppression eliminates all existing customer exposure.

### Do you support Android and iOS app campaigns?

Mobile app advertising across Android and iOS is the initial focus. Feasibility depends on the advertiser's event records, measurement configuration and platform data availability.

### Do you support Google, Meta and other advertising partners?

The framework evaluates each media partner separately. Platform-specific supported configurations, packaged scope and delivery terms are **in progress**. We do not assume that every platform exposes or permits the same controls.

### My campaigns use only social media. Can you still help?

The analytical framework does not require Google or any particular platform. We can examine the social partner's available signals and relevant product event windows. Recommendations depend on the feasible optimization settings and available data.

### My campaigns are web-to-app. Can you help?

**In progress.** We need to define the scope for web-to-app journeys, interaction and installation clocks, identity linkage, consent and required event coverage.

### We have not implemented an MMP SDK. Can we use BSO?

**In progress.** An existing MMP is not assumed to be the only possible measurement source. Feasibility requirements for alternative app event and attribution records need to be defined.

### We only use Firebase, not an MMP. Can you help?

**In progress.** Event definitions, installation or first-open references, available media attribution and export coverage need individual evaluation.

### We only use Supabase, not an MMP. Can you help?

**In progress.** The availability of media interaction, app event, commercial outcome and identity records must be assessed; a backend event store alone does not establish advertising attribution.

### Do you account for SKAdNetwork (SKAN) and iOS privacy constraints?

SKAN and other iOS measurement constraints must be accounted for, including available event detail, aggregation and reporting limitations. Platform- and implementation-specific handling is **in progress**.

### What happens during app version upgrades or MMP SDK updates?

We investigate measurement continuity and changes to event definitions or transmission before comparing cohorts. The upgrade-specific monitoring and recalibration process is **in progress**.

### What happens during Android or iOS platform upgrades?

We consider changes to data availability, identity continuity and relevant measurement mechanisms. The ongoing upgrade and compatibility policy is **in progress**.

### Will we need to re-engineer our events?

We first evaluate existing events and measurement settings. If additional event engineering is necessary, it is a separate implementation decision and scope, not an assumed prerequisite or included delivery.

### We do not use paid media. Is BSO relevant to us?

Please refer to our [Advertiser — Owned Media offering](../advertiser-owned-media/README.md), which is in progress.

## Engagement, testing and risk

### Will the initial assessment affect our live bids, campaign mechanism or learning phase?

No. The initial assessment is retrospective and read-only; it does not change bids, budgets, campaign settings, attribution configurations or live signal transmission. Implementing recommendations later may affect campaign performance or learning and requires approval and validation.

### Will you conduct a test campaign?

Where feasible, recommendations should be validated through an appropriately designed and advertiser-approved test. Test criteria, duration, monitoring and rollback responsibilities must be agreed before any live changes. The packaged test engagement is **in progress**.

### Can advertising platforms act on your recommendations?

We identify the available and potentially relevant optimization controls. Implementation feasibility depends on the media partner, account configuration, MMP and advertiser authorization. Any unsupported change is documented as a recommendation or limitation rather than promised.

### What do we receive from the initial assessment?

The proposed deliverables are an event and media partner calibration matrix, a comparison of current versus independently recalibrated attribution eligibility, reconciled cohort reporting where possible, and prioritized recommendations. Final scope, sample reporting and acceptance criteria are **in progress**.

### Do you guarantee a conversion uplift?

No. Retrospective analysis may quantify an opportunity; only subsequent implementation and suitable validation can establish a commercial improvement. A change in attributed reporting is not itself a change in actual conversions.

### How long does an engagement take, and what does it cost?

**In progress.** Product packages, pricing, data prerequisites and delivery commitments will be defined before engagement.

### Are you an agency or part of an agency umbrella?

Mixed Signals is positioned as an independent measurement offering, not a media buyer or campaign-management agency. We can complement existing agency relationships.

### Can you replace our measurement stack?

Replacement is not the objective. We start by evaluating information already available through authorized existing measurement systems.

### Where can I see your methodology?

The [public research repository](../README.md) explains the principles of independent attribution recalibration, event dependencies, cohort reconciliation and signal evaluation. Production algorithms and proprietary implementation details remain outside the public repository.

## Data governance and vendor assurance

### Do you use AI, and how much of the analysis is AI-assisted?

**In progress.** Tool usage, human review, permitted data handling and disclosure will be defined and agreed before client work.

### Do you have data sharing agreements, a privacy risk assessment (PRA) and a vendor risk assessment (VRA)?

**In progress.** These are tracked in the [shared vendor assurance checklist](../VENDOR-ASSURANCE.md). No completed agreement, risk assessment, certification or security control is claimed by this FAQ.

### How will consent, data access, processing, retention and deletion be handled?

**In progress.** Data access and processing requirements, limitations and contractual responsibilities must be reviewed and agreed before client data is shared. See the [vendor assurance checklist](../VENDOR-ASSURANCE.md).

Mixed Signals | mixedsignals.marketing
