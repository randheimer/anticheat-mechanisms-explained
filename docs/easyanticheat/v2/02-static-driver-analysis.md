[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 3 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# Static driver analysis

[← Previous](01-component-architecture.md) · [V2 index](README.md) · [Next →](03-kernel-security.md)

---

## Binary anatomy

The driver studied in this analysis is `EasyAntiCheat_EOS.sys` v3.2.0. The source describes an x64 PE image with Clang/LLD metadata and `Core.pdb`.

### Image layout

- Native executable code.
- Read-only and writable data.
- Exception and unwind metadata.
- Additional protected code in a separate image region.

### Protection architecture

The analysis characterizes the examined build as using a custom context-based protection model, described as an **r12 context cage**, rather than VMProtect or Themida.

The main research topics are:

- Native and protected code organization.
- Control-flow flattening.
- Context-based execution.
- Dynamic API resolution.
- Driver initialization and self-integrity.

### Static research artifacts

The archive contains a derived assembly listing and supporting analysis scripts. These are associated with the documented static-analysis workflow.

*Source: `docs/02_Driver_Obfuscation_and_Devirt.md` and the archive README.*

---

[← Previous](01-component-architecture.md) · [V2 index](README.md) · [Next →](03-kernel-security.md)
