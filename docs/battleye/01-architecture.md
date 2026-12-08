[Home](../../README.md) / [BattlEye](../../BATTLEYE_RUNTIME_ANALYSIS.md) / Chapter 1 of 4

<img src="../../assets/battleye-chapter.svg" width="100%" alt="BattlEye research documentation" />

# 1. Architecture & Thread Lifecycle

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

[Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)


## On this page

- [Thread 1: Main Dispatch & Init](#thread-1-main-dispatch--init)
- [Thread 2: Watchdog & Timing](#thread-2-watchdog--timing)
- [Thread 3: Module Text Sweeper (Worker 256)](#thread-3-module-text-sweeper-worker-256)
- [Thread 4: Memory & Handle Scanner](#thread-4-memory--handle-scanner)
- [Thread 5: Client Communication](#thread-5-client-communication)

---

`BEDaisy.sys` implements a multi-threaded architecture consisting of a primary dispatch thread, asynchronous synchronization mutexes, periodic timing routines, and background worker threads.

## Thread 1: Main Dispatch & Init

- **Role:** **DriverEntry & System Registration**

- **APIs & Kernel Mechanisms:** `DriverEntry`, `IoCreateDevice`, `IoCreateSymbolicLink`, `ObRegisterCallbacks`, `ZwOpenSection`

**Technical implementation**

Creates the driver device object (`\Device\BEDaisy`), registers Process/Thread creation and handle duplication filter callbacks (`ObRegisterCallbacks`), queries ACPI tables via `HalAcpiGetTableEx`, and audits `\Device\PhysicalMemory` section handles.

---

## Thread 2: Watchdog & Timing

- **Role:** **Timing & Latency Monitor**

- **APIs & Kernel Mechanisms:** `RDTSC`, `KeDelayExecutionThread`, `KeQuerySystemTimePrecise`

**Technical implementation**

Executes continuous 5.0-second watchdog cycles tracking instruction pointer (RIP) progression across driver code segments (`drv+0x6359cb`, `drv+0x57ec22`, `drv+0x420b3f`, `drv+0x704bb2`) to detect debugger stalls, hypervisor execution pauses, or clock warping.

---

## Thread 3: Module Text Sweeper (Worker 256)

- **Role:** **Disk vs Memory Text Section Verifier**

- **APIs & Kernel Mechanisms:** `PsLoadedModuleList`, `ZwOpenFile`, `NtReadFile`, `KeReleaseMutex`, `ZwCreateSection`, `ZwMapViewOfSection`

**Technical implementation**

Iterates all loaded drivers in `PsLoadedModuleList` (152+ modules). Reads 4096-byte blocks from disk via `NtReadFile` and compares them against loaded memory pages, calculating cryptographic checksum seeds (`Seed: ...`). Maps `ntdll.dll` and `win32kbase.sys` to audit export tables and Shadow SSDT structures.

---

## Thread 4: Memory & Handle Scanner

- **Role:** **Process & Physical Memory Auditor**

- **APIs & Kernel Mechanisms:** `ZwQuerySystemInformation(0x5)`, `MmIsAddressValid`, `ProbeForRead`, `PsSuspendProcess`, `PsResumeProcess`

**Technical implementation**

Iterates active user-mode processes and kernel handle tables, scanning process virtual memory for injected dynamic link libraries, RWX memory regions, and unsigned code sections while temporarily suspending target processes.

---

## Thread 5: Client Communication

- **Role:** **Game IOCTL Dispatcher**

- **APIs & Kernel Mechanisms:** `ZwDeviceIoControlFile`, `IRP_MJ_DEVICE_CONTROL`

**Technical implementation**

Handles encryption, decryption, and secure packet queuing between `BEDaisy.sys`, `BEService.exe` (User-Mode Service), and the game client binary (`BEClient_x64.dll`).

---


---

[Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./02-hardware-identification.md)
