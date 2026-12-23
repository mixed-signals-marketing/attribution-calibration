# Chapter 04 — Measurement Clocks

Mixed Signals — Attribution, Audited

Event timestamps establish chronology. Chronology establishes event dependencies. Event dependencies govern attribution eligibility.

## Contents

- [4.1 — Timestamps as the foundation of measurement](#41--timestamps-as-the-foundation-of-measurement)
- [4.2 — The media interaction clock](#42--the-media-interaction-clock)
- [4.3 — The application installation and first-open clock](#43--the-application-installation-and-first-open-clock)
- [4.4 — The upstream product event clock](#44--the-upstream-product-event-clock)
- [4.5 — The downstream product event clock](#45--the-downstream-product-event-clock)
- [4.6 — Temporal continuity and attribution eligibility](#46--temporal-continuity-and-attribution-eligibility)

## 4.1 — Timestamps as the foundation of measurement

Commercial conversions represent a sequence of customer interactions with a commercial product. Media interactions, application installations, upstream product events and downstream commercial conversions have distinct timestamps. These timestamps establish the chronology required for independent attribution evaluation.

Contemporary measurement platforms, including mobile measurement partners and enterprise analytics platforms, make extensive timestamped event data available, subject to their collection and reporting capabilities. Availability does not automatically translate into analytical utilization. Aggregated reporting serves legitimate purposes but can conceal event-level temporal relationships.

The opportunity is not necessarily to collect more data, but to extract greater commercial value from existing measurement infrastructure.

**A measurement window has no analytical meaning unless its originating event is explicitly defined.**

## 4.2 — The media interaction clock

Impressions and clicks establish distinct temporal reference points and should be evaluated independently. The following synthetic examples represent separate customer journeys.

### Paid social

| Event | Timestamp | Elapsed time from impression |
|---|---|---:|
| Social impression | Monday 09:00 | 0 |
| Social click | Monday 18:00 | 9h |
| App installed | Tuesday 09:00 | 24h |
| Registration completed | Tuesday 14:00 | 29h |
| Transfer completed | Thursday 14:00 | 77h |

Impression-to-install: 24h. Click-to-install: 15h. Install-to-registration: 5h. Registration-to-transfer: 48h.

### Paid search

| Event | Timestamp | Elapsed time from click |
|---|---|---:|
| Search click | Tuesday 10:00 | 0 |
| App installed | Tuesday 10:10 | 10m |
| Registration completed | Tuesday 14:00 | 4h |
| Transfer completed | Thursday 14:00 | 52h |

Click-to-install: 10m. Install-to-registration: 3h 50m. Registration-to-transfer: 48h.

In an install-based attribution framework, installation credit is evaluated against the applicable media-to-install attribution windows and credit allocation rules. Neither example assigns credit because those rules have not been specified. Installation attribution does not independently validate subsequent commercial conversion attribution.

Media interaction type, source, timestamp, campaign identifier and interaction or linkable customer identifiers, where available and permitted, support reconciliation. Missing data must be acknowledged.

**The media interaction clock begins with the recorded media interaction, not with installation or conversion.**

## 4.3 — The application installation and first-open clock

Actual installation, first application open and receipt of an installation event are distinct measurement reference points. A measurement platform may use first open as its installation reference; the applicable event definition must be documented.

| Event | Illustrative timestamp |
|---|---|
| Paid media click | Monday 09:00:00 |
| Application installed | Monday 09:05:00 |
| First application open | Monday 18:00:00 |
| MMP receives installation event | Monday 18:00:02 |
| Registration completed | Monday 18:30:00 |

Actual installation to first open: 8h 55m. First open to event receipt: 2 seconds. First open to registration completion: 30m.

Customer behavior and technical transmission latency must not be conflated. Actual installation timestamps may not be available in every measurement environment. Application installation also does not establish new commercial customer status.

Unexpected measurement findings should be investigated rather than automatically interpreted as measurement platform failures.

**Unexpected measurement findings should be treated as opportunities for commercial improvement, not as reasons to restrict analytical investigation.**

## 4.4 — The upstream product event clock

Upstream events establish mandatory prerequisites for subsequent commercial activity. Where a downstream event requires upstream completion, the prerequisite timestamps and chronology must be established before downstream attribution eligibility can be independently validated.

Consider a new remittance prospect:

| Event | Timestamp | Elapsed time from previous event |
|---|---|---:|
| Paid search click | Monday 08:50 | — |
| App installed | Monday 09:00 | 10m |
| U1 — Registration started | Monday 09:10 | 10m |
| U2 — KYC started | Monday 09:20 | 10m |
| U3 — KYC completed | Tuesday 11:00 | 25h 40m |
| U4 — Registration completed | Tuesday 11:05 | 5m |

Install-to-registration completion is 26h 05m. The interval between KYC initiation and completion accounts for approximately 98.4% of that elapsed time. This identifies where time was spent, not the cause of the delay.

The mandatory upstream completion timestamp establishes the reference point for subsequent downstream measurement in this journey.

**Upstream event chronology is a prerequisite for validating event-dependent downstream attribution.**

## 4.5 — The downstream product event clock

Continuing the same illustrative remittance journey:

| Event | Timestamp | Elapsed time from upstream completion |
|---|---|---:|
| U4 — Registration completed | Tuesday 11:05 | 0 |
| D1 — Transfer started | Wednesday 14:00 | 26h 55m |
| D2 — Receiver added | Wednesday 14:05 | 27h |
| D3 — Transfer reviewed | Wednesday 14:08 | 27h 03m |
| D4 — Transfer completed | Wednesday 14:10 | 27h 05m |

| Measurement interval | Duration |
|---|---:|
| Media click to installation | 10m |
| Installation to registration completion | 26h 05m |
| Registration completion to transfer completion | 27h 05m |
| Installation to transfer completion | 53h 10m |
| Media click to transfer completion | 53h 20m |

The downstream clock in this example begins at actual mandatory upstream completion, not at the expiration of an upstream attribution window. Upstream completion establishes a measurement reference point; it does not automatically confer downstream attribution credit.

For existing customers, mandatory prerequisites may have been satisfied historically. The applicable product and customer classification must determine the relevant event sequence.

**The downstream measurement clock must respect the actual completion timestamp of its mandatory upstream prerequisite.**

## 4.6 — Temporal continuity and attribution eligibility

The relationship between upstream and downstream events must be evaluated using reconciled customer identities, event definitions, timestamps and applicable product dependencies.

| Scenario | Mandatory upstream completion | Downstream completion | Evaluation |
|---|---|---|---|
| A | Verified before downstream event | Verified | Evaluate applicable attribution rules |
| B | Not completed | Not completed | No completed downstream conversion to attribute |
| C | Record missing | Verified | Unresolved; reconcile prerequisite |
| D | Recorded after downstream completion | Verified | Investigate chronological inconsistency |

A missing event record is not proof that the event did not occur. Where a prerequisite cannot be established, independent validation remains unresolved. Timestamps must use comparable time references and distinguish occurrence from reporting where relevant.

All examples in this chapter are synthetic. Event chronology establishes a basis for eligibility evaluation, not causal contribution or automatic attribution credit. Data availability, identity reconciliation and empirical validation constrain the conclusions.

Chapter 05 develops event dependency rules. Chapter 06 develops attribution window calibration. Conversion signal selection, customer-specific optimization latency, conversion value, signal frequency and optimization efficiency are reserved for Chapter 09.

**Without timestamps, there is no verifiable chronology. Without verifiable chronology, there is no defensible event-dependent attribution.**

---

Customer-centric marketing deserves customer-centric measurement.

**Measure first. Attribute second. Optimize third.**

Mixed Signals | mixedsignals.marketing
