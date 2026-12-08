[Home](../../README.md) / [EasyAntiCheat](../../EAC_RUNTIME_ANALYSIS.md) / Chapter 5 of 6

<img src="../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# 5. Process & Thread Subsystem Audits

> **Target Module & Game Environment**: EasyAntiCheat (`EasyAntiCheat_EOS.sys`) kernel driver deployment for **Fortnite (Epic Games / EOS)**.

[← Previous chapter](./04-certificate-verification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./06-comparison.md)


## On this page

- [5.1 System-Wide Thread Crawl (Thread 257)](#51-system-wide-thread-crawl-thread-257)
- [5.2 Process Enumeration & Targeted Auditing (Thread 258 & 260)](#52-process-enumeration--targeted-auditing-thread-258--260)

---

## 5.1 System-Wide Thread Crawl (Thread 257)

- **API:** `PsLookupThreadByThreadId`
- **Mechanism:**
  - Sweeps every possible Thread ID starting from TID 8 up to TID 3672+.
  - Handles `STATUS_INVALID_CID` (`0xc000000b`) for non-existent TIDs.
  - For existing threads (e.g. TID 8, 12, 16, 20, 160..348), resolves the kernel `ETHREAD` structure, inspects thread start addresses, stack bases, stack limits, and verifies that APC queues or hidden system threads are not injected.

## 5.2 Process Enumeration & Targeted Auditing (Thread 258 & 260)

- **API:** `NtQuerySystemInformation(SystemProcessInformation = 0x5)`
  - Dynamically sizes buffer (`0x1000` $\to$ `0xc6280` / `0xc97d0` bytes) to receive all active running processes.
- **Targeted `EPROCESS` Inspection:**
  - Iteratively executes `PsLookupProcessByProcessId` across discovered PIDs (PID 236..19164) resolving `EPROCESS` structures.
  - Compares process image names against cheat tools, inspects token privileges, and audits memory protections.

---


---

[← Previous chapter](./04-certificate-verification.md) · [Chapter index](../../EAC_RUNTIME_ANALYSIS.md) · [Next chapter →](./06-comparison.md)
