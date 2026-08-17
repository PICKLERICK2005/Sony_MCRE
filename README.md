# Sony_MCRE

**Sony Mira Camera Reverse Engineering**

Research into the Sony **CXD90057 / BIONZ XR** camera generation, with emphasis on
firmware structure, platform behavior, selective emulation/rehosting, and higher-
fidelity offline camera behavior for **CrSDKPy** and **SPTFS**.

Sony_MCRE is intentionally separate from both projects:

- **CrSDKPy** remains the public Sony Camera Remote SDK bridge/library.
- **SPTFS** remains the scanner/orchestration application.
- **Sony_MCRE** is the research layer that can improve offline fidelity without making
  either project depend on successful firmware reverse engineering.

## Project goal

The project does **not** require a perfect virtual FX3 or full-system emulation.

Useful outcomes include:

- reproducible understanding of Sony DAT/FDAT firmware structure;
- characterization of the CXD90057 protected firmware boundary;
- recovery/rehosting of selected Sony userspace components;
- protocol and state-machine understanding;
- evidence-backed camera behavioral models;
- selective emulation sufficient to improve CrSDKPy/SPTFS development without
  physical Sony hardware.

The first hard firmware milestone is:

> Recover one proprietary CXD90057 Sony executable/shared library in plaintext, or
> otherwise obtain enough camera-side behavior to materially improve offline Sony
> camera emulation.

## Repository philosophy

This is a **documentation-first, evidence-first** research repository.

One-off diagnostics, vendor firmware, extracted proprietary payloads, scratch tooling,
and generated output stay local. Public commits should contain durable results:

- methodology;
- artifact provenance/hashes;
- findings;
- open questions;
- reproducible research notes;
- reusable code only once it becomes worth maintaining.

## Local layout

```text
Firmware hunt/                  <- repository root
|
|-- Private sandbox/            <- fully gitignored
|   |-- temporary scripts
|   |-- extracted updater payloads
|   |-- generated *_out folders
|   |-- diagnostic bundles
|   |-- Ghidra/QEMU/scratch work
|   `-- ...
|
|-- source_files/               <- vendor inputs; contents gitignored
|   |-- BODYDATA.DAT
|   |-- elpspacc.tar.gz
|   |-- linux-kernel.tar.gz
|   |-- Update_ILMEFX3V300.dmg
|   |-- Update_ILMEFX3V300.zip
|   |
|   |-- README.md               <- tracked
|   |-- SHA256SUMS.txt          <- tracked
|   `-- manifest.json           <- tracked
|
|-- docs/
|   |-- methodology/
|   `-- findings/
|
|-- research/
|   |-- STATUS.md
|   |-- RESEARCH_MANIFEST.md
|   `-- OPEN_QUESTIONS.md
|
|-- README.md
|-- ROADMAP.md
`-- .gitignore
```

## Evidence labels

Every technical claim should be classified as one of:

| Label | Meaning |
|---|---|
| **OBSERVED** | Directly measured from hardware or an artifact. |
| **CONFIRMED-PUBLIC** | Independently verified in public source/tooling/documentation. |
| **INFERRED** | Best current explanation supported by available evidence. |
| **UNVERIFIED-LEAD** | Interesting external claim/breadcrumb not yet reproduced. |
| **UNKNOWN** | Explicitly unresolved. |

## Current focus

1. Establish what the historical `CXD90057.dat` breadcrumb referred to.
2. Build a normalized early-BIONZ-XR firmware corpus.
3. Understand the CXD90057 protected FDAT boundary and Sony secure-key architecture.
4. Search Sony OSS and historical PMCA material for additional plaintext footholds.
5. Feed durable behavioral findings into CrSDKPy's existing simulator instead of
   building a competing public camera API.
6. Attempt selective userspace rehosting if/when a proprietary CXD90057 binary is
   recovered.

## Vendor material

Sony firmware, updater packages, proprietary binaries, and vendor archives are **not
redistributed by this repository**. Exact locally used artifacts are identified through
`source_files/manifest.json` and `source_files/SHA256SUMS.txt`.

## References

See [`docs/references.md`](docs/references.md).
