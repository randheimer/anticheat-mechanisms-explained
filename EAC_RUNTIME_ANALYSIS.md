# EasyAntiCheat Kernel Module (EasyAntiCheat_EOS.sys) Technical Architecture & Telemetry Analysis

> **Target Module & Game Environment**: EasyAntiCheat (`EasyAntiCheat_EOS.sys`) kernel driver deployment for **Fortnite (Epic Games / EOS)**.

---

## 1. Architecture & Thread Lifecycle

`EasyAntiCheat_EOS.sys` implements a synchronized multi-threaded architecture consisting of a primary dispatch routine, a periodic watchdog monitor, and 6 dedicated worker threads:

| Thread | Identifier | Role / Module | Core Mechanisms & APIs | Technical Implementation |
|---|---|---|---|---|
| **Thread 1** | Host TID `18460` | **Initialization, DriverEntry & Main Dispatch** | `DriverEntry`, `PsLoadedModuleList`, SSDT Hooking, BCD Queries, `\Control\CI` | Initializes engine state, audits 152 loaded drivers, checks BCD integrity flags (`0x16000049`), parses `ntdll.dll`/`win32u.dll` PE headers, sweeps certificate stores across all User hives, writes service telemetry to `Wow6432Node`, creates worker threads 256..261, and registers kernel callbacks. |
| **Thread 2** | Host TID `17704` | **Heartbeat & Watchdog Monitor** | `RDTSC`, Intel PT MSRs (`IA32_RTIT_*`), `IA32_DEBUGCTL` | Runs continuous 5.0-second watchdog cycles tracking instruction pointer (RIP) progression across driver code segments (`drv+0x3ec92`, `drv+0x1070bf4`, `drv+0x89b9e9`, `drv+0x65e60`), detecting single-stepping and debugger stalls. |
| **Thread 3** | Host TID `18320` (`Worker 256`) | **Inter-Thread Event Coordinator** | `KeWaitForSingleObject`, Semaphore `0xffffb000004e6058` | Executes an event synchronization wait loop coordinating background worker tasks and signaling execution completion. |
| **Thread 4** | Host TID `3944` (`Worker 257`) | **Thread Sweeper & Hypervisor Audit** | `PsLookupThreadByThreadId`, `0xC5`, `NtManageHotPatch` | System-wide TID crawl (TID 8..3672+), queries `SystemHypervisorSharedPageInformation` (`0xC5`), probes speculation MSR `0xC80` and kernel hotpatch status via `NtManageHotPatch`. |
| **Thread 5** | Host TID `19160` (`Worker 258`) | **Process Walk & SEH Unwinder** | `SystemProcessInformation` (`0x5`), `INT 1`/`INT 3`, Traps | Enumerates active processes; triggers intentional access violation at `drv+0x1012da` to validate SEH dispatch table unwinding across 4 frames to `drv+0x399909`. |
| **Thread 6** | Host TID `16256` (`Worker 259`) | **Kernel Driver Blacklist Sweep** | `SystemModuleInformation` (`0xB`), `RtlCompareString` | Iterates loaded system modules and executes string comparisons against reversing and cheating drivers (`Dbgv.sys`, `PROCMON23.sys`, `dbk64.sys`, etc.). |
| **Thread 7** | Host TID `7892` (`Worker 260`) | **Deep Process Audit & Secondary SEH Trap** | `SystemProcessInformation` (`0x5`), `PsLookupProcessByProcessId` | Deep inspection of specific processes, verifies process object headers, and executes secondary SEH frame validation. |
| **Thread 8** | Host TID `3304` (`Worker 261`) | **CatRoot & Catalog Trust Validation** | `ZwOpenFile`, `NtReadFile`, `\CatRoot\{F750E6C3...}` | Reads and cryptographically parses every security catalog file (`.cat`) in the system to verify Windows core package integrity. |

---

## 2. Hardware Identification (HWID) Telemetry

EasyAntiCheat gathers hardware identifiers across multiple kernel interfaces and registry hierarchies to construct a machine fingerprint:

