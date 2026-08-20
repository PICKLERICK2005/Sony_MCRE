# Research manifest

| ID | Claim | Status |
|---|---|---|
| RM-001 | FX3A 2.02 `BODYDATA.DAT` uses the Sony DAT/FDAT container family. | **OBSERVED** |
| RM-002 | The common first-stage Sony AES layer produces valid `UDTRFIRM` metadata from the FX3A image. | **OBSERVED** |
| RM-003 | FX3A model ID recovered from the decryptable header is `0x91030081`. | **OBSERVED** |
| RM-004 | Investigated legacy FX3 images use model ID `0x91030080`. | **OBSERVED** |
| RM-005 | Investigated FX3/FX3A images share updater-FS offset `0x200`, updater-FS size `0x132000`, and main-FW offset `0x132200`. | **OBSERVED** |
| RM-006 | Known CXD90045 protected-body decryption does not validate on investigated CXD90057 images. | **OBSERVED** |
| RM-007 | Sony's FX3A OSS distribution confirms Linux kernel/userspace components for this generation. | **CONFIRMED-PUBLIC** |
| RM-008 | Published SPAcc material exposes ordinary raw-key operation and secure-key/HSM-related controls. | **OBSERVED** |
| RM-009 | The Sony-specific protected-key caller was not found in the initially inspected public FX3A kernel source. | **OBSERVED** |
| RM-010 | The Windows legacy FX3 updater parses/checks/transports protected firmware and does not presently show a convincing host-side CXD90057 body-decrypt path. | **OBSERVED / INFERRED** |
| RM-011 | The effective CXD90057 protected-body decrypt/verify path is likely camera-side. | **INFERRED** |
| RM-012 | GitHub issue #300's `CXD90057.dat` claim is a potentially useful historical breadcrumb. | **UNVERIFIED-LEAD** |
| RM-013 | Selective Linux userspace rehosting is credible if a proprietary CXD90057 ELF/shared library is recovered. | **INFERRED** |
| RM-015 | Seven tested Mira images share the `DATV, PROV, UDID, FDAT, DEND` sequence, user-FS layout, and main-firmware offset. | **OBSERVED** |
| RM-016 | All seven protected bodies remain near-uniform high entropy and fail the CXD90045 first-block checksum. | **OBSERVED** |
| RM-017 | No tested corpus image provides validated plaintext, a filesystem, or transitional protected-body behavior. | **OBSERVED** |
| RM-018 | Public PMCA architecture-named `.dat` files are custom updater-shell payloads paired with model headers. | **CONFIRMED-PUBLIC** |
| RM-019 | Issue #300 most likely refers to an unavailable CXD90057 custom updater-shell payload, not decrypted firmware plaintext, an FDAT body key, or a CXD90057 decryptor. | **INFERRED** |
| RM-020 | Six official Sony OSS kernels expose a common CXD90057 DTS, UDIF, PCIe, clock/reset, DMA, and SPAcc platform. | **CONFIRMED-PUBLIC** |
| RM-021 | The compared kernels expose no camera-control protocol, proprietary plaintext component, or secure-key provisioning caller. | **OBSERVED** |
| RM-022 | The nearest realistic plaintext boundary is a recovered proprietary Linux component at the UDIF/PCIe/SPAcc interface. | **INFERRED** |

When a claim changes status, update both this manifest and its detailed finding.

## Project scope

Full-system camera emulation is not required for Sony_MCRE's immediate CrSDKPy/SPTFS
objective. This is a scope decision, not an evidence claim.
