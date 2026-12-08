<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Anti-Cheat Mechanisms Explained — Windows kernel technical research" />
</div>

# Anti-Cheat Mechanisms Explained

A comprehensive repository dedicated to reverse engineering, architecture documentation, and telemetry analysis of modern Windows kernel anti-cheat solutions.

## Explore the research

<div align="center">
  <a href="BATTLEYE_RUNTIME_ANALYSIS.md"><img width="49%" src="./assets/battleye.svg" alt="BattlEye runtime analysis — 4 chapters" /></a>
  <a href="EAC_RUNTIME_ANALYSIS.md"><img width="49%" src="./assets/easyanticheat.svg" alt="EasyAntiCheat static and runtime analysis — 8 chapters" /></a>
</div>

## Chapter index

Choose a chapter below to open its dedicated page. Each page contains its own section index and previous/next navigation.

### [BattlEye](BATTLEYE_RUNTIME_ANALYSIS.md)

`BEDaisy.sys` · Grand Theft Auto V

- [1. Architecture & Thread Lifecycle](docs/battleye/01-architecture.md)
- [2. Hardware Identification (HWID) Telemetry](docs/battleye/02-hardware-identification.md)
- [3. Kernel Integrity & Anti-Tamper Routines](docs/battleye/03-kernel-integrity.md)
- [4. Technical Comparison: BattlEye vs. EasyAntiCheat](docs/battleye/04-comparison.md)

### [EasyAntiCheat](EAC_RUNTIME_ANALYSIS.md)

`EasyAntiCheat_EOS.sys` · Fortnite / EOS

- [1. Architecture & Thread Lifecycle](docs/easyanticheat/01-architecture.md)
- [2. Hardware Identification (HWID) & Platform Telemetry](docs/easyanticheat/02-hardware-identification.md)
- [3. Loaded System Modules Audited (152 Drivers)](docs/easyanticheat/03-loaded-modules.md)
- [4. Certificate Store & Catalog Verification](docs/easyanticheat/04-certificate-verification.md)
- [5. Process & Thread Audits, Kernel Security](docs/easyanticheat/05-process-thread-audits.md)
- [6. Technical Comparison: EasyAntiCheat vs. BattlEye](docs/easyanticheat/06-comparison.md)
- [7. Static Driver Analysis](docs/easyanticheat/07-static-driver-analysis.md)
- [8. User-mode Runtime & EOS SDK](docs/easyanticheat/08-usermode-and-eos.md)

---

## Research scope

- **Runtime Architectures**: Multi-threaded driver execution, watchdogs, and dispatch lifecycle.
- **Hardware Fingerprinting (HWID)**: Detailed analysis of ACPI, SMBIOS, NVMe/ATA serials, GPT layouts, and GPU telemetry.
- **Integrity Validation**: Disk-vs-memory PE sweeps, Shadow SSDT validation, and kernel callback filtering.
- **Comparative Research**: In-depth comparisons between different security engines (e.g., EasyAntiCheat vs. BattlEye).

> [!NOTE]
> The documentation combines earlier runtime observations with supplied static-analysis research. These are distinct evidence types; the technical observations have not been independently reproduced here.
