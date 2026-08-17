# CXD90057 protected firmware boundary

## Summary

The initial investigation reproduced the known boundary between Sony's decryptable
FDAT metadata prefix and the protected CXD90057 firmware body.

### First-stage metadata — OBSERVED

The known common Sony AES layer recovers valid `UDTRFIRM` metadata from FX3/FX3A
firmware.

### Prior-generation CXD90045 path — OBSERVED

The known CXD90045 protected-body path does not validate on the investigated
CXD90057 images.

### Public tooling state — CONFIRMED-PUBLIC

Public `fwtool.py` support reviewed during the initial investigation covered
decrypters through CXD90045. Historical discussion for A7S III/FX3 reports the same
practical boundary.

### Interpretation — INFERRED

CXD90057 likely preserves important FDAT framing while changing the protected
key/secure-key mechanism used for the body.
