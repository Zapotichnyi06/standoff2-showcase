<h1 align="center">Standoff 2 · Android Reverse Engineering</h1>

<p align="center">
  <strong>Native macOS tooling, Android ARM64, and kernel integration.</strong><br />
  An engineering case study by <a href="https://github.com/Zapotichnyi06">Roman Zapotichnyi</a>.
</p>

---

## The project

I work on reverse engineering the Standoff 2 Android client, including research into its anti-cheat mechanisms. To support this work, I built **Device Bridge**: a native macOS controller connected to an Android ARM64 helper and a Linux kernel provider.

**Development effort: 27 hours of continuous work.**

The project combines desktop development, cross-process communication, memory inspection, controlled changes, and recovery. A central engineering challenge is keeping the interface honest when commands cross several processes and a connection can fail at any point.

This repository presents the architecture and engineering work. The implementation and deployment artifacts remain private.

## My work

- **macOS application:** a Swift/AppKit interface with connection state, driver controls, a typed memory editor, and recovery prompts.
- **Host backend:** a Python worker that validates requests, exchanges JSON messages with the UI, and manages the Android connection through ADB.
- **Android integration:** a C++ ARM64 helper using KittyMemoryEx for process discovery, memory inspection, and session-based changes and restoration.
- **Kernel integration:** a project-specific provider, KernelPatch integration, and a linked UROV-Z backend, with compatibility checks, command acknowledgements, and lifecycle cleanup.
- **Verification:** isolated fixtures and checks for command ordering, conflicting state, interrupted communication, rollback, and process replacement.

## Architecture at a glance

```mermaid
flowchart TB
    subgraph MAC["macOS"]
        UI["Swift / AppKit interface"]
        PY["Python controller"]
        UI <-->|"JSON messages over pipes"| PY
    end

    PY <-->|"Persistent ADB connection"| CHANNEL

    subgraph ANDROID["Android ARM64 guest"]
        CHANNEL["Privileged transport"]
        HELPER["C++ helper · KittyMemoryEx"]
        PROVIDER["Device Bridge kernel provider<br/>Linked UROV-Z backend"]
        TARGET["Target process"]
        STARTUP["Guest startup · KernelPatch"]

        CHANNEL <--> HELPER
        CHANNEL <--> PROVIDER
        HELPER <-->|"Discovery and manual inspection"| TARGET
        PROVIDER <-->|"Driver operations and cleanup"| TARGET
        STARTUP -.->|"Loads provider"| PROVIDER
    end
```

The helper and the kernel provider have different responsibilities. The helper also discovers the target for driver operations; the provider owns those operations and confirms their resulting state. The macOS application connects to an existing provider, while guest startup handles module loading.

**[Read the architecture →](docs/architecture.md)** — component boundaries, command flow, state management, and tradeoffs.

## Engineering decisions

| Problem | Approach |
| --- | --- |
| A command can be sent without its result being known | The UI distinguishes confirmed state from an uncertain result and exposes recovery actions. |
| A delayed command can arrive after a newer selection | Sequence checks and acknowledgement matching help reject stale operations. |
| Manual editing and driver operations can compete | The controller prevents both write paths from being active together. |
| A process can exit or restart with a reused PID | Binding includes process identity; obsolete session state is discarded after target replacement. |
| Another writer can change a value between inspection and restoration | The helper checks expected values and verifies changes; conflicts remain visible. |
| Kernel layouts and target builds vary | Compatibility is checked against the supported environment instead of assuming portability. |

## Technology in context

| Area | Technologies |
| --- | --- |
| Desktop interface | Swift, AppKit, Foundation |
| Host controller and transport | Python, JSON, ADB |
| Android helper | C++, Android NDK, CMake, KittyMemoryEx |
| Kernel components | C, Linux ARM64, KernelPatch, UROV-Z integration |
| Verification | Python checks, simulated communication, native Android fixtures, synthetic kernel integration tests |

Third-party foundations include [KittyMemoryEx](https://github.com/MJx0/KittyMemoryEx) (MIT), [KernelPatch](https://github.com/bmax121/KernelPatch) (GPL-2.0), and UROV-Z (GPL). My work includes the application, communication layers, project-specific integration, and recovery behavior.

## Validation and current scope

The private project records isolated integration checks and deployment observations. These include activation and disable transitions, injected-error rollback, compatibility rejection, process-exit cleanup, restart rebinding, and cold-start loading.

**In-game testing is complete:** the project author confirmed that the in-game behavior had been tested and was working. This complements the recorded lifecycle and communication checks. No active-feature performance measurements are presented.

**[Read the validation notes →](docs/validation.md)** — evidence, test boundaries, and known limitations.

## Explore more

- [My GitHub profile](https://github.com/Zapotichnyi06)
- [Manques — mobile product and engineering case study](https://github.com/Zapotichnyi06/manques-showcase)

This public case study contains documentation and diagrams. Source code, binaries, operational patch details, and deployment configuration are kept in the private project.
