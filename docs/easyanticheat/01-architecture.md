[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 1 of 6

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 1. Architecture & Thread Lifecycle

> **Target Module & Game Environment**: EasyAntiCheat (`EasyAntiCheat_EOS.sys`) kernel driver deployment for **Fortnite (Epic Games / EOS)**.

[Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)

---

`EasyAntiCheat_EOS.sys` implements a synchronized multi-threaded architecture consisting of a primary dispatch routine, a periodic watchdog monitor, and 6 dedicated worker threads:

| Thread | Identifier | Role / Module | Core Mechanisms & APIs | Technical Implementation |
|---|---|---|---|---|
| **Thread 1** | Host TID `18460` | **Initialization, DriverEntry & Main Dispatch** | `DriverEntry`, `PsLoadedModuleList`, SSDT Hooking, BCD Queries, `\Control\CI` | Initializes engine state, audits 152 loaded drivers, checks BCD integrity flags (`0x16000049`), parses `ntdll.dll`/`win32u.dll` PE headers, sweeps certificate stores across all User hives, writes service telemetry to `Wow6432Node`, creates worker threads 256..261, and registers kernel callbacks. |
| **Thread 2** | Host TID `17704` | **Heartbeat & Watchdog Monitor** | `RDTSC`, Intel PT MSRs (`IA32_RTIT_*`), `IA32_DEBUGCTL` | Runs continuous 5.0-second watchdog cycles tracking instruction pointer (RIP) progression across driver code segments (`drv+0x3ec92`, `drv+0x1070bf4`, `drv+0x89b9e9`, `drv+0x65e60`), detecting single-stepping and debugger stalls. |
| **Thread 3** | Host TID `18320` (`Worker 256`) | **Inter-Thread Event Coordinator** | `KeWaitForSingleObject`, Semaphore `0xffffb000004e6058` | Executes an event synchronization wait loop coordinating background worker tasks and signaling execution completion. |
| **Thread 4** | Host TID `3944` (`Worker 257`) | **Thread Sweeper & Hypervisor Audit** | `PsLookupThreadByThreadId`, `0xC5`, `NtManageHotPatch` | System-wide TID crawl (TID 8..3672+), queries `SystemHypervisorSharedPageInformation` (`0xC5`), probes speculation MSR `0xC80` and kernel hotpatch status via `NtManageHotPatch`. |
| **Thread 5** | Host TID `19160` (`Worker 258`) | **Process Walk & SEH Unwinder** | `SystemProcessInformation` (`0x5`), `INT 1`/`INT 3`, Traps | Enumerates active processes; triggers intentional access violation at `drv+0x1012da` to validate SEH dispatch table unwinding across 4 frames to `drv+0x399909`. |
| **Thread 6** | Host TID `16256` (`Worker 259`) | **Kernel Driver Blacklist Sweep** | `SystemModuleInformation` (`0xB`), `RtlCompareString` | Iterates loaded system modules and executes string comparisons against reversing and cheating drivers (`Dbgv.sys`, `PROCMON23.sys`, `dbk64.sys`, etc.). |
| **Thread 7** | Host TID `7892` (`Worker 260`) | **Deep Process Audit & Secondary SEH Trap** | `SystemProcessInformation` (`0x5`), `PsLookupProcessByProcessId` | Deep inspection of specific processes, verifies process object headers, and executes secondary SEH frame validation. |
| **Thread 8** | Host TID `3304` (`Worker 261`) | **CatRoot & Catalog Trust Validation** | `ZwOpenFile`, `NtReadFile`, `\CatRoot\{F750E6C3...}` | Reads and cryptographically parses every security catalog file (`.cat`) in the system to verify Windows core package integrity. |

---


---

[Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)
