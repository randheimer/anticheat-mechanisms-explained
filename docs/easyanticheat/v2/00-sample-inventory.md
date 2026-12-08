[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 1 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# Sample inventory

[V2 index](README.md) · [Next →](01-component-architecture.md)

---

## Target

| Property | Value |
| --- | --- |
| Game | Fortnite |
| Edition | Easy Anti-Cheat (Epic Online Services) |
| Product | `prod-fn` |
| Sandbox | `fn` |
| Bootstrapper | 2.0.0, x86-64 |
| Kernel module | `EasyAntiCheat_EOS.sys`, v3.2.0 |
| Driver size | 39,930,520 bytes |
| Debug metadata | `Core.pdb` |

## Component inventory

- **Service and driver:** Windows service, setup component and kernel driver.
- **Game launchers and SDK:** Fortnite launch components and `EOSSDK-Win64-Shipping.dll`.
- **Game anti-cheat folder:** Configuration, certificates, licenses and localization.
- **Cached runtime:** EAC runtime module and associated configuration.

## Research material

The supplied research archive includes static-analysis documentation, Python analysis scripts, a derived assembly listing, extracted strings, configuration and logs. The original executable binaries are intentionally not distributed with this documentation.

*Source: `docs/00_Sample_Inventory.md` and the supplied archive README.*

---

[V2 index](README.md) · [Next →](01-component-architecture.md)