```
+-----------------------------------------------------------------------------------------------+
|                                  HWID IDENTIFIER SYSTEM                                       |
+------------------------------------+----------------------------------------------------------+
| 1. Boot Environment (0x5A)         | BootIdentifier GUID {5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}|
| 2. BCD Integrity Policy Element    | BCD 0x16000049 (BcdLibraryBoolean_DisableIntegrityChecks)|
| 3. TimeZone & Clock Profiling (0x16)| SystemSetTimeZoneInformation (Bias, Skew, Daylight Rules) |
| 4. Hypervisor Shared Page (0xC5)   | HypervisorSharedUserVa (Hyper-V / Root Partition)        |
| 5. Storage & Disks                 | ATA IDENTIFY / SMART Drive Data / SCSI Page 0x80 Serial  |
| 6. Partition & Volume GUIDs        | GPT DiskId & PartitionId (IOCTL 0x00070050)              |
| 7. Volume Object ID                | FileFsObjectIdInformation (Class 6 Volume GUID)          |
| 8. USN Journal Metadata            | FSCTL_QUERY_USN_JOURNAL (UsnJournalID)                   |
| 9. NVIDIA GPU UUID & Escapes       | NV2080_CTRL_CMD_GPU_GET_UUID (GPU-5a3f9eb2-...) + EDID   |
| 10. NIC MAC Addresses              | OID_802_3_PERMANENT_ADDRESS (0x01010101)                 |
| 11. Firmware & SMBIOS (0x67)       | Raw SMBIOS Types 0, 1, 2, 3, 4, 17 + Physical ROM Scan   |
| 12. UEFI NVRAM Variables           | SecureBoot, SetupMode, VendorKeys, OfflineUniqueId GUID  |
| 13. TPM 2.0 Root of Trust          | SystemTrustedPlatformModuleInformation (0x88) + TPM2 PCR |
| 14. Service State Telemetry        | Wow6432Node\EasyAntiCheat_EOS (ErrRpt_LastInitInfo1/2)   |
+------------------------------------+----------------------------------------------------------+
```

### 2.1 Boot Identifier GUID (`0x5A`)
* **API:** `NtQuerySystemInformation(SystemBootEnvironmentInformation = 0x5A)`
* **Data Collected:**
  - `BootIdentifier`: `{5a3f9eb2-4e1d-428b-2ca4-b85f1f8b6745}` (128-bit GUID)
  - `FirmwareType`: `UEFI (2)` vs `Legacy BIOS (1)`
  - `BootFlags`: `0x1` (Normal Boot bitmask)
* **Purpose:** The `BootIdentifier` is a permanent 128-bit GUID generated during Windows installation and stored in the EFI System Partition (ESP). EAC anchors its persistent machine identity to this GUID across normal system reboots and physical OS installations.

### 2.2 BCD Integrity Policy Element (`0x16000049`)
* **Registry Key:** `\Registry\Machine\BCD00000000\Objects\{BootIdentifier}\Elements\16000049\Element`
* **APIs Used:** `NtOpenKey`, `NtQueryValueKey`
* **Element Definition:** **`0x16000049`** represents `BcdLibraryBoolean_DisableIntegrityChecks` (`nointegritychecks` / `testsigning`).
* **Purpose:** EAC uses the `BootIdentifier` GUID from `0x5A` to navigate directly into the active BCD boot object in the registry to verify whether Test Signing mode is enabled or Driver Signature Enforcement (DSE) is disabled.

### 2.3 TimeZone & Localization Telemetry (`0x16`)
* **API:** `NtQuerySystemInformation(SystemSetTimeZoneInformation = 0x16)`
* **Execution Flow:** Dynamic 2-stage allocation: Initial query with `0x1000` bytes returns `STATUS_INFO_LENGTH_MISMATCH` (`0xc0000004`) requiring `0x16420` bytes; second query allocates `0x2c840` bytes to retrieve complete `RTL_TIME_ZONE_INFORMATION`.
* **Telemetry Gathered:** System time bias, standard/daylight transition rules, and clock frequency to fingerprint geographical localization and detect anti-analysis time acceleration.

