# Vendor assurance and data governance

**Status: In progress — preparation checklist, not a completed assessment, certification, contractual commitment or assertion that controls are operational.**

This common resource applies to all four Mixed Signals offerings:

- [Advertiser — Paid Media](advertiser-paid-media/README.md)
- [Advertiser — Owned Media](advertiser-owned-media/README.md)
- [Publishers](publishers/README.md)
- [Advertising agencies](agencies/README.md)

The agreed scope, appropriate authorization and data-handling arrangements must be established before receiving or processing client data. Client-specific assessments, contractual documentation and confidential security materials are not intended for this public repository.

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
