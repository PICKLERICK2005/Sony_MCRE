# `CXD90057.dat` archaeology

## Public lead — UNVERIFIED-LEAD

Sony-PMCA-RE issue #300 claims that a file named `CXD90057.dat` can be extracted
from official upgrade firmware and is needed for new-menu cameras. The issue
provides no artifact, hash, parser, offset, command, or independent reproduction.

## PMCA naming convention — CONFIRMED-PUBLIC

Sony-PMCA-RE's `getFdats()` and `getFdat()` functions load small architecture-family
payloads from `updatershell/fdat/<family>.dat`, pair them with model-specific
48-byte `.hdr` files, and submit the combined custom firmware through the updater
transport. Published examples include `CXD4105.dat`, `CXD4132.dat`, and
`CXD90014.dat`.

Complete upstream histories of Sony-PMCA-RE and `fwtool.py`, plus materially
divergent 2021–2023 forks, contain neither `CXD90045.dat` nor `CXD90057.dat`.

## Interpretation — INFERRED

The issue most likely refers to an architecture-specific CXD90057 custom
updater-shell payload analogous to older PMCA architecture `.dat` payloads, not
decrypted firmware plaintext, an FDAT body key, or a CXD90057 decryptor. This
interpretation connects the filename to a real public consumer, but the claimed
file itself remains unavailable.

Result: **PARTIALLY IDENTIFIED**.
