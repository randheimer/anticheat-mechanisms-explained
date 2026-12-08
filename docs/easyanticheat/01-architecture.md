[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 1 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 1. Architecture & Thread Lifecycle

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)

## On this page

- [Sample inventory](#sample-inventory)
- [Architecture at a glance](#architecture-at-a-glance)
- [Component responsibilities](#component-responsibilities)
- [Runtime thread observations](#runtime-thread-observations)
- [Thread 1](#thread-1)
- [Thread 2](#thread-2)
- [Thread 3](#thread-3)
- [Thread 4](#thread-4)
- [Thread 5](#thread-5)
- [Thread 6](#thread-6)
- [Thread 7](#thread-7)
- [Thread 8](#thread-8)

---

## Sample inventory

| Property | Value |
| --- | --- |
| Game | Fortnite |
| Edition | Easy Anti-Cheat (Epic Online Services) |
| Product | `prod-fn` |
| Sandbox | `fn` |
| Bootstrapper | 2.0.0, x86-64 |
| Kernel module | `EasyAntiCheat_EOS.sys`, v3.2.0 |
| Driver size | 39,930,520 bytes |
| Debug metadata | `Core.pdb` |

### Component inventory

- **Service and driver:** Windows service, setup component and kernel driver.
- **Game launchers and SDK:** Fortnite launch components and `EOSSDK-Win64-Shipping.dll`.
- **Game anti-cheat folder:** Configuration, certificates, licenses and localization.
- **Cached runtime:** EAC runtime module and associated configuration.


## Architecture at a glance

```mermaid
flowchart TD
    G["Fortnite bootstrapper and launcher"] --> U["User-mode anti-cheat runtime"]
    G --> S["Windows service"]
    S --> K["Kernel driver"]
    U <--> K
    G --> SDK["EOS SDK"]
    SDK <--> EOS["Epic Online Services"]
```

## Component responsibilities

### Launcher and bootstrapper

The launch pipeline coordinates the game, anti-cheat runtime and Windows service.

### Windows service

The service is responsible for coordinating the anti-cheat lifecycle, configuration and security-related telemetry.

### User-mode runtime

The runtime is associated with `easyanticheat_x64.eac` and its unpacked DLL representation. It participates in startup checks and game integration.

### Kernel driver

`EasyAntiCheat_EOS.sys` provides the kernel-mode monitoring layer.

### Communication and EOS

The source describes shared-memory and event-based coordination between components, alongside integration with Epic Online Services.

---

## Runtime thread observations

The thread descriptions below come from the earlier runtime analysis. The static analysis and runtime observations describe different kinds of evidence.

`EasyAntiCheat_EOS.sys` implements a synchronized multi-threaded architecture consisting of a primary dispatch routine, a periodic watchdog monitor, and 6 dedicated worker threads:

## Thread 1

- **Identifier:** Host TID `18460`

- **Role / Module:** **Initialization, DriverEntry & Main Dispatch**

- **Core Mechanisms & APIs:** `DriverEntry`, `PsLoadedModuleList`, SSDT Hooking, BCD Queries, `\Control\CI`

**Technical implementation**

Initializes engine state, audits 152 loaded drivers, checks BCD integrity flags (`0x16000049`), parses `ntdll.dll`/`win32u.dll` PE headers, sweeps certificate stores across all User hives, writes service telemetry to `Wow6432Node`, creates worker threads 256..261, and registers kernel callbacks.

---

## Thread 2

- **Identifier:** Host TID `17704`

- **Role / Module:** **Heartbeat & Watchdog Monitor**

- **Core Mechanisms & APIs:** `RDTSC`, Intel PT MSRs (`IA32_RTIT_*`), `IA32_DEBUGCTL`

**Technical implementation**

Runs continuous 5.0-second watchdog cycles tracking instruction pointer (RIP) progression across driver code segments (`drv+0x3ec92`, `drv+0x1070bf4`, `drv+0x89b9e9`, `drv+0x65e60`), detecting single-stepping and debugger stalls.

---

## Thread 3

- **Identifier:** Host TID `18320` (`Worker 256`)

- **Role / Module:** **Inter-Thread Event Coordinator**

- **Core Mechanisms & APIs:** `KeWaitForSingleObject`, Semaphore `0xffffb000004e6058`

**Technical implementation**

Executes an event synchronization wait loop coordinating background worker tasks and signaling execution completion.

---

## Thread 4

- **Identifier:** Host TID `3944` (`Worker 257`)

- **Role / Module:** **Thread Sweeper & Hypervisor Audit**

- **Core Mechanisms & APIs:** `PsLookupThreadByThreadId`, `0xC5`, `NtManageHotPatch`

**Technical implementation**

System-wide TID crawl (TID 8..3672+), queries `SystemHypervisorSharedPageInformation` (`0xC5`), probes speculation MSR `0xC80` and kernel hotpatch status via `NtManageHotPatch`.

---

## Thread 5

- **Identifier:** Host TID `19160` (`Worker 258`)

- **Role / Module:** **Process Walk & SEH Unwinder**

- **Core Mechanisms & APIs:** `SystemProcessInformation` (`0x5`), `INT 1`/`INT 3`, Traps

**Technical implementation**

Enumerates active processes; triggers intentional access violation at `drv+0x1012da` to validate SEH dispatch table unwinding across 4 frames to `drv+0x399909`.

---

## Thread 6

- **Identifier:** Host TID `16256` (`Worker 259`)

- **Role / Module:** **Kernel Driver Blacklist Sweep**

- **Core Mechanisms & APIs:** `SystemModuleInformation` (`0xB`), `RtlCompareString`

**Technical implementation**

Iterates loaded system modules and executes string comparisons against reversing and cheating drivers (`Dbgv.sys`, `PROCMON23.sys`, `dbk64.sys`, etc.).

---

## Thread 7

- **Identifier:** Host TID `7892` (`Worker 260`)

- **Role / Module:** **Deep Process Audit & Secondary SEH Trap**

- **Core Mechanisms & APIs:** `SystemProcessInformation` (`0x5`), `PsLookupProcessByProcessId`

**Technical implementation**

Deep inspection of specific processes, verifies process object headers, and executes secondary SEH frame validation.

---

## Thread 8

- **Identifier:** Host TID `3304` (`Worker 261`)

- **Role / Module:** **CatRoot & Catalog Trust Validation**

- **Core Mechanisms & APIs:** `ZwOpenFile`, `NtReadFile`, `\CatRoot\{F750E6C3...}`

**Technical implementation**

Reads and cryptographically parses every security catalog file (`.cat`) in the system to verify Windows core package integrity.

---

---

[Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)