### 2.4 Hypervisor Shared Page (`0xC5`) & Microsoft Hv Handling
* **API:** `NtQuerySystemInformation(SystemHypervisorSharedPageInformation = 0xC5)`
* **Data Collected:** `HypervisorSharedUserVa` (`0xFFFFF78000001000`)
* **Core Mechanisms:**
  1. **Bare Metal vs Hyper-V Root Partition Detection:** Returns `0x0` (NULL) on bare metal; returns `0xFFFFF78000001000` when Hyper-V, VBS, or HVCI is active.
  2. **Microsoft Hyper-V Integration:** Genuine Microsoft Hyper-V root partitions are fully supported. EAC queries `SystemCodeIntegrityPolicyInformation` (`0x91`) to confirm HVCI/DSE enforcement and uses `QpcMultiplier` / `QpcBias` from the shared page to calibrate its internal watchdog timing.
  3. **Rogue Hypervisor Detection:** Identifies hypervisors that spoof CPUID `0x40000000` (`"Microsoft Hv"`) but fail to map the genuine `0xC5` shared page or miscalculate synthetic MSRs (`0x40000020`). Exposes EPT VM-Exit latency spikes (>1,000 cycles vs ~30 cycles) by comparing raw `RDTSC` against the shared reference clock.

### 2.5 Storage & Disk Hardware Telemetry
* **IOCTL Interfaces:**
  - `IOCTL_STORAGE_QUERY_PROPERTY` (`0x002D1400`): Queries `StorageDeviceProperty` (Vendor: `Samsung`, Product: `SSD 980 PRO 1TB`, Serial: `S5GXNX0T123456K`) and `StorageDeviceUniqueIdProperty`.
  - `SMART_RCV_DRIVE_DATA` (`0x0007C088`) & `IOCTL_ATA_PASS_THROUGH` (`0x0004D02C`): Reads raw 512-byte ATA IDENTIFY data with word-swapped serial strings.
  - `IOCTL_SCSI_PASS_THROUGH` (`0x0004D004`): Queries Vital Product Data (VPD) Page `0x80` (Unit Serial Number).

### 2.6 Partition & Volume GUIDs
* **IOCTLs Used:** `IOCTL_DISK_GET_DRIVE_LAYOUT_EX` (`0x00070050`) & `IOCTL_DISK_GET_PARTITION_INFO_EX` (`0x00070048`)
* **Data Returned:** GPT Disk GUID `{5A3F9EB2-4E1D-428B-5FB8-A42C45678B1F}`, Partition Unique GUIDs, Starting Offset, and Partition Length.
* **Volume Serial & Label:** `ZwQueryVolumeInformationFile(FileFsVolumeInformation = 1)` -> Serial: `0x7B8C4D1E`, Label: `Windows`.

### 2.7 Volume Object ID
* **API:** `ZwQueryVolumeInformationFile(FileFsObjectIdInformation = 6)`
* **Data Collected:** 16-byte raw Volume Object GUID `{7B8C4D1E-1234-5678-9ABC-DEF012345678}`.

### 2.8 USN Journal Metadata
* **FSCTL API:** `ZwFsControlFile(FSCTL_QUERY_USN_JOURNAL = 0x000900F4)`
* **Data Collected:** `UsnJournalID = 0x01DA4E2012345678`, `FirstUsn`, `NextUsn`, `LowestValidUsn`, `MaxUsn`.

### 2.9 NVIDIA GPU Hardware Telemetry
* **Device Control:** `ZwDeviceIoControlFile` on `\\Device\\NVCtrl` and `\\Device\\NVDA0`
* **NV2080 Commands:**
  - `NV2080_CTRL_CMD_GPU_GET_UUID` (`0x20800114`): Returns permanent GPU GUID (`GPU-5a3f9eb2-4e1d-428b-5fb8-a42c45678b1f`).
  - `NV2080_CTRL_CMD_GPU_GET_NAME_STRING` (`0x20800110`): String `NVIDIA GeForce RTX 4090`.
  - `NV2080_CTRL_CMD_GPU_GET_SERIAL_NUMBER` (`0x20800115`): Raw 16-byte board serial.
