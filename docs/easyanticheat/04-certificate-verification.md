[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 4 of 8

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 4. Certificate Store & Catalog Verification

> **Target Module & Game Environment:** EasyAntiCheat (`EasyAntiCheat_EOS.sys`) · Fortnite (Epic Games / EOS).

[← Previous chapter](./03-loaded-modules.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./05-process-thread-audits.md)

## On this page

- [Runtime certificate observations](#runtime-certificate-observations)
- [4.1 Multi-Store Certificate Store & User Hive Sweep](#41-multi-store-certificate-store--user-hive-sweep)
- [4.2 CatRoot Cryptographic Security Catalog Verification](#42-catroot-cryptographic-security-catalog-verification)

---

## Runtime certificate observations

## 4.1 Multi-Store Certificate Store & User Hive Sweep

Thread 1 systematically enumerates every security certificate installed across the operating system:
- **Stores Queried:**
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\AuthRoot\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\CA\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\FlightRoot\Certificates\`
  - `\Registry\Machine\SOFTWARE\Microsoft\SystemCertificates\AuthRoot\AutoUpdate\`
- **Per-User Hive Traversal:**
  - Sweeps every User hive under `\Registry\User\`:
    - `.DEFAULT`
    - `S-1-5-18` (Local System)
    - `S-1-5-19` (Local Service)
    - `S-1-5-20` (Network Service)
    - `S-1-5-21-1130412975-1330404966-2317081979-500` (User Administrator)
    - `S-1-5-21-...-500_Classes`
- **Timestamp & Chain Validation:** For each certificate SHA-1 thumbprint (e.g. `0119E81B...`, `06F1AA33...`, `5CC88DFA...`), EAC extracts validity date ranges and calls `RtlTimeFieldsToTime` to audit expiration boundaries and detect self-signed root authorities.

## 4.2 CatRoot Cryptographic Security Catalog Verification

Thread 8 (Worker 261) performs an exhaustive scan of the Windows security catalog directory:
- **Directory Enumerated:** `\SystemRoot\System32\CatRoot\{F750E6C3-38EE-11D1-85E5-00C04FC295EE}\`
- **Catalog Packages Parsed:**
  - `Composition-Core-merged-Package~...~amd64~de-DE~10.0.26100.1.cat`
  - `Composition-Core-merged-Package~...~amd64~en-US~10.0.26100.8521.cat`
  - `Composition-Core-Package~...~amd64~~10.0.26100.8875.cat`
  - `Composition-Core-WOW64-Package~...cat`
  - `HyperV-KernelInt-VirtualDevice-Package~...cat`
  - `HyperV-KernelInt-VSP-merged-Package~...cat`
  - `HyperV-KMCL-Host-Package~...cat`
  - `HyperV-LegacyChipset-merged-Package~...cat`
- **Mechanism:** Opens each `.cat` file via `ZwOpenFile`, reads binary catalog headers via `NtReadFile`, and hashes file records to verify that system binaries match official Microsoft signatures.

---

---

[← Previous chapter](./03-loaded-modules.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./05-process-thread-audits.md)
