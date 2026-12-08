# Anti-Cheat Mechanisms Explained

A comprehensive repository dedicated to reverse engineering, architecture documentation, and telemetry analysis of modern Windows kernel anti-cheat solutions.

### 📚 Contents
- **Runtime Architectures**: Multi-threaded driver execution, watchdogs, and dispatch lifecycle.
- **Hardware Fingerprinting (HWID)**: Detailed analysis of ACPI, SMBIOS, NVMe/ATA serials, GPT layouts, and GPU telemetry.
- **Integrity Validation**: Disk-vs-memory PE sweeps, Shadow SSDT validation, and kernel callback filtering.
- **Comparative Research**: In-depth comparisons between different security engines (e.g., EasyAntiCheat vs. BattlEye).

---

## Documentation

### [BattlEye runtime analysis](BATTLEYE_RUNTIME_ANALYSIS.md)

- [1. Architecture & Thread Lifecycle](docs/battleye/01-architecture.md)
- [2. Hardware Identification (HWID) Telemetry](docs/battleye/02-hardware-identification.md)
- [3. Kernel Integrity & Anti-Tamper Routines](docs/battleye/03-kernel-integrity.md)
- [4. Technical Comparison: BattlEye vs. EasyAntiCheat](docs/battleye/04-comparison.md)

### [EasyAntiCheat runtime analysis](EAC_RUNTIME_ANALYSIS.md)

- [1. Architecture & Thread Lifecycle](docs/easyanticheat/01-architecture.md)
- [2. Hardware Identification (HWID) Telemetry](docs/easyanticheat/02-hardware-identification.md)
- [3. Loaded System Modules Audited (152 Drivers)](docs/easyanticheat/03-loaded-modules.md)
- [4. Certificate Store & Catalog Verification](docs/easyanticheat/04-certificate-verification.md)
- [5. Process & Thread Subsystem Audits](docs/easyanticheat/05-process-thread-audits.md)
- [6. Technical Comparison: EasyAntiCheat vs. BattlEye](docs/easyanticheat/06-comparison.md)

---

## Reading the documentation

The chapters retain the wording of the original runtime analysis documents. The target module and game environment are identified at the beginning of each chapter. The restructuring does not add new technical findings or independently verify the original observations.
