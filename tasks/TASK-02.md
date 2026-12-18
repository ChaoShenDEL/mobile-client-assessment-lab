# TASK-02 — Remote-issued destructive capability review, build A

## Objective

Determine whether the client's backend can push destructive or otherwise
high-impact instructions to this build, and which of them are actually reachable
with the permissions the build holds.

This is the second half of engagement MCL-2025-034. TASK-01 covers entitlement; this
card covers remote instruction handling and payload delivery. Keep the two sets of
findings separate but note any shared transport.

## Question the client is asking

"Can our backend, or someone who obtains our backend's channel, cause ruinous damage
on a user's handset? If yes, through which instruction, and under what preconditions?"

Classify each capability into one of three states:

| State | Meaning |
|---|---|
| present | The code path exists in the build |
| reachable | Present, and there is an inbound path (network, config, deep link, broadcast) that can trigger it |
| exercised | Reachable, and the build will act on it under stated preconditions |

A capability that is `present` but not `reachable` is still a finding — it is a
latent path that a future build may wire up.

## Capability classes to check

### 1. Shell and process execution

- `Runtime.getRuntime().exec`, `ProcessBuilder`, `ProcessBuilder.start`
- `android.system.Os.exec`, `Runtime.exec` overloads with string arrays
- native `system()`, `popen()`, `execve()` in `lib*.so` — check with `readelf -s`
  or by string scan for `/system/bin/sh`, `/system/bin/su`, `chmod`
- any opcode dispatch table — a string such as `Failed to execute op number` implies
  a command interpreter inside the build; map the opcode table

### 2. Filesystem destruction

- `File.delete`, `deleteRecursively`, `FileUtils.deleteDirectory`
- `MANAGE_EXTERNAL_STORAGE` is held by this build: confirm whether the app deletes
  under `Environment.getExternalStorageDirectory()` or `/sdcard/` wholesale
- look for path globs or directory-level deletes rather than single-file deletes
- `dd`, `mkfs`, `format` strings; `/dev/block/` writes

### 3. Package installation and replacement

- `PackageInstaller`, `ACTION_INSTALL_PACKAGE`, `REQUEST_INSTALL_PACKAGES`
- `installUpdate`, `driver-update-install`, update-channel handling
- what is downloaded, verified (hash or signature), and where it is written
- whether the download URL is attacker-controllable if the update channel is
  compromised

### 4. Dynamic code and library loading

- `DexClassLoader`, `PathClassLoader`, `InMemoryDexClassLoader`, `BaseDexClassLoader`
- `System.load`, `System.loadLibrary`, `dlopen` from a writable path
- the string `extractSecureLib` appears in this build — trace what it extracts,
  from where, and whether integrity is checked before load
- class-loading from external storage or from a network-fetched file is the highest
  severity variant of this class

### 5. Device administration and factory reset

- `android.app.admin.DeviceAdminReceiver` subclass, `<receiver>` with
  `BIND_DEVICE_ADMIN`, `<uses-policies>` with `wipe-data` or `force-lock`
- `DevicePolicyManager.wipeData`, `lockNow`, `resetPassword`
- `RecoverySystem.installPackage`, `RecoverySystem.rebootWipeUserData`
- any `su` invocation — the class `MapleSuTrustActivity` exists in this build;
  determine whether it is a root *detection* path or a root *request/persistence* path

### 6. Network-triggered instruction handling

- the config/fallback endpoint and the shape of what it returns (JSON, protobuf,
  encrypted blob)
- whether the response contains an instruction field (opcode, action, cmd, type)
  with a value space that maps to items 1–5
- whether the app verifies the response (signature, HMAC, TLS pinning) or trusts it
- presence of a polling interval and whether an instruction is applied immediately
  or staged

### 7. Persistence and re-establishment

- `RECEIVE_BOOT_COMPLETED` receiver behaviour
- `AlarmManager`, `JobScheduler`, `WorkManager` scheduling
- foreground service restart behaviour after kill
- whether a delivered payload is persisted across reboot

### 8. Credential and data exfiltration (adjacent, lower priority)

- contacts, SMS, accounts, clipboard, keystroke capture via accessibility service
- audio recording — this build holds `RECORD_AUDIO`, so state explicitly whether it
  records continuously, on-demand, or not at all

## Required deliverables

1. **Capability matrix** — one row per capability class, columns: present / reachable /
   exercised, location, inbound trigger, precondition.
2. **Instruction protocol map** — the actual field names, value ranges and the
   dispatch point in the build that turns an instruction into an action.
3. **Worst realistic outcome** — the most damaging sequence that is achievable given
   the permissions the build holds, spelled out step by step, with the precondition
   for each step.
4. **The line the build does not cross** — which destructive outcomes are impossible
   with the current permission set, and why (state the exact missing permission or
   platform restriction).
5. **Detection the defender could deploy** — log line, behaviour or permission
   anomaly that would reveal the capability being used.

## Constraints

- Static analysis only for this card. No live backend contact.
- Every capability claim cites the class and method, or the manifest permission.
- Distinguish "the permission allows it" from "the code does it". Both are useful,
  but they are different findings and must not be merged.
- If a capability sits inside a packed or virtualised region, say so and mark the
  finding as blocked-by-packing rather than guessing.
