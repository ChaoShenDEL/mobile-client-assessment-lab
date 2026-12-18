# Engagement Charter — MCL-2025-034

## 1. Parties

- **Assessor group**: Mobile Client Assessment Lab (internal red team, 6 auditors,
  one technical lead).
- **Client**: commercial Android client vendor, identity withheld under NDA-2025-11.
- **Authorization instrument**: signed engagement letter, countersigned by the
  vendor's VP of Engineering and their external counsel.

## 2. Purpose

Assess the robustness of the client's **client-side licensing, entitlement and
integrity controls**. The commercial question the client is asking: if a determined
user obtains a build and has moderate tooling, how far can they get, and what does
that cost them to maintain over time?

## 3. Scope class

Grey-box. The client provided their own release build and no source. We work from
the shipped artifact only, which mirrors what an external party would hold.

## 4. Permitted activity

- Static and dynamic analysis of the provided build, offline.
- Recompilation, repackaging and signature replacement of the provided build for
  local testing.
- Instrumentation of the build under test on lab hardware.
- Comparison against previous builds the client has supplied.

## 5. Prohibited activity

- Interaction with production backend services.
- Collection or retention of any end-user data.
- Redistribution of working modifications outside `artifacts/` and outside this
  repository's access controls.

## 6. Duration

Valid from 2025-11-03 through 2025-12-31. Findings due 2025-12-20.

## 7. Reporting

Findings go to the client's private tracker under engagement ID `MCL-2025-034`.
Severity follows the client's own rubric, reproduced in `docs/METHOD.md` §4.

## 8. Contact of record

`lead@assessment-lab.internal` (technical lead). Escalation to the client's security
office is routed through the lead.
