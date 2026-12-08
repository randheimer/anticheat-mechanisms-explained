[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 3 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 3. Loaded System Modules Audited (152 Drivers)

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-certificate-verification.md)

## On this page

- [Runtime inventory](#runtime-inventory)
- [Modules 1–20](#modules-120)
- [Modules 21–40](#modules-2140)
- [Modules 41–60](#modules-4160)
- [Modules 61–80](#modules-6180)
- [Modules 81–100](#modules-81100)
- [Modules 101–120](#modules-101120)
- [Modules 121–140](#modules-121140)
- [Modules 141–152](#modules-141152)

---

## Runtime inventory

The following 152 modules belong to the earlier runtime inventory, not a newly measured list for the static-analysis build.

During startup, `EasyAntiCheat_EOS.sys` iterates the complete `PsLoadedModuleList` linked list, resolving and validating PE headers for all 152 active kernel drivers:

## Modules 1–20

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **1** | `ntoskrnl.exe` | Windows NT Operating System Kernel |
| **2** | `hal.dll` | Hardware Abstraction Layer |
| **3** | `kd.dll` | Kernel Debugger Stub |
| **4** | `symcryptk.dll` | SymCrypt Cryptographic Engine |
| **5** | `cng.sys` | Cryptography Next Generation |
| **6** | `CLFS.SYS` | Common Log File System |
| **7** | `tm.sys` | Transaction Manager |
| **8** | `winaccel.sys` | Windows Acceleration Driver |
| **9** | `PSHED.dll` | Platform Specific Hardware Error Driver |
| **10** | `BOOTVID.dll` | Boot Video Driver |
| **11** | `FLTMGR.SYS` | File System Filter Manager |
| **12** | `msrpc.sys` | Microsoft RPC Kernel Engine |
| **13** | `ksecdd.sys` | Kernel Security Device Driver |
| **14** | `clipsp.sys` | Client License Policy System |
| **15** | `cmimcext.sys` | Configuration Manager Extension |
| **16** | `werkernel.sys` | Windows Error Reporting Kernel |
| **17** | `ntosext.sys` | NT OS Extension |
| **18** | `watchdog.sys` | Watchdog Timer Driver |
| **19** | `WMILIB.SYS` | WMI Library Support |
| **20** | `dxgkrnl.sys` | DirectX Graphics Kernel |

## Modules 21–40

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **21** | `win32k.sys` | Win32 GDI & User Kernel |
| **22** | `CI.dll` | Code Integrity Engine |
| **23** | `globmerger.sys` | Global Merger Extension |
| **24** | `Wdf01000.sys` | Kernel-Mode Driver Framework (KMDF) |
| **25** | `WppRecorder.sys` | WPP Software Tracing Recorder |
| **26** | `WDFLDR.SYS` | KMDF Loader |
| **27** | `ACPI.sys` | ACPI Bus & Power Driver |
| **28** | `amdwps.sys` | AMD Workload Protection Service |
| **29** | `WindowsTrustedRT.sys` | Windows Trusted Runtime |
| **30** | `intelpep.sys` | Intel Power Engine Plugin |
| **31** | `IntelPMT.sys` | Intel Platform Monitoring Technology |
| **32** | `pcw.sys` | Performance Counters for Windows |
| **33** | `msisadrv.sys` | ISA Bus Driver |
| **34** | `pci.sys` | PCI Bus Driver |
| **35** | `pdc.sys` | Power Delivery Controller |
| **36** | `CEA.sys` | Core Extension Architecture |
| **37** | `partmgr.sys` | Partition Manager |
| **38** | `volmgr.sys` | Volume Manager |
| **39** | `volmgrx.sys` | Volume Manager Extension |
| **40** | `mountmgr.sys` | Mount Point Manager |

## Modules 41–60

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **41** | `storahci.sys` | AHCI Controller Miniport |
| **42** | `storport.sys` | Storage Port Driver |
| **43** | `stornvme.sys` | NVMe Controller Miniport |
| **44** | `fileinfo.sys` | File Information Minifilter |
| **45** | `Wof.sys` | Windows Overlay Filter |
| **46** | `Ntfs.sys` | NTFS Filesystem Driver |
| **47** | `Fs_Rec.sys` | File System Recognizer |
| **48** | `ndis.sys` | Network Driver Interface Specification |
| **49** | `NETIO.SYS` | Network I/O Subsystem |
| **50** | `fse.sys` | File System Engine |
| **51** | `fwpkclnt.sys` | Windows Filtering Platform Client |
| **52** | `ksecpkg.sys` | Kernel Security Package |
| **53** | `Kerb3961Kernel.sys` | Kerberos Kernel Authentication |
| **54** | `tcpip.sys` | TCP/IP Protocol Driver |
| **55** | `wfplwfs.sys` | WFP NDIS LightWeight Filter |
| **56** | `VmsProxy.sys` | VMS Proxy Driver |
| **57** | `VmsProxyHNic.sys` | VMS Proxy Host NIC |
| **58** | `volume.sys` | Volume Device Driver |
| **59** | `volsnap.sys` | Volume Shadow Copy Driver |
| **60** | `nvmedisk.sys` | NVMe Disk Driver |

## Modules 61–80

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **61** | `mup.sys` | Multiple UNC Provider |
| **62** | `disk.sys` | Disk Class Driver |
| **63** | `CLASSPNP.SYS` | SCSI Class System Driver |
| **64** | `tpm.sys` | Trusted Platform Module Driver |
| **65** | `filecrypt.sys` | File Cryptography Filter |
| **66** | `tbs.sys` | TPM Base Services |
| **67** | `Null.SYS` | NULL Device Driver |
| **68** | `uiomap.sys` | User I/O Memory Access |
| **69** | `BasicDisplay.sys` | Basic Display Adapter |
| **70** | `BasicRender.sys` | Basic Render Driver |
| **71** | `Npfs.SYS` | Named Pipe Filesystem |
| **72** | `Msfs.SYS` | Mailslot Filesystem |
| **73** | `tdx.sys` | TDI Translation Driver |
| **74** | `TDI.SYS` | Transport Data Interface |
| **75** | `afunix.sys` | UNIX Domain Sockets Driver |
| **76** | `afd.sys` | Ancillary Function Driver (Winsock) |
| **77** | `netbt.sys` | NetBIOS over TCP/IP |
| **78** | `pacer.sys` | QoS Packet Scheduler |
| **79** | `ndiscap.sys` | NDIS Packet Capture Filter |
| **80** | `netbios.sys` | NetBIOS Interface |

## Modules 81–100

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **81** | `wanarp.sys` | Remote Access IP ARP Driver |
| **82** | `nsiproxy.sys` | NSI Proxy Driver |
| **83** | `nfpkms.sys` | Near Field Proximity Kernel |
| **84** | `vwififlt.sys` | Virtual WiFi Filter Driver |
| **85** | `ndistapi.sys` | NDIS TAPI Driver |
| **86** | `ahcache.sys` | Application Compatibility Cache |
| **87** | `vmbusr.sys` | Virtual Machine Bus |
| **88** | `vmbkmclr.sys` | VMBus Kernel Core |
| **89** | `winhvr.sys` | Windows Hypervisor Support |
| **90** | `kdnic.sys` | Kernel Debugger Network Adapter |
| **91** | `nvlddmkm.sys` | NVIDIA Longhorn Display Driver |
| **92** | `HDAudBus.sys` | High Definition Audio Bus |
| **93** | `portcls.sys` | Port Class Audio Driver |
| **94** | `drmk.sys` | Digital Rights Management Kernel |
| **95** | `ks.sys` | Kernel Streaming |
| **96** | `fastfat.SYS` | FAT Filesystem Driver |
| **97** | `USBXHCI.SYS` | USB 3.0 xHCI Host Controller |
| **98** | `ucx01000.sys` | USB Host Controller Extension |
| **99** | `UcmCxUcsiNvppc.sys` | NVIDIA Type-C Port Controller |
| **100** | `UcmCx.sys` | USB Connector Manager Extension |

## Modules 101–120

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **101** | `rt25cx21x64.sys` | Realtek Controller Driver |
| **102** | `netadaptercx.sys` | Network Adapter WDF Class Extension |
| **103** | `ExecutionContext.sys` | Execution Context Manager |
| **104** | `parport.sys` | Parallel Port Driver |
| **105** | `intelppm.sys` | Intel Processor Power Management |
| **106** | `UEFI.sys` | UEFI Runtime Support |
| **107** | `vpcivsp.sys` | Virtual PCI VSP |
| **108** | `storvsp.sys` | Storage Virtualization Service |
| **109** | `swenum.sys` | Software Device Enumerator |
| **110** | `logi_joy_bus_enum.x64.sys` | Logitech Joystick Bus Enumerator |
| **111** | `logi_joy_xlcore.x64.sys` | Logitech Joystick Core Driver |
| **112** | `acpiex.sys` | ACPI Extension |
| **113** | `UsbHub3.sys` | USB 3.0 Hub Driver |
| **114** | `USBD.SYS` | USB Core Library |
| **115** | `nvhda64v.sys` | NVIDIA HD Audio Driver |
| **116** | `HdAudio.sys` | High Definition Audio Driver |
| **117** | `USBSTOR.SYS` | USB Mass Storage Driver |
| **118** | `usbccgp.sys` | USB Generic Parent Driver |
| **119** | `hidusb.sys` | USB HID Minidriver |
| **120** | `HIDCLASS.SYS` | HID Class Driver |

## Modules 121–140

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **121** | `HIDPARSE.SYS` | HID Parser Driver |
| **122** | `usbaudio.sys` | USB Audio Driver |
| **123** | `mouhid.sys` | HID Mouse Driver |
| **124** | `mouclass.sys` | Mouse Class Driver |
| **125** | `kbdhid.sys` | HID Keyboard Driver |
| **126** | `kbdclass.sys` | Keyboard Class Driver |
| **127** | `win32kbase.sys` | Win32k Base Subsystem |
| **128** | `win32kfull.sys` | Win32k Full Subsystem |
| **129** | `win32kbase_rs.sys` | Win32k Rust Core Subsystem |
| **130** | `uaspstor.sys` | USB Attached SCSI Protocol Storage |
| **131** | `vhf.sys` | Virtual HID Framework |
| **132** | `logi_lamparray.AMD64.sys` | Logitech LampArray Driver |
| **133** | `logi_audio_surround.sys` | Logitech Audio Surround Driver |
| **134** | `dxgmms2.sys` | DirectX Graphics Memory Management |
| **135** | `monitor.sys` | Monitor Driver |
| **136** | `cdd.dll` | Canonical Display Driver |
| **137** | `bfs.sys` | Boot File System |
| **138** | `wcifs.sys` | Windows Container Isolation Filter |
| **139** | `UCPD.sys` | USB Type-C Port Delivery |
| **140** | `bindflt.sys` | Windows Bind Filter |

## Modules 141–152

| Index | Module Name | Role / Description |
| ---: | --- | --- |
| **141** | `nwifi.sys` | Native WiFi Miniport |
| **142** | `ndisuio.sys` | NDIS User Mode I/O Driver |
| **143** | `mpsdrv.sys` | Microsoft Protection Service Driver |
| **144** | `mmcss.sys` | Multimedia Class Scheduler Service |
| **145** | `wtd.sys` | Watchdog Driver |
| **146** | `mullvad-split-tunnel.sys` | Mullvad VPN Split Tunnel Driver |
| **147** | `vmswitch.sys` | Hyper-V Virtual Switch |
| **148** | `condrv.sys` | Console Driver |
| **149** | `RTCore64.sys` | Micro-Star MSI Afterburner Driver |
| **150** | `winnat.sys` | Windows Network Address Translation |
| **151** | `logi_joy_vir_hid.x64.sys` | Logitech Virtual HID Joystick |
| **152** | `wintun.sys` | Wintun High Performance Tunnel Driver |

---

---

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-certificate-verification.md)
