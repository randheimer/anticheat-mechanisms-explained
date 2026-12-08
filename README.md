<div align="center">
  <img src="./assets/banner.svg" width="100%" alt="Anti-Cheat Mechanisms Explained — Windows kernel technical research" />
</div>

# Anti-Cheat Mechanisms Explained

A comprehensive repository dedicated to reverse engineering, architecture documentation, and telemetry analysis of modern Windows kernel anti-cheat solutions.

## Explore the research

<div align="center">
  <a href="BATTLEYE_RUNTIME_ANALYSIS.md"><img width="49%" src="./assets/battleye.svg" alt="BattlEye runtime analysis — 4 chapters" /></a>
  <a href="EAC_RUNTIME_ANALYSIS.md"><img width="49%" src="./assets/easyanticheat.svg" alt="EasyAntiCheat runtime analysis — 6 chapters" /></a>
</div>

## EasyAntiCheat V2 — Static analysis

[Open the new static-analysis documentation](docs/easyanticheat/v2/README.md)

Seven chapters covering sample inventory, component architecture, static driver structure, kernel security, hardware telemetry, user-mode integration and monitoring research.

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
- [2. Hardware Identification (HWID) Telemetry](docs/easyanticheat/02-hardware-identification.md)
- [3. Loaded System Modules Audited (152 Drivers)](docs/easyanticheat/03-loaded-modules.md)
- [4. Certificate Store & Catalog Verification](docs/easyanticheat/04-certificate-verification.md)
- [5. Process & Thread Subsystem Audits](docs/easyanticheat/05-process-thread-audits.md)
- [6. Technical Comparison: EasyAntiCheat vs. BattlEye](docs/easyanticheat/06-comparison.md)

---

## Research scope

- **Runtime Architectures**: Multi-threaded driver execution, watchdogs, and dispatch lifecycle.
- **Hardware Fingerprinting (HWID)**: Detailed analysis of ACPI, SMBIOS, NVMe/ATA serials, GPT layouts, and GPU telemetry.
- **Integrity Validation**: Disk-vs-memory PE sweeps, Shadow SSDT validation, and kernel callback filtering.
- **Comparative Research**: In-depth comparisons between different security engines (e.g., EasyAntiCheat vs. BattlEye).

> [!NOTE]
> The chapters retain the wording of the original runtime analysis documents. The target module and game environment are identified at the beginning of each chapter. The restructuring does not add new technical findings or independently verify the original observations.
