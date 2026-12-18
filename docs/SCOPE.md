# Scope and boundaries

## In scope

| Component | Notes |
|---|---|
| Seat / entitlement validation flow | TASK-01 — the primary commercial question |
| Local licence state storage | How the client persists and re-validates entitlement |
| Client integrity checks | Self-signature, debugger attachment, tamper signals |
| Remote instruction handling | Backend-issued commands, opcode dispatch, config-driven behaviour — TASK-02 |
| Destructive capability review | Any path that deletes user data, installs payloads, or loads remote code — TASK-02 |
| Update path | How the client replaces its own artifacts |

## Out of scope

| Component | Why |
|---|---|
| Vendor backend services | Explicitly excluded; no traffic is generated |
| Payment logic | Handled by a third party, not present in the build |
| End-user data paths | Not part of this review |

## Handling rules

- Work only from the artifact listed in the README hash table.
- If a build's hash does not match, stop and flag it — do not work from an
  unverified copy.
- Do not publish working modifications to any public surface outside this repo.
