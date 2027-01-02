# FAQ | Advertiser — Paid Media

Bid Signal Optimization (BSO) for app and web advertising.

Scope and data prerequisites are confirmed for each engagement before commissioning.

[Offering overview](README.md) · [Research repository](../README.md) · [Vendor assurance](../VENDOR-ASSURANCE.md)

## The product and its commercial value

### What is Bid Signal Optimization (BSO)?

BSO independently evaluates the measurement inputs informing advertising prediction models. Its objective is to identify practical opportunities for improving conversions and acquisition efficiency within existing media investment. Independent attribution recalibration is the underlying research foundation; the commercial assessment process is proprietary.

### How is BSO different from conversion rate optimization (CRO)?

CRO generally improves the customer experience and progression through a conversion journey. BSO evaluates the measurement and conversion signals that inform advertising optimization. The two are complementary.

### My media agency already takes care of bidding. Why do I need BSO?

BSO complements the agency's campaign optimization. We independently evaluate whether existing measurement and optimization configurations can be improved to better support the advertiser's commercial objectives.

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

### Does BSO replace blended CAC or CPNC reporting?

No. Existing management reporting can be retained. We evaluate acquisition efficiency independently by media partner and measurement environment while distinguishing new customer acquisition from existing customer activity. Spend and conversion denominators must be defined consistently.

## Measurement, events and advertising partners

### What measurement windows do you evaluate?

We evaluate relevant existing attribution and optimization configurations for the agreed commercial products, events and media partners. The assessment takes account of the different measurement reference points and platform capabilities. Detailed assessment methods and decision rules are proprietary.

### Do you use click-through and view-through attribution?

We evaluate them separately when the relevant data is available. Eligibility, conversion deduplication and causal contribution are separate questions.

### Do installs and downstream product events have the same role in optimization?

No. An install, registration and first commercial transaction represent different commercial outcomes. BSO assesses whether the existing optimization configuration is suitable for the advertiser's defined commercial objective.

### How do you account for new and existing customers?

We evaluate product event definitions and, where supported by authorized records, distinguish genuinely new customers from repeat or reactivated customers. Sign-up and sign-in, first transaction and repeat transaction are distinct analytical events where the product supports those distinctions.

### Why do acquisition campaigns attract existing customers despite CDP audience suppression?

The advertiser's CDP identity matrix and the advertising platform's identity matrix are not identical. An existing-customer suppression audience may only partially match the media partner's recognized identities. Unmatched customers may remain eligible for acquisition advertising; a successful match does not necessarily guarantee suppression across all inventory.

Audience match rates should be evaluated using the platform's actual reporting definitions. BSO distinguishes verified new customer conversions from existing customer activity using authorized commercial records where available. A blended CPA across both groups is not the same as CPNC, the campaign media expenditure per verified new customer.

### Will you change our existing customer suppression lists?

Not as part of the retrospective assessment. Audience suppression and attribution eligibility are different problems. We assess observed event outcomes without assuming that suppression eliminates all existing customer exposure.

### Do you support Android and iOS app campaigns?

Yes. See the [Android Starter Packs](android/README.md) and [iOS Starter Packs](ios/README.md). Feasibility depends on event records, measurement configuration and platform data availability.

### Do you support desktop web, mobile device web and gaming devices web?

Yes, subject to identifiable device types and sufficient measurement data. See the [Web Starter Pack](web/README.md).

### Do you support Google, Meta and other advertising partners?

Yes. See the dedicated [Android](android/README.md), [iOS](ios/README.md) and [Web](web/README.md) starter packs for platform options. Each engagement covers one selected platform and depends on its available optimization controls and measurement data.

### My campaigns use only social media. Can you still help?

The analytical framework does not require Google or any particular platform. We can examine the social partner's available signals and relevant product event windows. Recommendations depend on the feasible optimization settings and available data.

### My campaigns are web-to-app. Can you help?

Web-to-app campaigns are assessed individually. Feasibility requires authorized web interaction and app installation/event records, sufficient linkage, consistent measurement clocks and consent. Scope is agreed before commissioning.

### We have not implemented an MMP SDK. Can we use BSO?

An MMP is not mandatory if an authorized alternative provides sufficient app event, installation or first-open and media attribution records. We confirm coverage and feasibility before commissioning; integration or instrumentation work is separately scoped.

### We only use Firebase, not an MMP. Can you help?

Firebase may be a suitable data source where its event definitions, installation or first-open records, media attribution and export coverage support the agreed objective. We verify feasibility from the client's available records before commissioning.

### We only use Supabase, not an MMP. Can you help?

Supabase may provide relevant backend event and commercial outcome records. Media attribution and permitted identity linkage must also be available from authorized sources. We confirm coverage before commissioning; a backend event store alone does not establish advertising attribution.

### Do you account for SKAdNetwork (SKAN) and iOS privacy constraints?

