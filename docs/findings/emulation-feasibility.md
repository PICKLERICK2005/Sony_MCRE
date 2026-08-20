# Emulation / rehosting feasibility

## Linux environment — CONFIRMED-PUBLIC

Sony's official FX3A OSS distribution includes a Linux kernel and common Linux
userspace components.

## Not yet available

- decrypted proprietary CXD90057 userspace;
- a proprietary Sony camera-control daemon/library in plaintext;
- a reproducible CXD90057 protected-body decryptor;
- a verified `CXD90057.dat` extraction method.

## Feasibility conclusion — INFERRED

Selective userspace rehosting is technically credible if one or more proprietary Sony
ELFs can be recovered. Full-system camera emulation is unnecessary for the immediate
CrSDKPy/SPTFS goal.

Firmware RE is treated as a fidelity accelerator for CrSDKPy's existing simulator, not
a mandatory dependency.
