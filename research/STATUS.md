# Research status

## Primary target

Sony CXD90057 / BIONZ XR, initially focused on the FX3 / FX3A family.

## Established baseline

- Sony DAT outer container recognized.
- Common first-stage FDAT metadata decryption reproduced.
- `UDTRFIRM` metadata recovered from FX3A 2.02.
- FX3/FX3A update-image layout continuity observed.
- Known CXD90045 body decryption does not validate against investigated CXD90057
  images.
- Sony official OSS confirms a Linux-based platform/userspace environment.
- SPAcc ordinary and secure-key-related hardware paths identified in published source.
- Legacy host updater appears to transport protected firmware rather than expose the
  missing CXD90057 body key/decrypt path.
- Public PMCA updater transport is already mature enough that re-reversing it is not a
  priority.
- A normalized seven-image Mira corpus shows the same DAT/FDAT layout, common
  metadata boundary, high-entropy body behavior, and CXD90045 checksum failure across
  FX3A, FX3, A7S III, Alpha 1, Alpha 7 IV, and FX30 samples.
- Public PMCA `.dat` files are custom updater-shell payloads. `CXD90057.dat` is
  **PARTIALLY IDENTIFIED** by inference as an analogous architecture-specific
  payload, but it is not demonstrated to be decrypted firmware plaintext, an FDAT
  body key, or a CXD90057 decryptor.
- Six official Sony OSS kernels confirm a stable CXD90057 Linux platform. Public
  interfaces include `/dev/spaccusr`, UDIF cdev/bdev/proc dispatch, DMA address
  conversion, and PCIe helpers; proprietary camera consumers remain absent.
- No proprietary plaintext component, secure-key caller, or camera-control IPC
  definition was found in the compared releases.

## Highest-value offline tracks

1. Cross-camera/cross-version Sony OSS differential.
2. Recovery of one proprietary CXD90057 executable/library.
3. Search for firmware earlier than the normalized seven-image corpus.
4. Selective rehosting and behavioral comparison if plaintext is obtained.

## Hardware assumption

Research planning assumes no ongoing physical FX3/FX3A access. Hardware is
opportunistic future validation, not a requirement for forward progress.
