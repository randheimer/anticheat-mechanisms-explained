# BattlEye Kernel Module (BEDaisy.sys) Technical Architecture & Telemetry Analysis

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

---

## 1. Architecture & Thread Lifecycle

`BEDaisy.sys` implements a multi-threaded architecture consisting of a primary dispatch thread, asynchronous synchronization mutexes, periodic timing routines, and background worker threads.

| Component / Thread | Role | APIs & Kernel Mechanisms | Technical Implementation |
|---|---|---|---|
| **Thread 1: Main Dispatch & Init** | **DriverEntry & System Registration** | `DriverEntry`, `IoCreateDevice`, `IoCreateSymbolicLink`, `ObRegisterCallbacks`, `ZwOpenSection` | Creates the driver device object (`\Device\BEDaisy`), registers Process/Thread creation and handle duplication filter callbacks (`ObRegisterCallbacks`), queries ACPI tables via `HalAcpiGetTableEx`, and audits `\Device\PhysicalMemory` section handles. |
| **Thread 2: Watchdog & Timing** | **Timing & Latency Monitor** | `RDTSC`, `KeDelayExecutionThread`, `KeQuerySystemTimePrecise` | Executes continuous 5.0-second watchdog cycles tracking instruction pointer (RIP) progression across driver code segments (`drv+0x6359cb`, `drv+0x57ec22`, `drv+0x420b3f`, `drv+0x704bb2`) to detect debugger stalls, hypervisor execution pauses, or clock warping. |
| **Thread 3: Module Text Sweeper (Worker 256)** | **Disk vs Memory Text Section Verifier** | `PsLoadedModuleList`, `ZwOpenFile`, `NtReadFile`, `KeReleaseMutex`, `ZwCreateSection`, `ZwMapViewOfSection` | Iterates all loaded drivers in `PsLoadedModuleList` (152+ modules). Reads 4096-byte blocks from disk via `NtReadFile` and compares them against loaded memory pages, calculating cryptographic checksum seeds (`Seed: ...`). Maps `ntdll.dll` and `win32kbase.sys` to audit export tables and Shadow SSDT structures. |
| **Thread 4: Memory & Handle Scanner** | **Process & Physical Memory Auditor** | `ZwQuerySystemInformation(0x5)`, `MmIsAddressValid`, `ProbeForRead`, `PsSuspendProcess`, `PsResumeProcess` | Iterates active user-mode processes and kernel handle tables, scanning process virtual memory for injected dynamic link libraries, RWX memory regions, and unsigned code sections while temporarily suspending target processes. |
| **Thread 5: Client Communication** | **Game IOCTL Dispatcher** | `ZwDeviceIoControlFile`, `IRP_MJ_DEVICE_CONTROL` | Handles encryption, decryption, and secure packet queuing between `BEDaisy.sys`, `BEService.exe` (User-Mode Service), and the game client binary (`BEClient_x64.dll`). |

---

## 2. Hardware Identification (HWID) Telemetry

BattlEye extracts hardware serials, firmware tables, and filesystem descriptors across multiple kernel interfaces and registry keys to construct a machine fingerprint:

```
+-----------------------------------------------------------------------------------------------+
|                                  HWID IDENTIFIER SYSTEM                                       |
+------------------------------------+----------------------------------------------------------+
| 1. ACPI Tables (TPM2, DSDT, FACP)  | HalAcpiGetTableEx ('TPM2', 'DSDT', 'FACP', 'WAET', 'HPET')|
| 2. Storage Drive Hardware Data     | ATA IDENTIFY / SMART Drive Data / SCSI Page 0x80 Serial  |
| 3. Filesystem & Volume Serial      | FileFsVolumeInformation (Serial: 0x7B8C4D1E, Label)      |
| 4. Partition & GPT Disk Layout     | IOCTL_DISK_GET_DRIVE_LAYOUT_EX (DiskId GUID & Partitions)|
| 5. NTFS USN Journal Metadata       | FSCTL_QUERY_USN_JOURNAL (UsnJournalID, NextUsn)          |
| 6. SMBIOS / DMI Tables (0x67)      | Type 0 (BIOS), 1 (UUID), 2 (Baseboard), 3 (Chassis), 4   |
| 7. Physical Memory ROM Scanning    | 0x000F0000 - 0x000FFFFF Physical Memory Scan (_SM_ Anchor)|
| 8. NIC MAC & Network Registry      | IOCTL_NDIS_QUERY_GLOBAL_STATS (OID_802_3_PERMANENT_ADDR) |
| 9. GPU Adapter & Monitor EDID      | PCI Config Space (0x10DE/0x2704), Registry EDID Blob     |
| 10. Boot Environment (0x5A)        | BootIdentifier GUID {5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}|
| 11. TPM 2.0 Security Capabilities  | IOCTL_TPM_SUBMIT_COMMAND (GetCapability, PCR 0..7 SHA256)|
| 12. Windows OS Installation GUIDs  | Cryptography\MachineGuid, BuildGUID, ProductId, InstallDate|
+------------------------------------+----------------------------------------------------------+
```

