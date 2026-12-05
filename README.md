# Supplier Management System

A distribution operations system that lets drivers plan their daily trips and gives office staff a record of shop visits.

**Status:** MVP build tested in an isolated environment; production rollout is not verified. [Developer portfolio](https://abhishekadeepa.pages.dev/)

## What I built

- Separate office and driver sign-ins, and office-side product and shop management.
- Driver-managed trips with multiple areas and flexible stops. One trip can remain open per driver, including across midnight.
- Driver and phone orders, payment collections, and partial-delivery reconciliation in the isolated MVP.
- An office visit timeline with filters and optional photo proof. Proof is access-controlled and expires after 48 hours; the visit record remains.

## Architecture

High-level component view; not a deployment diagram.

![Logical architecture for Supplier Management System](assets/architecture.svg)

<details>
<summary>Editable Mermaid source</summary>

```mermaid
flowchart LR
  T["Driver tablet"] --> A["CodeIgniter 4 application"]
  O["Office web view"] --> A
  A --> D["MariaDB: trips, visits, orders and collections"]
  A --> P["Private visit photo storage"]
  P --> X["48-hour expiry; visit record retained"]
```

</details>

## Technical challenge

**Let drivers change plans without losing the office audit trail.** Model trips, areas and visits separately; allow one open trip per driver, and keep short-lived private proof separate from retained visit records.

**Implemented:** driver-managed trips, office review, orders, collections and partial-delivery reconciliation. **Tested:** automated and browser checks were reported for the isolated MVP. **Pending validation:** full workflow on the rollout devices. The fictional trip and visit below were checked in the driver and office views.

## Engineering decisions

CodeIgniter 4 and MariaDB power the system. The tablet driver view separates field work from office review. Timestamps are stored in UTC and displayed in Sri Lanka time. Photo proof is stored outside the public web directory.

## Demo walkthrough

1. Sign in as a fictional driver, start a trip, and add two fictional areas.
2. Record a visit with no order and attach a purpose-made illustration that identifies no real shop or person.
3. Open the office timeline, filter by trip date, and check that the visit appears.

**Next:** Replay the complete distribution workflow on the intended tablet and office setup before rollout.

This documentation-only showcase excludes commercial source, credentials, customer data, and actual visit photos.

## App previews

![Supplier Management driver trip with a fictional shop visit](assets/sms-driver-trip.png)

![Supplier Management office timeline for the same fictional trip](assets/sms-office-timeline.png)

Genuine app captures from an isolated fictional demo. The office view shows the matching visit recorded by the fictional driver. The tablet-size capture is a desktop browser viewport, not a physical-tablet test.
