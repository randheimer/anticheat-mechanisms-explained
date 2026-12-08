[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 2 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# Boot and component architecture

[← Previous](00-sample-inventory.md) · [V2 index](README.md) · [Next →](02-static-driver-analysis.md)

---

## Architecture at a glance

```mermaid
flowchart TD
    G["Fortnite bootstrapper and launcher"] --> U["User-mode anti-cheat runtime"]
    G --> S["Windows service"]
    S --> K["Kernel driver"]
    U <--> K
    G --> SDK["EOS SDK"]
    SDK <--> EOS["Epic Online Services"]
```

## Component responsibilities

### Launcher and bootstrapper

The launch pipeline coordinates the game, anti-cheat runtime and Windows service.

### Windows service

The service is responsible for coordinating the anti-cheat lifecycle, configuration and security-related telemetry.

### User-mode runtime

The runtime is associated with `easyanticheat_x64.eac` and its unpacked DLL representation. It participates in startup checks and game integration.

### Kernel driver

`EasyAntiCheat_EOS.sys` provides the kernel-mode monitoring layer.

### Communication and EOS

The source describes shared-memory and event-based coordination between components, alongside integration with Epic Online Services.

*Source: `docs/01_Boot_and_IPC_Architecture.md`.*

---

[← Previous](00-sample-inventory.md) · [V2 index](README.md) · [Next →](02-static-driver-analysis.md)
