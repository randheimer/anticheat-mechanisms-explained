[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 2 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 2. Hardware Identification (HWID) & Platform Telemetry

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./01-architecture.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./03-loaded-modules.md)

## On this page

- [Platform telemetry overview](#platform-telemetry-overview)
- [Static versus runtime analysis](#static-versus-runtime-analysis)
- [HWID identifier system](#hwid-identifier-system)
- [2.1 Boot Identifier GUID (0x5A)](#21-boot-identifier-guid-0x5a)
- [2.2 BCD Integrity Policy Element (0x16000049)](#22-bcd-integrity-policy-element-0x16000049)
- [2.3 TimeZone & Localization Telemetry (0x16)](#23-timezone--localization-telemetry-0x16)
- [2.4 Hypervisor Shared Page (0xC5) & Microsoft Hv Handling](#24-hypervisor-shared-page-0xc5--microsoft-hv-handling)
- [2.5 Storage & Disk Hardware Telemetry](#25-storage--disk-hardware-telemetry)
- [2.6 Partition & Volume GUIDs](#26-partition--volume-guids)
- [2.7 Volume Object ID](#27-volume-object-id)
- [2.8 USN Journal Metadata](#28-usn-journal-metadata)
- [2.9 NVIDIA GPU Hardware Telemetry](#29-nvidia-gpu-hardware-telemetry)
- [2.10 Network Interface (NIC) MAC Telemetry](#210-network-interface-nic-mac-telemetry)
- [2.11 Firmware & SMBIOS Tables (0x67)](#211-firmware--smbios-tables-0x67)
- [2.12 UEFI NVRAM Secure Boot Variables](#212-uefi-nvram-secure-boot-variables)
- [2.13 TPM 2.0 Security Information (0x88)](#213-tpm-20-security-information-0x88)
- [2.14 Windows Registry GUIDs & Telemetry](#214-windows-registry-guids--telemetry)

---

## Platform telemetry overview

The source examines hardware-level telemetry and platform security across several categories.

- **Firmware and platform:** ACPI, SMBIOS and TPM.
- **Storage and identity:** Disk and system identification.
- **PCIe and DMA:** Device and platform monitoring.
- **IOMMU:** Hardware isolation and translation.
- **USB and HID:** Input-device environment.
- **CPU and virtualization:** Processor and hypervisor-related observations.

## Static versus runtime analysis

The source discusses privileged instruction occurrences in the driver as part of static analysis. Instruction occurrences and runtime execution are distinct kinds of evidence.

---

EasyAntiCheat gathers hardware identifiers across multiple kernel interfaces and registry hierarchies to construct a machine fingerprint:

## HWID identifier system

- **1. Boot Environment (0x5A)** — BootIdentifier GUID \{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745\}
- **2. BCD Integrity Policy Element** — BCD 0x16000049 (BcdLibraryBoolean\_DisableIntegrityChecks)
- **3. TimeZone & Clock Profiling (0x16)** — SystemSetTimeZoneInformation (Bias, Skew, Daylight Rules)
- **4. Hypervisor Shared Page (0xC5)** — HypervisorSharedUserVa (Hyper-V / Root Partition)
- **5. Storage & Disks** — ATA IDENTIFY / SMART Drive Data / SCSI Page 0x80 Serial
- **6. Partition & Volume GUIDs** — GPT DiskId & PartitionId (IOCTL 0x00070050)
- **7. Volume Object ID** — FileFsObjectIdInformation (Class 6 Volume GUID)
- **8. USN Journal Metadata** — FSCTL\_QUERY\_USN\_JOURNAL (UsnJournalID)
- **9. NVIDIA GPU UUID & Escapes** — NV2080\_CTRL\_CMD\_GPU\_GET\_UUID (GPU-5a3f9eb2-...) + EDID
- **10. NIC MAC Addresses** — OID\_802\_3\_PERMANENT\_ADDRESS (0x01010101)
- **11. Firmware & SMBIOS (0x67)** — Raw SMBIOS Types 0, 1, 2, 3, 4, 17 + Physical ROM Scan
- **12. UEFI NVRAM Variables** — SecureBoot, SetupMode, VendorKeys, OfflineUniqueId GUID
- **13. TPM 2.0 Root of Trust** — SystemTrustedPlatformModuleInformation (0x88) + TPM2 PCR
- **14. Service State Telemetry** — Wow6432Node\\EasyAntiCheat\_EOS (ErrRpt\_LastInitInfo1/2)

## 2.1 Boot Identifier GUID (`0x5A`)

- **API:** `NtQuerySystemInformation(SystemBootEnvironmentInformation = 0x5A)`
- **Data Collected:**
  - `BootIdentifier`: `{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}` (128-bit GUID)
  - `FirmwareType`: `UEFI (2)` vs `Legacy BIOS (1)`
  - `BootFlags`: `0x1` (Normal Boot bitmask)
- **Purpose:** The `BootIdentifier` is a permanent 128-bit GUID generated during Windows installation and stored in the EFI System Partition (ESP). EAC anchors its persistent machine identity to this GUID across normal system reboots and physical OS installations.

## 2.2 BCD Integrity Policy Element (`0x16000049`)

- **Registry Key:** `\Registry\Machine\BCD00000000\Objects\{BootIdentifier}\Elements\16000049\Element`
- **APIs Used:** `NtOpenKey`, `NtQueryValueKey`
- **Element Definition:** **`0x16000049`** represents `BcdLibraryBoolean_DisableIntegrityChecks` (`nointegritychecks` / `testsigning`).
- **Purpose:** EAC uses the `BootIdentifier` GUID from `0x5A` to navigate directly into the active BCD boot object in the registry to verify whether Test Signing mode is enabled or Driver Signature Enforcement (DSE) is disabled.

## 2.3 TimeZone & Localization Telemetry (`0x16`)

- **API:** `NtQuerySystemInformation(SystemSetTimeZoneInformation = 0x16)`
- **Execution Flow:** Dynamic 2-stage allocation: Initial query with `0x1000` bytes returns `STATUS_INFO_LENGTH_MISMATCH` (`0xc0000004`) requiring `0x16420` bytes; second query allocates `0x2c840` bytes to retrieve complete `RTL_TIME_ZONE_INFORMATION`.
- **Telemetry Gathered:** System time bias, standard/daylight transition rules, and clock frequency to fingerprint geographical localization and detect anti-analysis time acceleration.

## 2.4 Hypervisor Shared Page (`0xC5`) & Microsoft Hv Handling

- **API:** `NtQuerySystemInformation(SystemHypervisorSharedPageInformation = 0xC5)`
- **Data Collected:** `HypervisorSharedUserVa` (`0xFFFFF78000001000`)
- **Core Mechanisms:**
  1. **Bare Metal vs Hyper-V Root Partition Detection:** Returns `0x0` (NULL) on bare metal; returns `0xFFFFF78000001000` when Hyper-V, VBS, or HVCI is active.
  2. **Microsoft Hyper-V Integration:** Genuine Microsoft Hyper-V root partitions are fully supported. EAC queries `SystemCodeIntegrityPolicyInformation` (`0x91`) to confirm HVCI/DSE enforcement and uses `QpcMultiplier` / `QpcBias` from the shared page to calibrate its internal watchdog timing.
  3. **Rogue Hypervisor Detection:** Identifies hypervisors that spoof CPUID `0x40000000` (`"Microsoft Hv"`) but fail to map the genuine `0xC5` shared page or miscalculate synthetic MSRs (`0x40000020`). Exposes EPT VM-Exit latency spikes (>1,000 cycles vs ~30 cycles) by comparing raw `RDTSC` against the shared reference clock.

## 2.5 Storage & Disk Hardware Telemetry

- **IOCTL Interfaces:**
  - `IOCTL_STORAGE_QUERY_PROPERTY` (`0x002D1400`): Queries `StorageDeviceProperty` (Vendor: `Samsung`, Product: `SSD 980 PRO 1TB`, Serial: `S5GXNX0T123456K`) and `StorageDeviceUniqueIdProperty`.
  - `SMART_RCV_DRIVE_DATA` (`0x0007C088`) & `IOCTL_ATA_PASS_THROUGH` (`0x0004D02C`): Reads raw 512-byte ATA IDENTIFY data with word-swapped serial strings.
  - `IOCTL_SCSI_PASS_THROUGH` (`0x0004D004`): Queries Vital Product Data (VPD) Page `0x80` (Unit Serial Number).

## 2.6 Partition & Volume GUIDs

- **IOCTLs Used:** `IOCTL_DISK_GET_DRIVE_LAYOUT_EX` (`0x00070050`) & `IOCTL_DISK_GET_PARTITION_INFO_EX` (`0x00070048`)
- **Data Returned:** GPT Disk GUID `{5A3F9EB2-4E1D-428B-5FB8-A42C45678B1F}`, Partition Unique GUIDs, Starting Offset, and Partition Length.
- **Volume Serial & Label:** `ZwQueryVolumeInformationFile(FileFsVolumeInformation = 1)` -> Serial: `0x7B8C4D1E`, Label: `Windows`.

## 2.7 Volume Object ID

- **API:** `ZwQueryVolumeInformationFile(FileFsObjectIdInformation = 6)`
- **Data Collected:** 16-byte raw Volume Object GUID `{7B8C4D1E-1234-5678-9ABC-DEF012345678}`.

## 2.8 USN Journal Metadata

- **FSCTL API:** `ZwFsControlFile(FSCTL_QUERY_USN_JOURNAL = 0x000900F4)`
- **Data Collected:** `UsnJournalID = 0x01DA4E2012345678`, `FirstUsn`, `NextUsn`, `LowestValidUsn`, `MaxUsn`.

## 2.9 NVIDIA GPU Hardware Telemetry

- **Device Control:** `ZwDeviceIoControlFile` on `\\Device\\NVCtrl` and `\\Device\\NVDA0`
- **NV2080 Commands:**
  - `NV2080_CTRL_CMD_GPU_GET_UUID` (`0x20800114`): Returns permanent GPU GUID (`GPU-5a3f9eb2-4e1d-428b-5fb8-a42c45678b1f`).
  - `NV2080_CTRL_CMD_GPU_GET_NAME_STRING` (`0x20800110`): String `NVIDIA GeForce RTX 4090`.
  - `NV2080_CTRL_CMD_GPU_GET_SERIAL_NUMBER` (`0x20800115`): Raw 16-byte board serial.
- **Registry EDID Fallback:** Reads `\Registry\Machine\SYSTEM\CurrentControlSet\Enum\DISPLAY\...\Device Parameters\EDID`.

## 2.10 Network Interface (NIC) MAC Telemetry

- **NDIS Queries:** `IOCTL_NDIS_QUERY_GLOBAL_STATS` (`0x00170002`)
- **OIDs:** `OID_802_3_PERMANENT_ADDRESS` (`0x01010101`) & `OID_802_3_CURRENT_ADDRESS` (`0x01010102`).
- **Registry Configuration:** Audits `Tcpip\Parameters\Interfaces\{GUID}` and `Ndis\Parameters` for virtual network adapters (VPNs, virtual switches, spoofers).

## 2.11 Firmware & SMBIOS Tables (`0x67`)

- **API:** `NtQuerySystemInformation(SystemFirmwareTableInformation = 0x67)` with provider `'RSMB'`.
- **Tables Processed:**
  - Type 0 (BIOS): Vendor, Version, Release Date.
  - Type 1 (System): Manufacturer, Product Name, System UUID.
  - Type 2 (Baseboard): Motherboard Serial Number & Asset Tag.
  - Type 3 (Chassis): Case Serial Number & Security Status.
  - Type 4 (Processor): CPU Serial Number, Processor ID, Core Count.
  - Type 17 (Memory Device): RAM Serial Numbers, Part Numbers, Manufacturer.

## 2.12 UEFI NVRAM Secure Boot Variables

- **API:** `ZwQuerySystemInformation` / `GetFirmwareEnvironmentVariable`
- **Variables Queried:**
  - `SecureBoot` GUID `{8be4df61-93ca-11d2-aa0d-00e098032b8c}`
  - `SetupMode` GUID `{8be4df61-93ca-11d2-aa0d-00e098032b8c}`
  - `VendorKeys` GUID `{d719b2cb-3d3a-4596-a3bc-dad00e67656f}`
  - `OfflineUniqueId` GUID `{eaec226f-c9a3-477a-a826-dd715562e918}`

## 2.13 TPM 2.0 Security Information (`0x88`)

- **API:** `NtQuerySystemInformation(SystemTrustedPlatformModuleInformation = 0x88)`
- **Data Collected:** TPM Hardware Present, Spec Version `2.0`, Manufacturer ID, PCR Bank Flags (SHA-256), and Platform Configuration Registers (PCR 0..7).

## 2.14 Windows Registry GUIDs & Telemetry

- `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`
- `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProductId`
- `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate`
- `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\BuildGUID`
- `HKLM\SYSTEM\CurrentControlSet\Control\IDConfigDB\Hardware Profiles\0001\HwProfileGuid`

---

---

[← Previous chapter](./01-architecture.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./03-loaded-modules.md)
