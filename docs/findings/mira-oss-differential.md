# Mira OSS differential

## Scope — CONFIRMED-PUBLIC

Official Sony Linux kernel source archives for ILCE-7SM3, ILCE-1, ILCE-7M4,
ILME-FX3, ILME-FX30, and ILME-FX3A were compared offline on 2026-08-20. The
first five use Linux 4.9.186; the FX3A 2.00 release uses Linux 4.9.337.

## Platform invariants — OBSERVED

All six expose `compatible = "cxd,cxd90057"`, four Cortex-A35 CPUs, memory at
`0x400000000`, common CXD clock/reset, PCIe, USB, DMA and UDIF code, and SPAcc
at `0xF7FC0000` (size `0x40000`, interrupt 189). All retain separate
`CXD_CLK_GATE_CRYPT_BOOT` and `CXD_CLK_GATE_CRYPT_SPACC` clocks and the exported
32-bit-DMA/64-bit-physical conversion ABI.

No release exposes a CXD90057 remoteproc, rpmsg, mailbox, SCMI, OP-TEE, or
camera-specific shared-memory protocol node.

## Differences — OBSERVED

ILCE-7SM3 and initial ILME-FX3 retain an in-line SuperSpeed USB node and expanded
PCIe MSI maps. ILCE-1, ILCE-7M4, ILME-FX30, and ILME-FX3A share a later DTS form
with separate SSP variants. FX3A updates the kernel and adds small UDIF EL3/SMC
maintenance files. The SPAcc resource tuple is unchanged. These revisions are
not evidence of crypto weakness or a different plaintext boundary.

## Leakage search — OBSERVED

No proprietary camera ELF, shared library, daemon, AV firmware blob, symbol map,
command database, or `spaccdiag` diagnostic was found.
