[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 6 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 6. Technical Comparison: EasyAntiCheat vs. BattlEye

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./05-process-thread-audits.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./07-static-driver-analysis.md)

## On this page

- [Comparison scope](#comparison-scope)
- [Multi-Thread Architecture](#multi-thread-architecture)
- [Driver Integrity Sweeper](#driver-integrity-sweeper)
- [Hypervisor & VM Detection](#hypervisor--vm-detection)
- [Boot Policy Validation](#boot-policy-validation)
- [HWID Primary Anchors](#hwid-primary-anchors)
- [Physical Memory Auditing](#physical-memory-auditing)
- [Thread & Process Audits](#thread--process-audits)
- [SEH Integrity Verification](#seh-integrity-verification)
- [Code Integrity (CI) Integration](#code-integrity-ci-integration)
- [Communication Channel](#communication-channel)

---

## Comparison scope

The comparison below retains the earlier runtime observations. For the newer EAC static analysis, see [Static Driver Analysis](07-static-driver-analysis.md) and [Kernel Security](05-process-thread-audits.md). The static report describes Windows callback interfaces, while the earlier account mentions SSDT hooking; the difference is unresolved.

## Multi-Thread Architecture

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**8 concurrent threads at startup**: 1 Main + 1 Watchdog (5s) + 6 dedicated Worker Threads (256..261).

**BattlEye (`BEDaisy.sys`)**

**3+ active threads at startup**: 1 Main Init/Dispatch + 1 Watchdog (5s) + 1 Sequential Module Sweeper.

---

## Driver Integrity Sweeper

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Targeted Blacklist & Trust Verification**: Focuses on catalog verification (`\CatRoot\*.cat`) and blacklisted driver string matching (`dbk64.sys`, `PROCMON23.sys`) via `SystemModuleInformation`.

**BattlEye (`BEDaisy.sys`)**

**Direct Raw Page Comparison**: Sequentially opens disk PE files for all 152+ loaded drivers (`PsLoadedModuleList`), reads 4KB chunks via `NtReadFile`, and hashes memory pages (`Seed: ...`).

---

## Hypervisor & VM Detection

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Hyper-V Shared Page (`0xC5`) Validation**: Directly validates `SystemHypervisorSharedPageInformation` (`0xC5`), `QpcMultiplier`, `QpcBias`, and synthetic MSRs (`0x40000020`).

**BattlEye (`BEDaisy.sys`)**

**RDTSC Differential Profiling**: Detects VM-Exit execution latency spikes (>1,000 cycles) during repetitive timing probes (`RDTSC` at `drv+0x76e23f`).

---

## Boot Policy Validation

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Direct BCD Policy Navigation**: Queries `0x5A` `BootIdentifier` to read `\BCD00000000\...\Elements\16000049` (`DisableIntegrityChecks`) directly.

**BattlEye (`BEDaisy.sys`)**

Inspects BCD indirectly through system identifiers and registry descriptors.

---

## HWID Primary Anchors

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

BootIdentifier GUID (`0x5A`), BCD object hierarchy, NVIDIA GPU UUID (`NV2080`), UEFI NVRAM variables, TPM 2.0 capabilities.

**BattlEye (`BEDaisy.sys`)**

ACPI tables (`TPM2`, `DSDT`, `FACP`), Physical BIOS ROM scan (`0xF0000..0xFFFFF`), ATA IDENTIFY smart serials, permanent NIC MAC (`OID_802_3_PERMANENT_ADDR`).

---

## Physical Memory Auditing

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Relies on virtual address table walks, PTE validation, and user/kernel boundary checks.

**BattlEye (`BEDaisy.sys`)**

Explicitly opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and validates object header via `ObReferenceObjectByHandle`.

---

## Thread & Process Audits

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Performs deep **system-wide TID crawl** (iterating TID 8..3672+ via `PsLookupThreadByThreadId`) across all active threads.

**BattlEye (`BEDaisy.sys`)**

Uses `SystemProcessInformation` (`0x5`) with temporary process suspension (`PsSuspendProcess` / `PsResumeProcess`).

---

## SEH Integrity Verification

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Active SEH Trapping**: Intentionally triggers page faults/access violations to verify kernel SEH unwinding across 4 stack frames.

**BattlEye (`BEDaisy.sys`)**

Standard kernel exception handlers for memory probing.

---

## Code Integrity (CI) Integration

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Intercepts `\Registry\Machine\System\CurrentControlSet\Control\CI` and writes `DebugFlags = 0x10`.

**BattlEye (`BEDaisy.sys`)**

Verifies `CI.dll` disk-vs-memory binary integrity in sweeper thread.

---

## Communication Channel

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Proprietary encrypted IOCTL protocol with `EasyAntiCheat_EOS.exe` and EOS SDK pipeline.

**BattlEye (`BEDaisy.sys`)**

Proprietary encrypted IOCTL protocol with `BEService.exe` and `BEClient_x64.dll`.

---

[← Previous chapter](./05-process-thread-audits.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./07-static-driver-analysis.md)