* **Registry EDID Fallback:** Reads `\Registry\Machine\SYSTEM\CurrentControlSet\Enum\DISPLAY\...\Device Parameters\EDID`.

### 2.10 Network Interface (NIC) MAC Telemetry
* **NDIS Queries:** `IOCTL_NDIS_QUERY_GLOBAL_STATS` (`0x00170002`)
* **OIDs:** `OID_802_3_PERMANENT_ADDRESS` (`0x01010101`) & `OID_802_3_CURRENT_ADDRESS` (`0x01010102`).
* **Registry Configuration:** Audits `Tcpip\Parameters\Interfaces\{GUID}` and `Ndis\Parameters` for virtual network adapters (VPNs, virtual switches, spoofers).

### 2.11 Firmware & SMBIOS Tables (`0x67`)
* **API:** `NtQuerySystemInformation(SystemFirmwareTableInformation = 0x67)` with provider `'RSMB'`.
* **Tables Processed:**
  - Type 0 (BIOS): Vendor, Version, Release Date.
  - Type 1 (System): Manufacturer, Product Name, System UUID.
  - Type 2 (Baseboard): Motherboard Serial Number & Asset Tag.
  - Type 3 (Chassis): Case Serial Number & Security Status.
  - Type 4 (Processor): CPU Serial Number, Processor ID, Core Count.
  - Type 17 (Memory Device): RAM Serial Numbers, Part Numbers, Manufacturer.

### 2.12 UEFI NVRAM Secure Boot Variables
* **API:** `ZwQuerySystemInformation` / `GetFirmwareEnvironmentVariable`
* **Variables Queried:**
  - `SecureBoot` GUID `{8be4df61-93ca-11d2-aa0d-00e098032b8c}`
  - `SetupMode` GUID `{8be4df61-93ca-11d2-aa0d-00e098032b8c}`
  - `VendorKeys` GUID `{d719b2cb-3d3a-4596-a3bc-dad00e67656f}`
  - `OfflineUniqueId` GUID `{eaec226f-c9a3-477a-a826-dd715562e918}`

### 2.13 TPM 2.0 Security Information (`0x88`)
* **API:** `NtQuerySystemInformation(SystemTrustedPlatformModuleInformation = 0x88)`
* **Data Collected:** TPM Hardware Present, Spec Version `2.0`, Manufacturer ID, PCR Bank Flags (SHA-256), and Platform Configuration Registers (PCR 0..7).

### 2.14 Windows Registry GUIDs & Telemetry
* `HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid`
* `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProductId`
* `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\InstallDate`
* `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\BuildGUID`
* `HKLM\SYSTEM\CurrentControlSet\Control\IDConfigDB\Hardware Profiles\0001\HwProfileGuid`

---

## 3. Loaded System Modules Audited (152 Drivers)

During startup, `EasyAntiCheat_EOS.sys` iterates the complete `PsLoadedModuleList` linked list, resolving and validating PE headers for all 152 active kernel drivers:

