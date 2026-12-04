# Device Bridge architecture

[← Project overview](../README.md) · [Validation notes](validation.md)

Device Bridge connects a native macOS application to an Android guest. Its design separates presentation, transport, userspace inspection, and kernel-side operations so that each layer can report what it actually knows about a request.

The architecture described here was developed over **27 hours of continuous work** and covers the current macOS app and linked provider. Earlier standalone kernel-module builds are historical variants.

## Component responsibilities

| Component | Responsibility | Boundary |
| --- | --- | --- |
| Swift/AppKit UI | Display state, collect input, enable relevant controls, and coordinate closing and restoration. | Android operations run through the backend worker. |
| Python controller | Validate requests, encode typed values, track connection and pending changes, coordinate the two operating modes. | Communicates with the UI through newline-delimited JSON and with Android through ADB. |
| ADB transport | Carry requests and responses through a persistent privileged guest connection. | Connection loss changes certainty about the result of an operation. |
| C++ ARM64 helper | Discover the target, inspect mappings, read memory, and manage manual changes and their session history. | Uses KittyMemoryEx and checks target identity and expected values. |
| Kernel provider | Execute supported driver operations, apply compatibility checks, acknowledge state, and handle kernel-side cleanup. | Managed by the guest environment; includes a linked UROV-Z backend in the current deployment. |
| Guest startup | Load the configured provider through the existing KernelPatch setup. | Provider loading is separate from application connection and feature activation. |

## Two operating modes

### Driver-controlled operations

The helper first discovers the target process and relevant library mapping. The controller passes that identity to the provider, which owns compatibility checks, the operation itself, and restoration.

The provider loads at guest startup with functions disabled. Opening the macOS app does not automatically enable them. The current linked provider preserves the existing client protocol, allowing the app to communicate with it through the same control model.

### Manual inspection and editing

The editor uses the userspace helper independently of the driver. It supports typed values and address expressions, with a session history for restoration.

Before a change, the helper requires a complete read and checks that the current value still matches that read. It validates the target and mapping, rejects overlapping saved changes, and verifies the result. Restoration works through the saved changes in reverse order and stops when a conflicting value prevents a confirmed restore.

These are userspace operations. They do not form an atomic transaction across several addresses and do not provide the kernel provider's instruction-synchronization behavior.

The controller prevents manual writes and active driver operations from running together. This keeps two independent mechanisms from competing over the same process state.

## Command lifecycle

```mermaid
sequenceDiagram
    actor User
    participant UI as AppKit UI
    participant Host as Python controller
    participant Helper as Android helper
    participant Driver as Kernel provider

    User->>UI: Request driver operation
    UI->>Host: JSON request
    Host->>Helper: Discover and validate target
    Helper-->>Host: Process identity and mapping
    Host->>Driver: Request with ordering information

    alt Matching acknowledgement received
        Driver-->>Host: Confirmed provider state
        Host-->>UI: Confirmed result
    else Connection or confirmation fails
        Host-->>UI: Uncertain result and recovery state
    end

    User->>UI: Disable or close
    UI->>Host: Request restoration
    Host->>Driver: Restore and disable
    Driver-->>Host: Restoration acknowledgement
    Host-->>UI: Confirm completion or retain visible error
```

The diagram shows responsibilities and ordering rather than the wire protocol. Each hop can fail independently, so a sent request and a confirmed result are distinct states.

## State and recovery

**Confirmed state drives the interface.** The app consumes backend messages on the main UI thread. Busy, connected, pending-change, and uncertain states affect available controls and the status shown to the user. Driver-state polling can update the interface between explicit user actions.

**Ordering matters.** Sequence information and acknowledgement checks fence stale commands. Suppression of duplicate confirmed selections is limited to the relevant connection and target; recovery remains available when the result is uncertain.

**Process identity matters.** PID, start time, and process identity checks reduce the risk of carrying old state into a new target. Provider cleanup also accounts for process exit and address-space replacement.

**Restoration has limits.** Manual originals live in the active helper session. A killed helper, target crash, disconnected transport, or VM shutdown can prevent confirmed restoration. Errors remain visible. An exited process's obsolete memory history is discarded rather than applied to its replacement.

**Closing is an operation.** The app attempts to disable driver operations and resolve pending changes before normal termination. A failed recovery can keep the close flow open for review. Explicitly keeping manual changes does not keep driver functions enabled.

## Design tradeoffs

- A native Swift interface provides macOS application behavior, while a Python worker keeps transport and controller logic separately testable.
- Persistent communication reduces repeated setup, while framing, reconnect handling, and uncertain outcomes require explicit state management.
- Separating userspace and kernel responsibilities makes their different guarantees visible and supports isolated tests.
- Compatibility checks limit the supported environment. Porting to another kernel or client build requires new validation.
- Existing guest startup owns module provisioning. The app focuses on connection, control, status, and recovery.

Exact layouts, addresses, patch bytes, privileged command syntax, and provisioning inputs are outside this public architecture document.
