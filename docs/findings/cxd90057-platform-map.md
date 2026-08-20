# CXD90057 public platform map

## Linux-facing interfaces — CONFIRMED-PUBLIC

| Interface | Public implementation | Semantics |
|---|---|---|
| `/dev/spaccusr` | `elpspacc` misc device and `libspaccdev` | raw-key/IV initialization, packet processing, cancellation |
| UDIF character devices | `drivers/udif/cdev.c` | generic open/close/read/write/lseek/ioctl/mmap/poll dispatch |
| UDIF block devices | `drivers/udif/bdev.c` | generic block-request dispatch |
| `/proc/udif/*` | `drivers/udif/proc.c` | driver-defined read/write diagnostics |
| `cxd-adrs_conv.h` | CXD90057 UDIF conversion code | 32-bit DMA to/from 64-bit physical addresses |
| PCIe endpoint helpers | CXD900xx PCIe/UDIF code | endpoint setup; consumer unknown |

## SPAcc and secure-key boundary — OBSERVED / UNKNOWN

The public package provides `/dev/spaccusr`, a userspace library and raw-key
context path. Headers expose secure-key/HSM registers, but no compared kernel
contains the proprietary provisioning caller. No implementation or artifact
supports an expansion of `RE` or `KEP`; both remain **UNKNOWN**.

## Nearest plaintext boundary — INFERRED

The nearest realistic boundary is a proprietary Linux component invoking
UDIF/PCIe/SPAcc after protected firmware has been accepted elsewhere. The OSS
platform is sufficient to begin selective rehosting if such a component is
recovered, but does not reveal where FDAT becomes plaintext.
