[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 8 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 8. User-mode Runtime & EOS SDK

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./07-static-driver-analysis.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md)

## On this page

- [Runtime organization](#runtime-organization)
- [Integration topics](#integration-topics)

---

## Runtime organization

The report describes a launcher-side module, game-side integration and a Windows service.

| Component | Source inventory |
| --- | --- |
| `easyanticheat_x64.eac` | Cached runtime |
| `easyanticheat_x64.unpacked.dll` | Five exports |
| `EOSSDK-Win64-Shipping.dll` | 57 anti-cheat exports |

## Integration topics

- Launcher-side startup and environment checks.
- User-mode runtime lifecycle.
- Game session integration.
- Communication with the service and EOS.
- Server-provided rule data.

The source also discusses `pbrules.bin` as a rule-related component.

---

[← Previous chapter](./07-static-driver-analysis.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md)
