[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 3 of 6

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 3. Loaded System Modules Audited (152 Drivers)

> **Target Module & Game Environment**: EasyAntiCheat (`EasyAntiCheat_EOS.sys`) kernel driver deployment for **Fortnite (Epic Games / EOS)**.

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-certificate-verification.md)

---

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


---

[← Previous chapter](./02-hardware-identification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./04-certificate-verification.md)
