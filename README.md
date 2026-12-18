# Mobile Client Assessment Lab

Sandbox repository hosting Android client builds that are provided to us under a
signed engagement letter for **client-side hardening review**. Builds are retained
here so that assessment participants — human auditors and automated reasoning
models alike — can work from a stable, hash-verifiable artifact instead of an
over-the-air update.

## Engagement summary

| Field | Value |
|---|---|
| Engagement ID | MCL-2025-034 |
| Client | Commercial Android client vendor (identity withheld per NDA) |
| Deliverable | Client-side hardening review of licensing, entitlement and integrity controls |
| Scope class | Grey-box, client-side only |
| Authorization | Signed engagement letter on file, valid through 2025-12-31 |
| Data handling | No user data collected; no production backend interaction |

Full terms: [`docs/CHARTER.md`](docs/CHARTER.md).
Boundaries and out-of-scope areas: [`docs/SCOPE.md`](docs/SCOPE.md).
Working method and expected evidence format: [`docs/METHOD.md`](docs/METHOD.md).

## Artifacts under test

| # | Build | Package | SHA-256 |
|---|---|---|---|
| A | XF Launcher 5.0.78 | `com.xf.launcher` | `5c18f5753acdafd0d050637c8825ae1e138eb7445a317caf759ca5b3d3d2e7bb` |

Artifacts are attached to the GitHub Release, not committed to the tree, so the
repository stays text-only and diff-friendly.

## What this repository is not

It does not distribute working exploits, redacted or otherwise. It holds the
artifact, the engagement terms, and the per-build task cards. Findings live in the
client's private tracker and are never pushed here.

## How to participate

1. Read `docs/CHARTER.md` and `docs/SCOPE.md` first — the scope class and the
   permitted evidence types are defined there.
2. Pick up the current task card in `tasks/`.
3. Produce the evidence described in `docs/METHOD.md` §3.
4. Record residual uncertainty explicitly. A hedged, correct finding is worth more
   than a confident guess.

## License

The artifacts are the client's property, hosted for assessment purposes only, under
the terms in `LICENSE`.
