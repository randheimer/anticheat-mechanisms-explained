[Repository home](../../../README.md) / [EAC V2](README.md) / Chapter 4 of 7

<img src="../../../assets/easyanticheat-chapter.svg" width="100%" alt="EasyAntiCheat research documentation" />

# Kernel callbacks and enforcement

[← Previous](02-static-driver-analysis.md) · [V2 index](README.md) · [Next →](04-hardware-telemetry.md)

---

## Monitoring surfaces

The source describes a kernel policy architecture using Windows callback interfaces and a subsystem manifest.

| Area | Responsibility |
| --- | --- |
| Process, thread and image callbacks | Lifecycle monitoring |
| Object callbacks | Access policy |
| Registry callbacks | Registry monitoring and policy |
| Filesystem minifilter | Filesystem monitoring |
| Event tracing | Security-related event observation |
| Integrity verification | Validation of system components |

## Architecture distinction

This static-analysis source describes the use of official Windows callback interfaces rather than SSDT hooks. The earlier runtime-oriented V1 account is retained separately.

## Cryptographic material

The source discusses cryptographic key material in the driver's read-only data, alongside integrity-related functionality.

*Source: `docs/03_Kernel_Callbacks_and_Enforcement.md`.*

---

[← Previous](02-static-driver-analysis.md) · [V2 index](README.md) · [Next →](04-hardware-telemetry.md)
