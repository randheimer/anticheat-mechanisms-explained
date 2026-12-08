[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 5 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 5. Process & Thread Audits, Kernel Security

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./04-certificate-verification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./06-comparison.md)

## On this page

- [Monitoring surfaces](#monitoring-surfaces)
- [Static and runtime architecture](#static-and-runtime-architecture)
- [Cryptographic material](#cryptographic-material)
- [Monitoring research areas](#monitoring-research-areas)
- [Runtime process and thread observations](#runtime-process-and-thread-observations)
- [5.1 System-Wide Thread Crawl (Thread 257)](#51-system-wide-thread-crawl-thread-257)
- [5.2 Process Enumeration & Targeted Auditing (Thread 258 & 260)](#52-process-enumeration--targeted-auditing-thread-258--260)

---

## Monitoring surfaces

The source describes a kernel policy architecture using Windows callback interfaces and a subsystem manifest.

| Area | Responsibility |
| --- | --- |
| Process, thread and image callbacks | Lifecycle monitoring |
| Object callbacks | Access policy |
| Registry callbacks | Registry monitoring and policy |
| Filesystem minifilter | Filesystem monitoring |
| Event tracing | Security-related event observation |
| Integrity verification | Validation of system components |

## Static and runtime architecture

This static-analysis source describes the use of official Windows callback interfaces rather than SSDT hooks. The earlier runtime account in [Architecture & Thread Lifecycle](01-architecture.md) mentions SSDT hooking; these accounts have not been independently reconciled.

## Cryptographic material

The source discusses cryptographic key material in the driver's read-only data, alongside integrity-related functionality.

## Monitoring research areas

The source organizes its detection research around these categories:

1. Startup and operating-system environment checks.
2. User-mode self-defense and environment analysis.
3. Process and memory integrity.
4. Hooking and call-stack integrity.
5. Window, overlay and graphics-related monitoring.
6. Input and behavioral monitoring.
7. Kernel callbacks and enforcement.
8. Hardware and platform telemetry.
9. Hardware identity and environmental changes.
10. Server-provided rules and enforcement.


---

## Runtime process and thread observations

## 5.1 System-Wide Thread Crawl (Thread 257)

- **API:** `PsLookupThreadByThreadId`
- **Mechanism:**
  - Sweeps every possible Thread ID starting from TID 8 up to TID 3672+.
  - Handles `STATUS_INVALID_CID` (`0xc000000b`) for non-existent TIDs.
  - For existing threads (e.g. TID 8, 12, 16, 20, 160..348), resolves the kernel `ETHREAD` structure, inspects thread start addresses, stack bases, stack limits, and verifies that APC queues or hidden system threads are not injected.

## 5.2 Process Enumeration & Targeted Auditing (Thread 258 & 260)

- **API:** `NtQuerySystemInformation(SystemProcessInformation = 0x5)`
  - Dynamically sizes buffer (`0x1000` $\to$ `0xc6280` / `0xc97d0` bytes) to receive all active running processes.
- **Targeted `EPROCESS` Inspection:**
  - Iteratively executes `PsLookupProcessByProcessId` across discovered PIDs (PID 236..19164) resolving `EPROCESS` structures.
  - Compares process image names against cheat tools, inspects token privileges, and audits memory protections.

---

---

[← Previous chapter](./04-certificate-verification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./06-comparison.md)
