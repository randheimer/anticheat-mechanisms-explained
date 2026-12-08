[Home](../../README.md) / [BattlEye](../../BATTLEYE_RUNTIME_ANALYSIS.md) / Chapter 2 of 4

<img src="../../assets/battleye-chapter.svg" width="100%" alt="BattlEye research documentation" />

# 2. Hardware Identification (HWID) Telemetry

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

[← Previous chapter](./01-architecture.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./03-kernel-integrity.md)


## On this page

- [HWID identifier system](#hwid-identifier-system)
- [2.1 ACPI Table Parsing (HalAcpiGetTableEx)](#21-acpi-table-parsing-halacpigettableex)
- [2.2 Storage & Drive Identifiers (ATA / NVMe / SCSI)](#22-storage--drive-identifiers-ata--nvme--scsi)
- [2.3 Filesystem, Volume & Partition GUIDs](#23-filesystem-volume--partition-guids)
- [2.4 SMBIOS / DMI Tables (0x67) & Physical Memory ROM Scanning](#24-smbios--dmi-tables-0x67--physical-memory-rom-scanning)
- [2.5 Network Interface (NIC) MAC Telemetry](#25-network-interface-nic-mac-telemetry)
- [2.6 GPU Adapter & Display EDID Telemetry](#26-gpu-adapter--display-edid-telemetry)
- [2.7 Boot Environment & Windows Installation Identifiers](#27-boot-environment--windows-installation-identifiers)

---

BattlEye extracts hardware serials, firmware tables, and filesystem descriptors across multiple kernel interfaces and registry keys to construct a machine fingerprint:

## HWID identifier system

- **1. ACPI Tables (TPM2, DSDT, FACP)** — HalAcpiGetTableEx ('TPM2', 'DSDT', 'FACP', 'WAET', 'HPET')
- **2. Storage Drive Hardware Data** — ATA IDENTIFY / SMART Drive Data / SCSI Page 0x80 Serial
- **3. Filesystem & Volume Serial** — FileFsVolumeInformation (Serial: 0x7B8C4D1E, Label)
- **4. Partition & GPT Disk Layout** — IOCTL\_DISK\_GET\_DRIVE\_LAYOUT\_EX (DiskId GUID & Partitions)
- **5. NTFS USN Journal Metadata** — FSCTL\_QUERY\_USN\_JOURNAL (UsnJournalID, NextUsn)
- **6. SMBIOS / DMI Tables (0x67)** — Type 0 (BIOS), 1 (UUID), 2 (Baseboard), 3 (Chassis), 4
- **7. Physical Memory ROM Scanning** — 0x000F0000 - 0x000FFFFF Physical Memory Scan (\_SM\_ Anchor)
- **8. NIC MAC & Network Registry** — IOCTL\_NDIS\_QUERY\_GLOBAL\_STATS (OID\_802\_3\_PERMANENT\_ADDR)
- **9. GPU Adapter & Monitor EDID** — PCI Config Space (0x10DE/0x2704), Registry EDID Blob
- **10. Boot Environment (0x5A)** — BootIdentifier GUID \{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745\}
- **11. TPM 2.0 Security Capabilities** — IOCTL\_TPM\_SUBMIT\_COMMAND (GetCapability, PCR 0..7 SHA256)
- **12. Windows OS Installation GUIDs** — Cryptography\\MachineGuid, BuildGUID, ProductId, InstallDate

## 2.1 ACPI Table Parsing (`HalAcpiGetTableEx`)

- **API:** `HalAcpiGetTableEx(Signature, Instance, &OutTable, &OutSize)`
- **Signatures Queried:**
  - **`'TPM2'` (`0x324D5054`)**: Trusted Platform Module 2.0 ACPI descriptor, verifying OEM ID (`"AMD   "` / `"MSFT  "`), Control Area Physical Address (`0xFEE00000`), and Command-Response buffer engine configuration (`StartMethod = 7`).
  - **`'FACP'` (`0x50434146`)**: Fixed ACPI Description Table, containing hardware flags, power management timers, and firmware control vectors.
  - **`'DSDT'` (`0x54445344`)**: Differentiated System Description Table, hashed to generate a persistent signature of motherboard AML bytecode.
  - **`'WAET'` / `'HPET'`**: High Precision Event Timer configuration tables used for hardware clock frequency baseline validation.

## 2.2 Storage & Drive Identifiers (ATA / NVMe / SCSI)

- **IOCTL Interfaces:**
  - `IOCTL_STORAGE_QUERY_PROPERTY` (`0x002D1400`): Queries `StorageDeviceProperty` returning Vendor ID (`Samsung`), Product ID (`SSD 980 PRO 1TB`), Product Revision, and Serial Number (`S5GXNX0T123456K`).
  - `SMART_RCV_DRIVE_DATA` (`0x0007C088`): Queries raw 512-byte ATA IDENTIFY structures, extracting word-swapped Model Number (words 27..46) and Serial Number (words 10..19).
  - `IOCTL_SCSI_PASS_THROUGH` (`0x0004D004`): Queries Vital Product Data (VPD) Page `0x80` (Unit Serial Number).

## 2.3 Filesystem, Volume & Partition GUIDs

- **Volume Serial & Label:** `ZwQueryVolumeInformationFile(FileFsVolumeInformation = 1)` retrieving the 32-bit volume creation serial (`0x7B8C4D1E`).
- **Volume Object ID:** `ZwQueryVolumeInformationFile(FileFsObjectIdInformation = 6)` retrieving the 16-byte raw Volume GUID (`{7B8C4D1E-1234-5678-9ABC-DEF012345678}`).
- **GPT Layout:** `IOCTL_DISK_GET_DRIVE_LAYOUT_EX` (`0x00070050`) returning GUID Partition Table `DiskId` GUID and individual partition GUIDs.
- **USN Journal ID:** `FSCTL_QUERY_USN_JOURNAL` (`0x000900F4`) extracting 64-bit `UsnJournalID = 0x01DA4E2012345678`.

## 2.4 SMBIOS / DMI Tables (`0x67`) & Physical Memory ROM Scanning

- **Kernel API:** `NtQuerySystemInformation(SystemFirmwareTableInformation = 0x67)` with provider `'RSMB'`.
- **Structures Processed:**
  - **Type 0 (BIOS):** Vendor (`American Megatrends Inc.`), Version (`3202`), Release Date (`01/15/2024`).
  - **Type 1 (System):** Manufacturer (`ASUSTeK COMPUTER INC.`), Product Name, Universal Unique Identifier (UUID).
  - **Type 2 (Baseboard):** Motherboard Serial Number (`MB-98237401923`), Asset Tag.
  - **Type 3 (Chassis):** Enclosure Serial Number (`CH-84920193821`).
  - **Type 4 (Processor):** CPU Serial, Family, Processor ID, and CPU Brand String (`AMD Ryzen 7 7800X3D`).
- **Physical Memory Range:** Scans physical memory range `0x000F0000 - 0x000FFFFF` using physical mapping interfaces to locate `_SM_` / `_DMI_` anchor headers.

## 2.5 Network Interface (NIC) MAC Telemetry

- **IOCTL API:** `ZwDeviceIoControlFile(IOCTL_NDIS_QUERY_GLOBAL_STATS = 0x00170002)`
- **OIDs Queried:**
  - `OID_802_3_PERMANENT_ADDRESS` (`0x01010101`): Hardware burned-in MAC address.
  - `OID_802_3_CURRENT_ADDRESS` (`0x01010102`): Current active MAC address (detects software MAC spoofing if differing from permanent address).
- **Registry Fallback:** Inspects `\Registry\Machine\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\{GUID}`.

## 2.6 GPU Adapter & Display EDID Telemetry

- **PCI Configuration Space:** Reads Bus 1, Device 0 PCI configuration space via `HalGetBusDataByOffset` (PCI Vendor: `0x10DE`, Device: `0x2704`, Subsystem: `0x16F410DE`).
- **Display EDID:** Launcher service and kernel driver query `SYSTEM\CurrentControlSet\Enum\DISPLAY\...\Device Parameters\EDID` extracting the raw 128-byte monitor serial, manufacturing date, and display descriptor.

## 2.7 Boot Environment & Windows Installation Identifiers

- **Boot Environment:** `NtQuerySystemInformation(SystemBootEnvironmentInformation = 0x5A)` retrieving `BootIdentifier` GUID (`{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}`) and `FirmwareType` (`2` = UEFI).
- **Registry Identifiers:**
  - `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`
  - `HKLM\SYSTEM\CurrentControlSet\Control\IDConfigDB\Hardware Profiles\0001\HwProfileGuid`
  - `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProductId`
  - `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate`

---


---

[← Previous chapter](./01-architecture.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./03-kernel-integrity.md)