### 2.1 ACPI Table Parsing (`HalAcpiGetTableEx`)
* **API:** `HalAcpiGetTableEx(Signature, Instance, &OutTable, &OutSize)`
* **Signatures Queried:**
  - **`'TPM2'` (`0x324D5054`)**: Trusted Platform Module 2.0 ACPI descriptor, verifying OEM ID (`"AMD   "` / `"MSFT  "`), Control Area Physical Address (`0xFEE00000`), and Command-Response buffer engine configuration (`StartMethod = 7`).
  - **`'FACP'` (`0x50434146`)**: Fixed ACPI Description Table, containing hardware flags, power management timers, and firmware control vectors.
  - **`'DSDT'` (`0x54445344`)**: Differentiated System Description Table, hashed to generate a persistent signature of motherboard AML bytecode.
  - **`'WAET'` / `'HPET'`**: High Precision Event Timer configuration tables used for hardware clock frequency baseline validation.

### 2.2 Storage & Drive Identifiers (ATA / NVMe / SCSI)
* **IOCTL Interfaces:**
  - `IOCTL_STORAGE_QUERY_PROPERTY` (`0x002D1400`): Queries `StorageDeviceProperty` returning Vendor ID (`Samsung`), Product ID (`SSD 980 PRO 1TB`), Product Revision, and Serial Number (`S5GXNX0T123456K`).
  - `SMART_RCV_DRIVE_DATA` (`0x0007C088`): Queries raw 512-byte ATA IDENTIFY structures, extracting word-swapped Model Number (words 27..46) and Serial Number (words 10..19).
  - `IOCTL_SCSI_PASS_THROUGH` (`0x0004D004`): Queries Vital Product Data (VPD) Page `0x80` (Unit Serial Number).

### 2.3 Filesystem, Volume & Partition GUIDs
* **Volume Serial & Label:** `ZwQueryVolumeInformationFile(FileFsVolumeInformation = 1)` retrieving the 32-bit volume creation serial (`0x7B8C4D1E`).
* **Volume Object ID:** `ZwQueryVolumeInformationFile(FileFsObjectIdInformation = 6)` retrieving the 16-byte raw Volume GUID (`{7B8C4D1E-1234-5678-9ABC-DEF012345678}`).
* **GPT Layout:** `IOCTL_DISK_GET_DRIVE_LAYOUT_EX` (`0x00070050`) returning GUID Partition Table `DiskId` GUID and individual partition GUIDs.
* **USN Journal ID:** `FSCTL_QUERY_USN_JOURNAL` (`0x000900F4`) extracting 64-bit `UsnJournalID = 0x01DA4E2012345678`.

### 2.4 SMBIOS / DMI Tables (`0x67`) & Physical Memory ROM Scanning
* **Kernel API:** `NtQuerySystemInformation(SystemFirmwareTableInformation = 0x67)` with provider `'RSMB'`.
* **Structures Processed:**
  - **Type 0 (BIOS):** Vendor (`American Megatrends Inc.`), Version (`3202`), Release Date (`01/15/2024`).
  - **Type 1 (System):** Manufacturer (`ASUSTeK COMPUTER INC.`), Product Name, Universal Unique Identifier (UUID).
  - **Type 2 (Baseboard):** Motherboard Serial Number (`MB-98237401923`), Asset Tag.
  - **Type 3 (Chassis):** Enclosure Serial Number (`CH-84920193821`).
  - **Type 4 (Processor):** CPU Serial, Family, Processor ID, and CPU Brand String (`AMD Ryzen 7 7800X3D`).
* **Physical Memory Range:** Scans physical memory range `0x000F0000 - 0x000FFFFF` using physical mapping interfaces to locate `_SM_` / `_DMI_` anchor headers.

### 2.5 Network Interface (NIC) MAC Telemetry
* **IOCTL API:** `ZwDeviceIoControlFile(IOCTL_NDIS_QUERY_GLOBAL_STATS = 0x00170002)`
* **OIDs Queried:**
  - `OID_802_3_PERMANENT_ADDRESS` (`0x01010101`): Hardware burned-in MAC address.
  - `OID_802_3_CURRENT_ADDRESS` (`0x01010102`): Current active MAC address (detects software MAC spoofing if differing from permanent address).
* **Registry Fallback:** Inspects `\Registry\Machine\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces\{GUID}`.

### 2.6 GPU Adapter & Display EDID Telemetry
* **PCI Configuration Space:** Reads Bus 1, Device 0 PCI configuration space via `HalGetBusDataByOffset` (PCI Vendor: `0x10DE`, Device: `0x2704`, Subsystem: `0x16F410DE`).
* **Display EDID:** Launcher service and kernel driver query `SYSTEM\CurrentControlSet\Enum\DISPLAY\...\Device Parameters\EDID` extracting the raw 128-byte monitor serial, manufacturing date, and display descriptor.

