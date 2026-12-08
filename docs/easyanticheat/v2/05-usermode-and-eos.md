[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 6 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# User-mode runtime and EOS SDK

[← Previous](04-hardware-telemetry.md) · [V2 index](README.md) · [Next →](06-detection-research.md)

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

*Source: `docs/05_Usermode_Agent_EOS_and_Protocol.md` and the archive README.*

---

[← Previous](04-hardware-telemetry.md) · [V2 index](README.md) · [Next →](06-detection-research.md)
