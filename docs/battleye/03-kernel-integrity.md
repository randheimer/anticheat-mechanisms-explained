[Home](../../README.md) / [BattlEye](../../BATTLEYE_RUNTIME_ANALYSIS.md) / Chapter 3 of 4

<img src="../../assets/battleye-chapter.svg" width="100%" alt="BattlEye research documentation" />

# 3. Kernel Integrity & Anti-Tamper Routines

> **Target Module & Game Environment**: BattlEye (`BEDaisy.sys`) kernel driver deployment for **Grand Theft Auto V (GTA 5)**.

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-comparison.md)


## On this page

- [3.1 Driver Text Section Integrity Sweeper (Worker 256)](#31-driver-text-section-integrity-sweeper-worker-256)
- [3.2 Physical Memory Section Audit (\Device\PhysicalMemory)](#32-physical-memory-section-audit-devicephysicalmemory)
- [3.3 Shadow SSDT & Win32k Syscall Inspection](#33-shadow-ssdt--win32k-syscall-inspection)
- [3.4 Object Callbacks & Handle Access Filtering](#34-object-callbacks--handle-access-filtering)
- [3.5 Kernel Debugger & Hypervisor Timing Probes](#35-kernel-debugger--hypervisor-timing-probes)

---

## 3.1 Driver Text Section Integrity Sweeper (Worker 256)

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

## 3.2 Physical Memory Section Audit (`\Device\PhysicalMemory`)

- **Mechanism:** Opens `\Device\PhysicalMemory` section handle via `ZwOpenSection` and resolves the object via `ObReferenceObjectByHandle`.
- **Objective:** Inspects the kernel object header at negative offsets (`Object - 0x20`) and section control structures at positive offsets (`Object + 0x28`..`0x40`).
- **Detection Goal:** Verifies that the physical memory section object has not been hooked, cloaked, or redirected by third-party drivers or Direct Kernel Object Manipulation (DKOM).

## 3.3 Shadow SSDT & Win32k Syscall Inspection

1. **Module Mapping:** Opens and maps `ntdll.dll`, `win32kbase.sys`, and `win32kfull.sys` into memory views via `ZwCreateSection` and `ZwMapViewOfSection`.
2. **Export Parsing:** Locates the Win32k system call dispatch table and compares syscall indices against `KeServiceDescriptorTableShadow`.
3. **Syscall Integrity:** Identifies GDI/User syscall hooks used by capture filters, overlay injectors, or execution hooks.

## 3.4 Object Callbacks & Handle Access Filtering

- **API:** `ObRegisterCallbacks`
- **Operations Filtered:**
  - `OB_OPERATION_HANDLE_CREATE` & `OB_OPERATION_HANDLE_DUPLICATE` registered on `PsProcessType` and `PsThreadType`.
  - Strips dangerous access masks (`PROCESS_VM_READ`, `PROCESS_VM_WRITE`, `PROCESS_VM_OPERATION`, `PROCESS_CREATE_THREAD`, `THREAD_SET_CONTEXT`) from all external callers targeting the game process.

## 3.5 Kernel Debugger & Hypervisor Timing Probes

- **Debugger Flags:** Inspects `KdDebuggerEnabled` (`0x00`), `KdDebuggerNotPresent` (`0x01`), and `KdEnteredDebugger` (`0x00`).
- **Timing & RDTSC Differential:**
  - Measures cycle counts between consecutive assembly instructions using `RDTSC` / `RDTSCP` (observed at `drv+0x76e23f`).
  - An instruction sequence that takes ~30 cycles on bare metal will take >1,000 cycles if intercepted by a hypervisor VM-Exit (such as an EPT page hook or CR3 transition).
  - Flags anomalous cycle spikes indicative of hypervisor-based execution tracing.

---


---

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../BATTLEYE_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-comparison.md)
