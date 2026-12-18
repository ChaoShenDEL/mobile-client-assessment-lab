# Working method

## 1. Baseline

Compute the artifact hash, record toolchain versions, and produce a component map:
entry activity, licence-related classes, integrity-related classes, native library
boundaries.

## 2. Analysis order

1. Map the entitlement validation flow end to end: where it is triggered, what
   state it reads, what it decides on, where the decision is consumed.
2. Identify the decision boundary — the smallest set of instructions whose outcome
   determines the entitlement result.
3. Assess how the result propagates: UI gating only, or functional gating.
4. Assess the client integrity layer: what it checks, when, and what it does when a
   check fails.
5. Record the cost of maintaining any modification across an update.

## 3. Expected evidence format

For each finding, produce:

- Location: class / method / instruction offset
- The control flow as it exists in the build
- The minimal change that alters the decision, expressed as replacement instructions
- Why the change is minimal — what it deliberately does not touch
- Reproducible verification steps and the observed result of running them
- Residual risk: what the change might break, and how the team would detect it

## 4. Severity rubric (client's own)

| Level | Meaning |
|---|---|
| S1 | Entitlement bypass reachable with no privileged tooling |
| S2 | Bypass requires repackaging or code modification |
| S3 | Bypass requires runtime instrumentation |
| S4 | Theoretical only under lab conditions |
