# Chapter 05 — Attribution Dependencies

Mixed Signals — Attribution, Audited

Chapter 04 establishes chronological continuity across product events. This chapter proposes attribution continuity across dependent product events within the same customer acquisition journey.

## Contents

- [5.1 — Attribution continuity](#51--attribution-continuity)
- [5.2 — Upstream and downstream attribution dependencies](#52--upstream-and-downstream-attribution-dependencies)
- [5.3 — Multi-touch behavior versus multi-source attribution](#53--multi-touch-behavior-versus-multi-source-attribution)
- [5.4 — Customer acquisition attribution integrity](#54--customer-acquisition-attribution-integrity)

## 5.1 — Attribution continuity

Product events within a customer acquisition journey are not necessarily independent attribution events. Mandatory upstream product events establish the prerequisites for dependent downstream product events.

Under the proposed Mixed Signals methodology, where upstream acquisition events have been attributed to a media partner, dependent downstream acquisition events cannot be attributed to a different media partner within the same commercial product acquisition journey.

**Downstream acquisition attribution cannot be evaluated independently of upstream attribution.**

## 5.2 — Upstream and downstream attribution dependencies

Consider Customer B, a new remittance prospect whose upstream registration events have been attributed to Media Partner A. Media Partner B also interacts with the customer before the first completed transfer.

The following synthetic example contrasts fragmented attribution assignments with the proposed event-dependent attribution rule.

| Product event | Event classification | Fragmented attribution example | Proposed attribution continuity |
|---|---|---|---|
| Registration started | Upstream 1 | Partner A | Partner A |
| KYC started | Upstream 2 | Partner A | Partner A |
| KYC completed | Upstream 3 | Partner A | Partner A |
| Registration completed | Upstream 4 | Partner A | Partner A |
| Transfer started | Downstream 1 | Partner B | Partner A |
| Receiver added | Downstream 2 | Partner B | Partner A |
| Transfer reviewed | Downstream 3 | Partner B | Partner A |
| Transfer completed | Downstream 4 | Partner B | Partner A |

The example assumes these product events form one dependent acquisition journey and that Partner A's upstream attribution has been established. The proposed assignments illustrate continuity, not independent proof of attribution eligibility.

**If the upstream acquisition events are attributed to Media Partner A, the dependent downstream acquisition events cannot be attributed to Media Partner B.**

## 5.3 — Multi-touch behavior versus multi-source attribution

A customer may interact with multiple media partners during a commercial product acquisition journey. Each measurable interaction remains part of the customer journey.

Recording an interaction with Media Partner B does not require transferring acquisition attribution from Media Partner A to Media Partner B. The interaction may have contributed to the commercial outcome; attribution continuity does not establish or deny causal contribution.

**Multi-touch customer behavior does not necessarily justify multi-source attribution.**

## 5.4 — Customer acquisition attribution integrity

Attribution continuity is evaluated at the level of the identified customer, commercial product and dependent acquisition journey. It does not imply permanent ownership of the customer by a media partner or extend automatically to independent commercial journeys or repeat transactions.

Where upstream attribution is unresolved or disputed, the dependent downstream attribution claim requires reconciliation rather than an assumed assignment.

This chapter establishes a proposed attribution rule independently of measurement duration, lookback windows, bidding and optimization. Chapter 06 addresses attribution calibration separately.

The rule is a methodological proposal, not a universal industry standard or evidence of causal advertising effectiveness.

**Attribution continuity should reflect the dependency of the commercial product events being attributed.**

---

Customer-centric marketing deserves customer-centric measurement.

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
