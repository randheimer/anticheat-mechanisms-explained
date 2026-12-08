[Home](../../README.md) / [BattlEye](../../BATTLEYE_RUNTIME_ANALYSIS.md) / Chapter 4 of 4

<img src="../../assets/battleye-chapter.svg" width="100%" alt="BattlEye research documentation" />

# 4. Technical Comparison: BattlEye vs. EasyAntiCheat

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

[← Previous chapter](./03-kernel-integrity.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md)

---

| Technical Dimension | BattlEye (`BEDaisy.sys`) | EasyAntiCheat (`EasyAntiCheat_EOS.sys`) |
|---|---|---|
| **Multi-Thread Architecture** | **3+ active threads at startup**: 1 Main Init/Dispatch + 1 Watchdog (5s) + 1 Sequential Module Sweeper. | **8 concurrent threads at startup**: 1 Main + 1 Watchdog (5s) + 6 dedicated Worker Threads (256..261). |
| **Driver Integrity Sweeper** | **Direct Raw Page Comparison**: Sequentially opens disk PE files for all 152+ loaded drivers (`PsLoadedModuleList`), reads 4KB chunks via `NtReadFile`, and hashes memory pages (`Seed: ...`). | **Targeted Blacklist & Trust Verification**: Focuses on catalog verification (`\CatRoot\*.cat`) and blacklisted driver string matching (`dbk64.sys`, `PROCMON23.sys`) via `SystemModuleInformation`. |
| **Hypervisor & VM Detection** | **RDTSC Differential Profiling**: Detects VM-Exit execution latency spikes (>1,000 cycles) during repetitive timing probes (`RDTSC` at `drv+0x76e23f`). | **Hyper-V Shared Page (`0xC5`) Validation**: Directly validates `SystemHypervisorSharedPageInformation` (`0xC5`), `QpcMultiplier`, `QpcBias`, and synthetic MSRs (`0x40000020`). |
| **Boot Policy Validation** | Inspects BCD indirectly through system identifiers and registry descriptors. | **Direct BCD Policy Navigation**: Queries `0x5A` `BootIdentifier` to read `\BCD00000000\...\Elements\16000049` (`DisableIntegrityChecks`) directly. |
| **HWID Primary Anchors** | ACPI tables (`TPM2`, `DSDT`, `FACP`), Physical BIOS ROM scan (`0xF0000..0xFFFFF`), ATA IDENTIFY smart serials, permanent NIC MAC (`OID_802_3_PERMANENT_ADDR`). | BootIdentifier GUID (`0x5A`), BCD object hierarchy, NVIDIA GPU UUID (`NV2080`), UEFI NVRAM variables, TPM 2.0 capabilities. |
| **Physical Memory Auditing** | Explicitly opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and validates object header via `ObReferenceObjectByHandle`. | Relies on virtual address table walks, PTE validation, and user/kernel boundary checks. |
| **Thread & Process Audits** | Uses `SystemProcessInformation` (`0x5`) with temporary process suspension (`PsSuspendProcess` / `PsResumeProcess`). | Performs deep **system-wide TID crawl** (iterating TID 8..3672+ via `PsLookupThreadByThreadId`) across all active threads. |
| **SEH Integrity Verification** | Standard kernel exception handlers for memory probing. | **Active SEH Trapping**: Intentionally triggers page faults/access violations to verify kernel SEH unwinding across 4 stack frames. |
| **Code Integrity (CI) Integration** | Verifies `CI.dll` disk-vs-memory binary integrity in sweeper thread. | Intercepts `\Registry\Machine\System\CurrentControlSet\Control\CI` and writes `DebugFlags = 0x10`. |
| **Communication Channel** | Proprietary encrypted IOCTL protocol with `BEService.exe` and `BEClient_x64.dll`. | Proprietary encrypted IOCTL protocol with `EasyAntiCheat_EOS.exe` and EOS SDK pipeline. |

---

[← Previous chapter](./03-kernel-integrity.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md)
