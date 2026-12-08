[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 7 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 7. Static Driver Analysis

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./06-comparison.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./08-usermode-and-eos.md)

## On this page

- [Binary anatomy](#binary-anatomy)
- [Image layout](#image-layout)
- [Protection architecture](#protection-architecture)
- [Static research artifacts](#static-research-artifacts)

---

## Binary anatomy

The driver studied in this analysis is `EasyAntiCheat_EOS.sys` v3.2.0. The source describes an x64 PE image with Clang/LLD metadata and `Core.pdb`.

## Image layout

- Native executable code.
- Read-only and writable data.
- Exception and unwind metadata.
- Additional protected code in a separate image region.

## Protection architecture

The analysis characterizes the examined build as using a custom context-based protection model, described as an **r12 context cage**, rather than VMProtect or Themida.

The main research topics are:

- Native and protected code organization.
- Control-flow flattening.
- Context-based execution.
- Dynamic API resolution.
- Driver initialization and self-integrity.

## Static research artifacts

The archive contains a derived assembly listing and supporting analysis scripts. These are associated with the documented static-analysis workflow.

---

[← Previous chapter](./06-comparison.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./08-usermode-and-eos.md)