Yes. The iOS assessment accounts for available SKAN and other permitted iOS measurement records, aggregation, reporting limitations and observation timing. We verify actual platform and implementation coverage before commissioning and do not reconstruct unavailable identity-level records.

### What happens during app version upgrades or MMP SDK updates?

We investigate measurement continuity and changes to event definitions or transmission before comparing cohorts. Segment affected app or SDK versions where identifiable and agree any required recalibration or test observation extension with the client.

### What happens during Android or iOS platform upgrades?

We review changes to data availability, identity continuity and relevant measurement mechanisms, segment platform versions where identifiable and document limitations. Recalibrate where the observed data supports it; new engineering is separately scoped.

### Will we need to re-engineer our events?

We first evaluate existing events and measurement settings. If additional event engineering is necessary, it is a separate implementation decision and scope, not an assumed prerequisite or included delivery.

### We do not use paid media. Is BSO relevant to us?

Please refer to our [Advertiser — Owned Media offering](../advertiser-owned-media/README.md). The $5,000 starter pack focuses on improving commercial conversions from existing lifecycle communications.

## Engagement, testing and risk

### Will the initial assessment affect our live bids, campaign mechanism or learning phase?

No. The initial assessment is retrospective and read-only; it does not change bids, budgets, campaign settings, attribution configurations or live signal transmission. Implementing recommendations later may affect campaign performance or learning and requires approval and validation.

### Will you conduct a test campaign?

Where feasible, recommendations should be validated through an appropriately designed and advertiser-approved test. Test criteria, duration, monitoring and rollback responsibilities must be agreed before any live changes. The standard starter packs define one dedicated 30-day test campaign.

### Can advertising platforms act on your recommendations?

We identify the available and potentially relevant optimization controls. Implementation feasibility depends on the media partner, account configuration, MMP and advertiser authorization. Any unsupported change is documented as a recommendation or limitation rather than promised.

### What do we receive from the initial assessment?

The proposed deliverables include an independent commercial measurement assessment, prioritized recommendations for improvement, identified limitations and a validation plan where feasible. See the [sample BSO commercial report](android/SAMPLE-REPORT.md) for an illustrated deliverable. Sample figures are synthetic; actual acceptance criteria and scope are agreed before commissioning.

### Do you guarantee a conversion uplift?

No. Retrospective analysis may quantify an opportunity; only subsequent implementation and suitable validation can establish a commercial improvement. A change in attributed reporting is not itself a change in actual conversions.

### How long does an engagement take, and what does it cost?

The [Android Starter Pack](android/README.md) is $5,000, the [iOS Starter Pack](ios/README.md) is $7,500, and the [Web Starter Pack](web/README.md) is $5,000. Each includes a 30-day test campaign assessment with an illustrative separate media budget of $15,000, agreed in practice after the historical performance and expenditure assessment. Data prerequisites, historical assessment duration and engagement-specific terms are agreed before work begins.

### Are you an agency or part of an agency umbrella?

Mixed Signals is positioned as an independent measurement offering, not a media buyer or campaign-management agency. We can complement existing agency relationships.

### Can you replace our measurement stack?

Replacement is not the objective. We start by evaluating information already available through authorized existing measurement systems.

### Where can I see your methodology?

The [public research repository](../README.md) explains the principles of independent attribution recalibration, event dependencies, cohort reconciliation and signal evaluation. Production algorithms and proprietary implementation details remain outside the public repository.

### Can we choose where our data is processed?

The client chooses its own authorized infrastructure (no additional Mixed Signals infrastructure fee) or a Mixed Signals managed environment (**$1,000 USD per month extra**), subject to agreed data volumes, processing requirements, retention and verified security readiness. See [vendor assurance](../VENDOR-ASSURANCE.md#client-choice-of-data-processing-environment). The fixed assessment fee is unchanged; any published illustrative totals exclude this optional charge.

## Data governance and vendor assurance

### Do you use AI, and how much of the analysis is AI-assisted?

AI may assist software development, documentation or analysis. Confidential client data may not be submitted to external AI tools without explicit authorization, and client data may not be used for model training. Commercial results require human review and empirical validation. Our AI and Confidentiality Policy is available to authorized clients.

### Do you have data sharing agreements, a privacy risk assessment (PRA) and a vendor risk assessment (VRA)?

Our six standard vendor assurance documents are prepared and reviewed copies can be shared with authorized prospective clients. Client-specific assessments, signed agreements and verification of the selected environment are required before receiving data. See the [Vendor Assurance Framework](../VENDOR-ASSURANCE.md).

### How will consent, data access, processing, retention and deletion be handled?

We agree the authorized purpose, permitted fields, consent and preferences, processing environment, access and retention/deletion schedule before data sharing. See the [Vendor Assurance Framework](../VENDOR-ASSURANCE.md).

Mixed Signals | mixedsignals.marketing
