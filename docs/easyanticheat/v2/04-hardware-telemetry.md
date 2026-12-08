[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 5 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# Hardware and platform telemetry

[← Previous](03-kernel-security.md) · [V2 index](README.md) · [Next →](05-usermode-and-eos.md)

---

## Research scope

The source examines hardware-level telemetry and platform security across several categories.

- **Firmware and platform:** ACPI, SMBIOS and TPM.
- **Storage and identity:** Disk and system identification.
- **PCIe and DMA:** Device and platform monitoring.
- **IOMMU:** Hardware isolation and translation.
- **USB and HID:** Input-device environment.
- **CPU and virtualization:** Processor and hypervisor-related observations.

## Static versus runtime analysis

The source discusses privileged instruction occurrences in the driver as part of static analysis. Instruction occurrences and runtime execution are distinct kinds of evidence.

*Source: `docs/04_DMA_HWID_and_Hardware_Telemetry.md`.*

---

[← Previous](03-kernel-security.md) · [V2 index](README.md) · [Next →](05-usermode-and-eos.md)
