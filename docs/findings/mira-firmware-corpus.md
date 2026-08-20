# Mira firmware corpus comparison

## Scope

Seven CXD90057 / BIONZ XR firmware images were normalized with one private,
read-only probe:

| Model | Version | Model ID | Payload size | Main-firmware size |
|---|---:|---|---:|---:|
| ILME-FX3A | 2.02 | `0x91030081` | 786,758,048 | 782,429,696 |
| ILME-FX3 | 2.04 | `0x91030080` | 779,108,760 | 774,810,112 |
| ILME-FX3 | 2.05 | `0x91030080` | 756,424,088 | 752,214,528 |
| ILCE-7SM3 | 2.15 | `0x91030083` | 645,741,960 | 641,965,056 |
| ILCE-1 | 1.35 | `0x91030085` | 723,631,496 | 719,550,464 |
| ILCE-7M4 | 1.05 | `0x01030081` | 839,741,848 | 835,207,168 |
| ILME-FX30 | 1.05 | `0x11030082` | 846,079,400 | 841,519,104 |

Hashes and pristine-package provenance are recorded in
[`source_files/manifest.json`](../../source_files/manifest.json).

## Cross-model invariants — OBSERVED

Every sample has:

- ordered outer chunks `DATV`, `PROV`, `UDID`, `FDAT`, `DEND`;
- a valid outer DAT CRC;
- DAT container version `0x0100`;
- structurally valid common first-stage `UDTRFIRM` metadata;
- user-filesystem offset `0x200` and size `0x132000`;
- main-firmware offset `0x132200`;
- a distinct 16-byte IV and trailer;
- a near-uniform high-entropy protected body (mean approximately 7.9998 bits/byte
  in 1 MiB blocks);
- failure of the known CXD90045 protected-body path at its first block checksum.

The common first stage exposes 508 of the 512 FDAT header bytes. The final four
header bytes remain under the protected layer, so the complete header checksum is
not available for validation. Structural metadata recovery is therefore distinct
from full FDAT block validation.

## Differences and anomalies — OBSERVED

- Payload, FDAT, and main-firmware sizes vary by model/version.
- `UDID` descriptor counts vary, shifting the physical FDAT offset while leaving
  the ordered chunk sequence unchanged.
- IVs and complete 0x110-byte trailers are unique per image.
- Raw ELF/filesystem/compression byte-pattern hits occur at the frequency expected
  in hundreds of megabytes of ciphertext. None has structural validation and none
  is treated as plaintext.
- No sample has a materially lower-entropy full 1 MiB protected-body block.

## Conclusion — OBSERVED / INFERRED

No tested early image exposes a different FDAT revision, alternative first-stage
behavior, plaintext region, validated embedded filesystem, or greater progress
through the CXD90045 path. Within this corpus, the transitional-firmware hypothesis
is not supported.

## Analysis roles

- **OBSERVED:** ILCE-7SM3 2.15 has the smallest protected body in this corpus. It is
  therefore a useful early-generation / smallest-body analysis target.
- **INFERRED:** ILCE-1 1.35 is useful as a cross-product differential target because
  it is the only CXD90045 member in this otherwise CXD90057 corpus.
- **INFERRED:** FX3 2.04/2.05 and FX3A 2.02 are useful FX-family
  behavioral/reference targets.
- **OBSERVED:** no tested image shows weaker protection than the others.
  Cryptographically weaker target: **NONE IDENTIFIED**.
