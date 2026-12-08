[Home](../../README.md) / [BattlEye](../../BATTLEYE_RUNTIME_ANALYSIS.md) / Chapter 4 of 4

<img src="../../assets/battleye-chapter.svg" width="100%" alt="BattlEye research documentation" />

# 4. Technical Comparison: BattlEye vs. EasyAntiCheat

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

[← Previous chapter](./03-kernel-integrity.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md)


## On this page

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

## Multi-Thread Architecture

**BattlEye (`BEDaisy.sys`)**

**3+ active threads at startup**: 1 Main Init/Dispatch + 1 Watchdog (5s) + 1 Sequential Module Sweeper.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**8 concurrent threads at startup**: 1 Main + 1 Watchdog (5s) + 6 dedicated Worker Threads (256..261).

---

## Driver Integrity Sweeper

**BattlEye (`BEDaisy.sys`)**

**Direct Raw Page Comparison**: Sequentially opens disk PE files for all 152+ loaded drivers (`PsLoadedModuleList`), reads 4KB chunks via `NtReadFile`, and hashes memory pages (`Seed: ...`).

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Targeted Blacklist & Trust Verification**: Focuses on catalog verification (`\CatRoot\*.cat`) and blacklisted driver string matching (`dbk64.sys`, `PROCMON23.sys`) via `SystemModuleInformation`.

---

## Hypervisor & VM Detection

**BattlEye (`BEDaisy.sys`)**

**RDTSC Differential Profiling**: Detects VM-Exit execution latency spikes (>1,000 cycles) during repetitive timing probes (`RDTSC` at `drv+0x76e23f`).

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Hyper-V Shared Page (`0xC5`) Validation**: Directly validates `SystemHypervisorSharedPageInformation` (`0xC5`), `QpcMultiplier`, `QpcBias`, and synthetic MSRs (`0x40000020`).

---

## Boot Policy Validation

**BattlEye (`BEDaisy.sys`)**

Inspects BCD indirectly through system identifiers and registry descriptors.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Direct BCD Policy Navigation**: Queries `0x5A` `BootIdentifier` to read `\BCD00000000\...\Elements\16000049` (`DisableIntegrityChecks`) directly.

---

## HWID Primary Anchors

**BattlEye (`BEDaisy.sys`)**

ACPI tables (`TPM2`, `DSDT`, `FACP`), Physical BIOS ROM scan (`0xF0000..0xFFFFF`), ATA IDENTIFY smart serials, permanent NIC MAC (`OID_802_3_PERMANENT_ADDR`).

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

BootIdentifier GUID (`0x5A`), BCD object hierarchy, NVIDIA GPU UUID (`NV2080`), UEFI NVRAM variables, TPM 2.0 capabilities.

---

## Physical Memory Auditing

**BattlEye (`BEDaisy.sys`)**

Explicitly opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and validates object header via `ObReferenceObjectByHandle`.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Relies on virtual address table walks, PTE validation, and user/kernel boundary checks.

---

## Thread & Process Audits

**BattlEye (`BEDaisy.sys`)**

Uses `SystemProcessInformation` (`0x5`) with temporary process suspension (`PsSuspendProcess` / `PsResumeProcess`).

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Performs deep **system-wide TID crawl** (iterating TID 8..3672+ via `PsLookupThreadByThreadId`) across all active threads.

---

## SEH Integrity Verification

**BattlEye (`BEDaisy.sys`)**

Standard kernel exception handlers for memory probing.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

**Active SEH Trapping**: Intentionally triggers page faults/access violations to verify kernel SEH unwinding across 4 stack frames.

---

## Code Integrity (CI) Integration

**BattlEye (`BEDaisy.sys`)**

Verifies `CI.dll` disk-vs-memory binary integrity in sweeper thread.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Intercepts `\Registry\Machine\System\CurrentControlSet\Control\CI` and writes `DebugFlags = 0x10`.

---

## Communication Channel

**BattlEye (`BEDaisy.sys`)**

Proprietary encrypted IOCTL protocol with `BEService.exe` and `BEClient_x64.dll`.

**EasyAntiCheat (`EasyAntiCheat_EOS.sys`)**

Proprietary encrypted IOCTL protocol with `EasyAntiCheat_EOS.exe` and EOS SDK pipeline.

---

[← Previous chapter](./03-kernel-integrity.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md)