| Index | Module Name | Role / Description | Index | Module Name | Role / Description |
|---|---|---|---|---|---|
| **1** | `ntoskrnl.exe` | Windows NT Operating System Kernel | **77** | `netbt.sys` | NetBIOS over TCP/IP |
| **2** | `hal.dll` | Hardware Abstraction Layer | **78** | `pacer.sys` | QoS Packet Scheduler |
| **3** | `kd.dll` | Kernel Debugger Stub | **79** | `ndiscap.sys` | NDIS Packet Capture Filter |
| **4** | `symcryptk.dll`| SymCrypt Cryptographic Engine | **80** | `netbios.sys` | NetBIOS Interface |
| **5** | `cng.sys` | Cryptography Next Generation | **81** | `wanarp.sys` | Remote Access IP ARP Driver |
| **6** | `CLFS.SYS` | Common Log File System | **82** | `nsiproxy.sys` | NSI Proxy Driver |
| **7** | `tm.sys` | Transaction Manager | **83** | `nfpkms.sys` | Near Field Proximity Kernel |
| **8** | `winaccel.sys` | Windows Acceleration Driver | **84** | `vwififlt.sys` | Virtual WiFi Filter Driver |
| **9** | `PSHED.dll` | Platform Specific Hardware Error Driver | **85** | `ndistapi.sys` | NDIS TAPI Driver |
| **10** | `BOOTVID.dll` | Boot Video Driver | **86** | `ahcache.sys` | Application Compatibility Cache |
| **11** | `FLTMGR.SYS` | File System Filter Manager | **87** | `vmbusr.sys` | Virtual Machine Bus |
| **12** | `msrpc.sys` | Microsoft RPC Kernel Engine | **88** | `vmbkmclr.sys` | VMBus Kernel Core |
| **13** | `ksecdd.sys` | Kernel Security Device Driver | **89** | `winhvr.sys` | Windows Hypervisor Support |
| **14** | `clipsp.sys` | Client License Policy System | **90** | `kdnic.sys` | Kernel Debugger Network Adapter |
| **15** | `cmimcext.sys` | Configuration Manager Extension | **91** | `nvlddmkm.sys` | NVIDIA Longhorn Display Driver |
| **16** | `werkernel.sys` | Windows Error Reporting Kernel | **92** | `HDAudBus.sys` | High Definition Audio Bus |
| **17** | `ntosext.sys` | NT OS Extension | **93** | `portcls.sys` | Port Class Audio Driver |
| **18** | `watchdog.sys` | Watchdog Timer Driver | **94** | `drmk.sys` | Digital Rights Management Kernel |
| **19** | `WMILIB.SYS` | WMI Library Support | **95** | `ks.sys` | Kernel Streaming |
| **20** | `dxgkrnl.sys` | DirectX Graphics Kernel | **96** | `fastfat.SYS` | FAT Filesystem Driver |
| **21** | `win32k.sys` | Win32 GDI & User Kernel | **97** | `USBXHCI.SYS` | USB 3.0 xHCI Host Controller |
| **22** | `CI.dll` | Code Integrity Engine | **98** | `ucx01000.sys` | USB Host Controller Extension |
| **23** | `globmerger.sys`| Global Merger Extension | **99** | `UcmCxUcsiNvppc.sys`| NVIDIA Type-C Port Controller |
| **24** | `Wdf01000.sys` | Kernel-Mode Driver Framework (KMDF) | **100** | `UcmCx.sys` | USB Connector Manager Extension |
| **25** | `WppRecorder.sys`| WPP Software Tracing Recorder | **101** | `rt25cx21x64.sys` | Realtek Controller Driver |
| **26** | `WDFLDR.SYS` | KMDF Loader | **102** | `netadaptercx.sys` | Network Adapter WDF Class Extension |
| **27** | `ACPI.sys` | ACPI Bus & Power Driver | **103** | `ExecutionContext.sys`| Execution Context Manager |
| **28** | `amdwps.sys` | AMD Workload Protection Service | **104** | `parport.sys` | Parallel Port Driver |
| **29** | `WindowsTrustedRT.sys` | Windows Trusted Runtime | **105** | `intelppm.sys` | Intel Processor Power Management |
| **30** | `intelpep.sys` | Intel Power Engine Plugin | **106** | `UEFI.sys` | UEFI Runtime Support |
| **31** | `IntelPMT.sys` | Intel Platform Monitoring Technology | **107** | `vpcivsp.sys` | Virtual PCI VSP |
| **32** | `pcw.sys` | Performance Counters for Windows | **108** | `storvsp.sys` | Storage Virtualization Service |
| **33** | `msisadrv.sys` | ISA Bus Driver | **109** | `swenum.sys` | Software Device Enumerator |
| **34** | `pci.sys` | PCI Bus Driver | **110** | `logi_joy_bus_enum.x64.sys` | Logitech Joystick Bus Enumerator |
| **35** | `pdc.sys` | Power Delivery Controller | **111** | `logi_joy_xlcore.x64.sys` | Logitech Joystick Core Driver |
| **36** | `CEA.sys` | Core Extension Architecture | **112** | `acpiex.sys` | ACPI Extension |
| **37** | `partmgr.sys` | Partition Manager | **113** | `UsbHub3.sys` | USB 3.0 Hub Driver |
| **38** | `volmgr.sys` | Volume Manager | **114** | `USBD.SYS` | USB Core Library |
| **39** | `volmgrx.sys` | Volume Manager Extension | **115** | `nvhda64v.sys` | NVIDIA HD Audio Driver |
| **40** | `mountmgr.sys` | Mount Point Manager | **116** | `HdAudio.sys` | High Definition Audio Driver |
| **41** | `storahci.sys` | AHCI Controller Miniport | **117** | `USBSTOR.SYS` | USB Mass Storage Driver |
| **42** | `storport.sys` | Storage Port Driver | **118** | `usbccgp.sys` | USB Generic Parent Driver |
| **43** | `stornvme.sys` | NVMe Controller Miniport | **119** | `hidusb.sys` | USB HID Minidriver |
| **44** | `fileinfo.sys` | File Information Minifilter | **120** | `HIDCLASS.SYS` | HID Class Driver |
| **45** | `Wof.sys` | Windows Overlay Filter | **121** | `HIDPARSE.SYS` | HID Parser Driver |
| **46** | `Ntfs.sys` | NTFS Filesystem Driver | **122** | `usbaudio.sys` | USB Audio Driver |
| **47** | `Fs_Rec.sys` | File System Recognizer | **123** | `mouhid.sys` | HID Mouse Driver |
| **48** | `ndis.sys` | Network Driver Interface Specification | **124** | `mouclass.sys` | Mouse Class Driver |
| **49** | `NETIO.SYS` | Network I/O Subsystem | **125** | `kbdhid.sys` | HID Keyboard Driver |
| **50** | `fse.sys` | File System Engine | **126** | `kbdclass.sys` | Keyboard Class Driver |
| **51** | `fwpkclnt.sys` | Windows Filtering Platform Client | **127** | `win32kbase.sys` | Win32k Base Subsystem |
| **52** | `ksecpkg.sys` | Kernel Security Package | **128** | `win32kfull.sys` | Win32k Full Subsystem |
| **53** | `Kerb3961Kernel.sys` | Kerberos Kernel Authentication | **129** | `win32kbase_rs.sys`| Win32k Rust Core Subsystem |
| **54** | `tcpip.sys` | TCP/IP Protocol Driver | **130** | `uaspstor.sys` | USB Attached SCSI Protocol Storage |
| **55** | `wfplwfs.sys` | WFP NDIS LightWeight Filter | **131** | `vhf.sys` | Virtual HID Framework |
| **56** | `VmsProxy.sys` | VMS Proxy Driver | **132** | `logi_lamparray.AMD64.sys` | Logitech LampArray Driver |
| **57** | `VmsProxyHNic.sys` | VMS Proxy Host NIC | **133** | `logi_audio_surround.sys` | Logitech Audio Surround Driver |
| **58** | `volume.sys` | Volume Device Driver | **134** | `dxgmms2.sys` | DirectX Graphics Memory Management |
| **59** | `volsnap.sys` | Volume Shadow Copy Driver | **135** | `monitor.sys` | Monitor Driver |
| **60** | `nvmedisk.sys` | NVMe Disk Driver | **136** | `cdd.dll` | Canonical Display Driver |
| **61** | `mup.sys` | Multiple UNC Provider | **137** | `bfs.sys` | Boot File System |
| **62** | `disk.sys` | Disk Class Driver | **138** | `wcifs.sys` | Windows Container Isolation Filter |
| **63** | `CLASSPNP.SYS` | SCSI Class System Driver | **139** | `UCPD.sys` | USB Type-C Port Delivery |
| **64** | `tpm.sys` | Trusted Platform Module Driver | **140** | `bindflt.sys` | Windows Bind Filter |
| **65** | `filecrypt.sys` | File Cryptography Filter | **141** | `nwifi.sys` | Native WiFi Miniport |
| **66** | `tbs.sys` | TPM Base Services | **142** | `ndisuio.sys` | NDIS User Mode I/O Driver |
| **67** | `Null.SYS` | NULL Device Driver | **143** | `mpsdrv.sys` | Microsoft Protection Service Driver |
| **68** | `uiomap.sys` | User I/O Memory Access | **144** | `mmcss.sys` | Multimedia Class Scheduler Service |
| **69** | `BasicDisplay.sys`| Basic Display Adapter | **145** | `wtd.sys` | Watchdog Driver |
| **70** | `BasicRender.sys` | Basic Render Driver | **146** | `mullvad-split-tunnel.sys` | Mullvad VPN Split Tunnel Driver |
| **71** | `Npfs.SYS` | Named Pipe Filesystem | **147** | `vmswitch.sys` | Hyper-V Virtual Switch |
| **72** | `Msfs.SYS` | Mailslot Filesystem | **148** | `condrv.sys` | Console Driver |
| **73** | `tdx.sys` | TDI Translation Driver | **149** | `RTCore64.sys` | Micro-Star MSI Afterburner Driver |
| **74** | `TDI.SYS` | Transport Data Interface | **150** | `winnat.sys` | Windows Network Address Translation |
| **75** | `afunix.sys` | UNIX Domain Sockets Driver | **151** | `logi_joy_vir_hid.x64.sys` | Logitech Virtual HID Joystick |
| **76** | `afd.sys` | Ancillary Function Driver (Winsock) | **152** | `wintun.sys` | Wintun High Performance Tunnel Driver |

