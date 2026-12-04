# Validation and limitations

[← Project overview](../README.md) · [Architecture](architecture.md)

This page separates the checks present in the private project, its recorded deployment observations, and the project author's subsequent gameplay confirmation. The underlying integration documentation and reports are dated **3 December 2026**; the gameplay update was provided on **4 December 2026**. Creating this showcase did not rerun the application, Android tests, or kernel integration tests.

## Checks present in the project

| Layer | Coverage described in the private source |
| --- | --- |
| Host controller | Numeric encoding, input rejection, stale form data, and lost-confirmation handling. |
| Simulated driver flow | Automatic target discovery, command ordering, mismatched acknowledgements, reconnect recovery, process exit, and mutual exclusion between operating modes. |
| Android helper fixture | Discovery, typed reads and changes, restoration, library-relative addressing, conflicting values, overlapping ranges, and target exit. |
| Synthetic kernel integration | Activation and disable transitions, read-view behavior through several access paths, injected failures, compatibility rejection, exit cleanup, rebinding, and address-space replacement. |

The Android and kernel fixtures provide controlled targets for checking lifecycle and recovery behavior. They are separate from gameplay validation.

## Recorded results

The private project documents passed linked-provider integration scenarios covering activation, updates, disable, injected-error rollback, rejected fingerprints, process-exit cleanup, and binding to a new process. Synthetic checks also exercised the read-view integration across several access paths.

Deployment records describe cold-start loading in the configured BlueStacks guest and enable acknowledgements in the existing macOS UI, with the expected linked-provider state reported.

These are observations of a specific build and environment. The showcase summarizes those records and does not provide a new live validation result or claim compatibility with other kernels or clients.

## In-game validation update · 4 December 2026

The project author confirmed that in-game testing had been completed and that the functionality was working. This supersedes the earlier documentation's pending-gameplay status.

This gameplay result is based on the author's report. The showcase publication itself did not independently repeat those gameplay checks or collect performance measurements.

## Practical limits

- No active-feature performance measurements or FPS improvements are claimed.
- A manual memory read can become stale immediately; value verification does not make a changing process static.
- Manual restoration depends on the active helper session and reachable target. A lost session can prevent confirmed recovery.
- Manual userspace writes do not provide a multi-address atomic transaction or kernel-level instruction synchronization.
- Kernel and client compatibility depend on the supported builds and must be reassessed when those builds change.

## Evidence boundary

The public repository publishes the architectural explanation and this scoped summary. Private source, runtime reports, binaries, kernel profiles, and deployment details remain with the implementation. Upstream components are identified in the [technology section](../README.md#technology-in-context).