### 2.7 Boot Environment & Windows Installation Identifiers
* **Boot Environment:** `NtQuerySystemInformation(SystemBootEnvironmentInformation = 0x5A)` retrieving `BootIdentifier` GUID (`{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}`) and `FirmwareType` (`2` = UEFI).
* **Registry Identifiers:**
  - `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`
  - `HKLM\SYSTEM\CurrentControlSet\Control\IDConfigDB\Hardware Profiles\0001\HwProfileGuid`
  - `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProductId`
  - `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate`

---

## 3. Kernel Integrity & Anti-Tamper Routines

### 3.1 Driver Text Section Integrity Sweeper (Worker 256)
BattlEye implements a systematic disk-to-memory kernel verification loop:

```
[PsLoadedModuleList] ──> Iterate 152+ Drivers
   ├──> ZwOpenFile("\SystemRoot\System32\drivers\<driver>.sys")
   ├──> NtReadFile(Handle, 4096 bytes) -> DiskBuffer
   ├──> Memory Read(LoadedModuleBase + RVA, 4096 bytes) -> MemoryBuffer
   ├──> Mask Relocation Fixups & Import Address Tables (IAT)
   ├──> Compute Checksum Hash (Rolling Seed Calculation)
   └──> KeReleaseMutex & Advance to next 4KB block
```

1. **Module Traversal:** Traverses all loaded drivers registered in `PsLoadedModuleList` (from `ntoskrnl.exe`, `hal.dll`, `fltmgr.sys`, down to system drivers such as `cng.sys`, `CLFS.SYS`, `tm.sys`, `winaccel.sys`, `PSHED.dll`, `BOOTVID.dll`, `FLTMGR.SYS`, `msrpc.sys`, `ksecdd.sys`, `clipsp.sys`, `cmimcext.sys`, `werkernel.sys`, `ntosext.sys`, `watchdog.sys`, `dxgkrnl.sys`, `win32k.sys`, `CI.dll`, `ACPI.sys`, `pci.sys`, `Ntfs.sys`, `ndis.sys`).
2. **Disk PE Reading:** Opens the original binary file from `\SystemRoot\System32\drivers\...` via `ZwOpenFile` and `NtReadFile`.
3. **Block Comparison:** Reads each 4096-byte page from disk and compares it against the in-memory code section at `DllBase + RVA`.
4. **Relocation & Import Masking:** Automatically masks out fixup relocations and import address tables (IAT), hashing only the executable opcode stream.
5. **Seed Generation:** Computes rolling checksum seeds (`Seed: 0x5ab`, `Seed: 0x65c`, `Seed: 0x7ba`, `Seed: 0x9fe`, `Seed: 0xc09`, `Seed: 0xe1a`, `Seed: 0x101d`...) packed into client heartbeat telemetry packets.
6. **Hook Detection:** Any inline detour, byte patch, or modified opcode in a system driver triggers a checksum mismatch.

### 3.2 Physical Memory Section Audit (`\Device\PhysicalMemory`)
* **Mechanism:** Opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and resolves the object via `ObReferenceObjectByHandle`.
* **Objective:** Inspects the kernel object header at negative offsets (`Object - 0x20`) and section control structures at positive offsets (`Object + 0x28`..`0x40`).
* **Detection Goal:** Verifies that the physical memory section object has not been hooked, cloaked, or redirected by third-party drivers or Direct Kernel Object Manipulation (DKOM).

### 3.3 Shadow SSDT & Win32k Syscall Inspection
1. **Module Mapping:** Opens and maps `ntdll.dll`, `win32kbase.sys`, and `win32kfull.sys` into memory views via `ZwCreateSection` and `ZwMapViewOfSection`.
2. **Export Parsing:** Locates the Win32k system call dispatch table and compares syscall indices against `KeServiceDescriptorTableShadow`.
3. **Syscall Integrity:** Identifies GDI/User syscall hooks used by capture filters, overlay injectors, or execution hooks.

### 3.4 Object Callbacks & Handle Access Filtering
* **API:** `ObRegisterCallbacks`
* **Operations Filtered:**
  - `OB_OPERATION_HANDLE_CREATE` & `OB_OPERATION_HANDLE_DUPLICATE` registered on `PsProcessType` and `PsThreadType`.
  - Strips dangerous access masks (`PROCESS_VM_READ`, `PROCESS_VM_WRITE`, `PROCESS_VM_OPERATION`, `PROCESS_CREATE_THREAD`, `THREAD_SET_CONTEXT`) from all external callers targeting the game process.

### 3.5 Kernel Debugger & Hypervisor Timing Probes
* **Debugger Flags:** Inspects `KdDebuggerEnabled` (`0x00`), `KdDebuggerNotPresent` (`0x01`), and `KdEnteredDebugger` (`0x00`).
* **Timing & RDTSC Differential:**
  - Measures cycle counts between consecutive assembly instructions using `RDTSC` / `RDTSCP` (observed at `drv+0x76e23f`).
  - An instruction sequence that takes ~30 cycles on bare metal will take >1,000 cycles if intercepted by a hypervisor VM-Exit (such as an EPT page hook or CR3 transition).
  - Flags anomalous cycle spikes indicative of hypervisor-based execution tracing.

---

## 4. Technical Comparison: BattlEye vs. EasyAntiCheat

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
