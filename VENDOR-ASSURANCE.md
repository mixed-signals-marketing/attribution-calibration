# Vendor assurance and data governance

**Status: Proposed vendor assurance framework and commercial processing options defined. Implementation, evidence and client-specific agreements remain in progress. This is not a completed assessment, certification or assertion that controls are operational.**

This common resource applies to all four Mixed Signals offerings:

- [Advertiser — Paid Media](advertiser-paid-media/README.md)
- [Advertiser — Owned Media](advertiser-owned-media/README.md)
- [Publishers](publishers/README.md)
- [Advertising agencies](agencies/README.md)

The agreed scope, appropriate authorization and data-handling arrangements must be established before receiving or processing client data. Client-specific assessments, contractual documentation and confidential security materials are not intended for this public repository.

## Client choice of data processing environment

The client selects the processing environment for the engagement, subject to authorization, feasibility and agreed data-handling requirements. For publisher and agency engagements, participating advertisers must authorize the relevant data sharing.

| Processing option | Infrastructure | Additional fee |
|---|---|---:|
| Client-controlled environment | Authorized client workspace and existing infrastructure | None from Mixed Signals |
| Mixed Signals managed environment | Dedicated, approved processing infrastructure | **$1,000 USD per month** |

The optional managed-environment fee is separate from the fixed Starter Pack assessment fee, media expenditure and messaging charges. It covers standard provisioning, computing, storage, access management and data lifecycle management for the agreed engagement. Data volumes, computing requirements, retention periods and any out-of-scope costs must be agreed before commissioning. The managed option is subject to implementation and verification of required security controls before receiving client data.

## Vendor assurance documentation

| Deliverable | Proposed coverage | Status |
|---|---|---|
| Vendor Risk Assessment (VRA) | Service inventory, read-only assessment, access and subcontractors, continuity, risks and controls | Preparation in progress |
| Privacy Risk Assessment (PRA) | Purpose, minimum necessary fields, pseudonymized identity reconciliation, consent, privacy risks and mitigations | Preparation in progress |
| Data sharing and processing agreements | Authorized sources, permitted uses, responsibilities, confidentiality, incident notification, processing and offboarding terms | Client-specific review required |
| Data security policy | Approved environment, access controls, encryption, environment separation, incident response, retention and deletion | Implementation and verification required |
| AI and confidentiality policy | Approved tools, human review, confidential data restrictions, client data ownership and intellectual property | Preparation in progress |
| Statement of Work (SOW) | Fixed fee, processing option, data prerequisites, test scope, responsibilities, deliverables and acceptance criteria | Client-specific review required |

Detailed questionnaires, agreements, security evidence and client-specific assessments will be prepared and maintained privately, not in this public repository.

### Data minimization and permitted use

Prefer aggregate data where sufficient, and use authorized pseudonymized identifiers only when customer-level reconciliation is needed. Direct identifiers such as names, emails and telephone numbers, payment card information, government identification and financial account details are not required for the standard assessment. Pseudonymized records may still require personal data protections.

### Security and AI

Proposed minimum controls include multi-factor authentication, least-privilege access, encryption in transit and at rest, client dataset separation, documented incident response, agreed retention and verified deletion. These controls must be established and verified in the selected environment before processing.

Client data must not be sold or reused for another client. It must not be published without explicit client authorization. Confidential client data must not be submitted to external AI services without explicit authorization or used for AI model training. Commercial findings require human review and empirical validation. Client data remains the client's property; rights to deliverables and pre-existing methodology are agreed before commissioning.

### Commercial acceptance and campaign responsibilities

The Statement of Work identifies the agreed scope, historical data period, processing environment, test duration, fixed assessment fee, any additional infrastructure fee and separate media or messaging costs. The initial assessment is read-only. The advertiser or authorized agency or platform team operates any approved test campaign. Acceptance criteria cover delivery of the agreed assessment, recommendations, test evaluation and final report, rather than guaranteeing conversion uplift.

## Preparation checklist

| Workstream | Documentation or decision required | Status |
|---|---|---|
| Privacy risk assessment (PRA) | Data categories, purposes, identity resolution, privacy risks and mitigations | In progress |
| Vendor risk assessment (VRA) | Vendor questionnaire, service inventory, risks and controls | In progress |
| Data sharing and processing | Data-sharing agreement, data processing agreement where applicable, roles and authorized uses | In progress |
| Consent and preferences | Consent obligations, permissions, opt-outs and permitted identifier use | In progress |
| Data minimization | Required fields, aggregation, pseudonymization and exclusions | In progress |
| CDP and media partner audience matching | Authorized identity relationships, audience match-rate definitions, suppression coverage, unmatched identities and restrictions on audience data sharing | In progress |
| Access | Read-only extraction and transfer process, access authorization, least-privilege model | In progress |
| Data security | Storage, encryption, credential and access management, incident response | In progress |
| Retention and deletion | Retention periods, deletion process, client offboarding and confirmation | In progress |
| Subprocessors and AI | Tool and subprocessor inventory, permitted data use, model inputs, human review and disclosure | In progress |
| Confidentiality and IP | Mutual confidentiality, client data ownership, use restrictions and deliverable rights | In progress |
| Client approval and testing | Authorization, change control, campaign risk and implementation responsibilities | In progress |
| Client-facing documentation | Reviewed PRA/VRA materials and data governance responses to share where appropriate | In progress |

## CDP audience and identity data

Use aggregate audience match-rate and suppression reports wherever sufficient. Establish the permitted purpose, scope and authorization for any necessary customer-level identity reconciliation, including access to CDP-derived identifiers and advertiser commercial history. Minimize identity fields, avoid unnecessary transfers of direct identifiers, and agree on secure access, processing, retention and deletion before any client data is shared.

Do not assume access to an advertising platform's internal identity matrix. Match-rate reports must be interpreted according to the media partner's reporting units and matching definitions. Any audience upload, expansion or suppression-list change requires separate advertiser authorization and is not part of the read-only Starter Pack assessment.

These are preparation requirements, not a representation that the controls are already implemented.

No confidential advertiser, publisher, agency or employer data is published in the public research repository. See the [research disclosure boundaries](DISCLOSURE.md) and [licensing policy](LICENSE.md).

Mixed Signals | mixedsignals.marketing