---

## 4. Certificate Store & Catalog Verification

### 4.1 Multi-Store Certificate Store & User Hive Sweep
Thread 1 systematically enumerates every security certificate installed across the operating system:
* **Stores Queried:**
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\AuthRoot\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\CA\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\FlightRoot\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\AuthRoot\AutoUpdate\`
* **Per-User Hive Traversal:**
  - Sweeps every User hive under `\Registry\User\`:
    - `.DEFAULT`
    - `S-1-5-18` (Local System)
    - `S-1-5-19` (Local Service)
    - `S-1-5-20` (Network Service)
    - `S-1-5-21-1130412975-1330404966-2317081979-500` (User Administrator)
    - `S-1-5-21-...-500_Classes`
* **Timestamp & Chain Validation:** For each certificate SHA-1 thumbprint (e.g. `0119E81B...`, `06F1AA33...`, `5CC88DFA...`), EAC extracts validity date ranges and calls `RtlTimeFieldsToTime` to audit expiration boundaries and detect self-signed root authorities.

### 4.2 CatRoot Cryptographic Security Catalog Verification
Thread 8 (Worker 261) performs an exhaustive scan of the Windows security catalog directory:
* **Directory Enumerated:** `\SystemRoot\System32\CatRoot\{F750E6C3-38EE-11D1-85E5-00C04FC295EE}\`
* **Catalog Packages Parsed:**
  - `Composition-Core-merged-Package~...~amd64~de-DE~10.0.26100.1.cat`
  - `Composition-Core-merged-Package~...~amd64~en-US~10.0.26100.8521.cat`
  - `Composition-Core-Package~...~amd64~~10.0.26100.8875.cat`
  - `Composition-Core-WOW64-Package~...cat`
  - `HyperV-KernelInt-VirtualDevice-Package~...cat`
  - `HyperV-KernelInt-VSP-merged-Package~...cat`
  - `HyperV-KMCL-Host-Package~...cat`
  - `HyperV-LegacyChipset-merged-Package~...cat`
* **Mechanism:** Opens each `.cat` file via `ZwOpenFile`, reads binary catalog headers via `NtReadFile`, and hashes file records to verify that system binaries match official Microsoft signatures.

---

## 5. Process & Thread Subsystem Audits

### 5.1 System-Wide Thread Crawl (Thread 257)
* **API:** `PsLookupThreadByThreadId`
* **Mechanism:**
  - Sweeps every possible Thread ID starting from TID 8 up to TID 3672+.
  - Handles `STATUS_INVALID_CID` (`0xc000000b`) for non-existent TIDs.
  - For existing threads (e.g. TID 8, 12, 16, 20, 160..348), resolves the kernel `ETHREAD` structure, inspects thread start addresses, stack bases, stack limits, and verifies that APC queues or hidden system threads are not injected.

### 5.2 Process Enumeration & Targeted Auditing (Thread 258 & 260)
* **API:** `NtQuerySystemInformation(SystemProcessInformation = 0x5)`
  - Dynamically sizes buffer (`0x1000` $\to$ `0xc6280` / `0xc97d0` bytes) to receive all active running processes.
* **Targeted `EPROCESS` Inspection:**
  - Iteratively executes `PsLookupProcessByProcessId` across discovered PIDs (PID 236..19164) resolving `EPROCESS` structures.
  - Compares process image names against cheat tools, inspects token privileges, and audits memory protections.

---

## 6. Technical Comparison: EasyAntiCheat vs. BattlEye

| Technical Dimension | EasyAntiCheat (`EasyAntiCheat_EOS.sys`) | BattlEye (`BEDaisy.sys`) |
|---|---|---|
| **Multi-Thread Architecture** | **8 concurrent threads at startup**: 1 Main + 1 Watchdog (5s) + 6 dedicated Worker Threads (256..261). | **3+ active threads at startup**: 1 Main Init/Dispatch + 1 Watchdog (5s) + 1 Sequential Module Sweeper. |
| **Driver Integrity Sweeper** | **Targeted Blacklist & Trust Verification**: Focuses on catalog verification (`\CatRoot\*.cat`) and blacklisted driver string matching (`dbk64.sys`, `PROCMON23.sys`) via `SystemModuleInformation`. | **Direct Raw Page Comparison**: Sequentially opens disk PE files for all 152+ loaded drivers (`PsLoadedModuleList`), reads 4KB chunks via `NtReadFile`, and hashes memory pages (`Seed: ...`). |
| **Hypervisor & VM Detection** | **Hyper-V Shared Page (`0xC5`) Validation**: Directly validates `SystemHypervisorSharedPageInformation` (`0xC5`), `QpcMultiplier`, `QpcBias`, and synthetic MSRs (`0x40000020`). | **RDTSC Differential Profiling**: Detects VM-Exit execution latency spikes (>1,000 cycles) during repetitive timing probes (`RDTSC` at `drv+0x76e23f`). |
| **Boot Policy Validation** | **Direct BCD Policy Navigation**: Queries `0x5A` `BootIdentifier` to read `\BCD00000000\...\Elements\16000049` (`DisableIntegrityChecks`) directly. | Inspects BCD indirectly through system identifiers and registry descriptors. |
| **HWID Primary Anchors** | BootIdentifier GUID (`0x5A`), BCD object hierarchy, NVIDIA GPU UUID (`NV2080`), UEFI NVRAM variables, TPM 2.0 capabilities. | ACPI tables (`TPM2`, `DSDT`, `FACP`), Physical BIOS ROM scan (`0xF0000..0xFFFFF`), ATA IDENTIFY smart serials, permanent NIC MAC (`OID_802_3_PERMANENT_ADDR`). |
| **Physical Memory Auditing** | Relies on virtual address table walks, PTE validation, and user/kernel boundary checks. | Explicitly opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and validates object header via `ObReferenceObjectByHandle`. |
| **Thread & Process Audits** | Performs deep **system-wide TID crawl** (iterating TID 8..3672+ via `PsLookupThreadByThreadId`) across all active threads. | Uses `SystemProcessInformation` (`0x5`) with temporary process suspension (`PsSuspendProcess` / `PsResumeProcess`). |
| **SEH Integrity Verification** | **Active SEH Trapping**: Intentionally triggers page faults/access violations to verify kernel SEH unwinding across 4 stack frames. | Standard kernel exception handlers for memory probing. |
| **Code Integrity (CI) Integration** | Intercepts `\Registry\Machine\System\CurrentControlSet\Control\CI` and writes `DebugFlags = 0x10`. | Verifies `CI.dll` disk-vs-memory binary integrity in sweeper thread. |
| **Communication Channel** | Proprietary encrypted IOCTL protocol with `EasyAntiCheat_EOS.exe` and EOS SDK pipeline. | Proprietary encrypted IOCTL protocol with `BEService.exe` and `BEClient_x64.dll`. |
