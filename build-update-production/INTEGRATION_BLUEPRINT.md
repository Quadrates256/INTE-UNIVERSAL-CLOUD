# INTE Universal Hub — Device module blueprint

## Product identity
- Module: ODIR — OBSOFTWARE Device Intelligence & Recovery
- Parent: INTE Universal Hub
- Brand: OBSOFTWARE@COPYRIGHT.ITC
- Environment: Sandbox
- Platforms: Android first; iOS companion diagnostics later
- Permissions: least privilege; request only when a feature is used

## Navigation
Home → Device Control → Device Intelligence
Sections: Overview / Diagnostics / Recovery / Updates / Security / Developer Tools

## Feature definitions
| Feature | Initial behavior | Production gate |
|---|---|---|
| Device overview | Read model, OS, battery, network | Runtime permission/platform support |
| Diagnostics | Display available device signals | Explicit user-initiated scan |
| Recovery | Explain safe recovery choices | Device Owner / privileged bridge for reboot |
| Software updates | Display app version and update status placeholder | Signed release service + verified manifest |
| Developer tools | Link to approved Android settings and logs workflow | User authorization; no silent ADB |
| Security | Permission status and privacy disclosure | Security review and threat model |

## Required invariants
- No silent reboot, wipe, lock, or configuration change.
- No root, shell, hidden API, or bypass of Android protections.
- No collection or upload of device telemetry without clear consent.
- No financial or wallet transactions.
- Mainnet deployment remains locked pending separate approval.
- Distinguish `available`, `unsupported`, and `not yet configured`; never fabricate device status.

## Suggested API contract
`getDeviceSnapshot(): Promise<DeviceSnapshot>`
`runDiagnostics(): Promise<DiagnosticResult[]>`
`requestRecovery(action): Promise<RecoveryResult>`
`checkAppUpdate(): Promise<UpdateStatus>`

A recovery request must be confirmed by the device owner and audited locally. Reboot is unavailable in this starter until a compliant native implementation exists.
