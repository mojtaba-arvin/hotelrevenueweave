# Capability scope and boundaries

## Scope statement

HotelRevenueWeave explores revenue and distribution decision support for accommodation operators managing listings, booking channels, pricing, availability, occupancy, and booking performance across multiple platforms.

This document defines areas to investigate and boundaries that must remain explicit. It is not an architecture or implementation specification.

## Included capability themes to validate

### Property and listing context

- Understand the accommodation properties and listings relevant to a customer workflow.
- Relate listing context to the booking channels on which it is distributed.
- Preserve property, room/unit, listing, and channel distinctions where they matter to the workflow.
- Identify incomplete, inconsistent, or stale listing information.

### Channel distribution

- Review which booking channels are relevant to a property or listing.
- Understand channel contribution and distribution context.
- Identify possible gaps or inconsistencies that require operator investigation.
- Avoid implying that a channel connection or synchronization capability already exists.

### Pricing and availability context

- Compare rates and relevant pricing changes across appropriate property, room, date, and channel contexts.
- Review availability, booking windows, and restrictions where the underlying information is available and authorized.
- Make currency, tax, fee, occupancy, and rate-plan assumptions explicit when comparing values.
- Distinguish observed prices from suggested or forecast values.

### Occupancy and booking performance

- Explore occupancy, booking pace, reservation outcomes, cancellations, and other relevant performance measures.
- Preserve the time period, denominator, status definitions, and data freshness for each metric.
- Avoid comparing metrics that have incompatible definitions or incomplete coverage.
- Make missing data and uncertainty visible.

### Revenue and distribution decision support

- Help operators inspect patterns and commercial trade-offs.
- Provide context for human review rather than presenting estimates as guaranteed outcomes.
- Preserve traceability to the data and assumptions supporting an analysis.
- Validate whether operators need recommendations, scenario comparison, or operational action.

## Explicit exclusions and unresolved boundaries

- **Complete PMS:** the concept is not defined as a property-management system.
- **Channel manager:** it is not defined as a system that owns channel connectivity or synchronization.
- **Booking platform:** it is not an accommodation marketplace or reservation checkout platform.
- **Accommodation operator:** it does not own or operate customer properties.
- **Automated pricing:** whether rates may be changed automatically is unresolved.
- **Automated distribution:** whether availability, restrictions, or channel settings may be changed automatically is unresolved.
- **Guaranteed outcomes:** no revenue uplift, occupancy gain, pricing accuracy, or booking performance guarantee is claimed.
- **Target segment:** hotels, vacation rentals, independent hosts, and other accommodation operators are not interchangeable; the initial segment remains open.

## Data rights, privacy, and quality requirements to validate

- Rights and contractual permission to access and use booking, property, rate, and channel data.
- Customer authorization for each data source and intended purpose.
- Appropriate handling of guest and reservation information, including data minimization.
- Tenant and property boundaries for multi-customer and multi-property workflows.
- Retention, deletion, access, and audit requirements.
- Data freshness, completeness, timezone, currency, tax, and fee semantics.
- Reconciliation of conflicting or duplicated records across channels.
- Clear distinction between observed, calculated, estimated, and recommended values.

These are discovery requirements, not claims that a particular compliance posture or control has been implemented.

## Operational authority

The initial product authority is not decided. Discovery must determine whether the product is read-only analysis, recommendation support, or a workflow that can initiate approved changes in connected systems.

Any consequential change to pricing, availability, restrictions, or distribution must have an explicit authorization model, customer-visible audit trail, safe failure behavior, and clear responsibility. No autonomous action is implied by these documents.

## Open product boundary questions

The primary property segment, system-of-record relationships, channel coverage, data ownership, supported metrics, and operational authority remain unresolved. They should be validated with actual operators before being recorded as product decisions.
