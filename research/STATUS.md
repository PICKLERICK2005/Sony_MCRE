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

## Highest-value offline tracks

1. `CXD90057.dat` provenance / historical PMCA archaeology.
2. Earliest possible BIONZ XR firmware corpus.
3. Cross-camera/cross-version Sony OSS differential.
4. Recovery of one proprietary CXD90057 executable/library.
5. Selective rehosting and behavioral comparison if plaintext is obtained.

## Hardware assumption

Research planning assumes no ongoing physical FX3/FX3A access. Hardware is
opportunistic future validation, not a requirement for forward progress.
