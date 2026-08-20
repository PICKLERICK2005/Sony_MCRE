# Sony_MCRE Roadmap

## Phase 0 — Research baseline

- [x] Establish repository scope and evidence-label convention.
- [x] Separate vendor/source artifacts from public research material.
- [x] Record initial FX3/FX3A firmware and updater findings.
- [x] Finish local SHA-256 provenance for every current source artifact.
- [ ] Preserve source download URLs and acquisition dates.

## Phase 1 — CXD90057 archaeology

### RE-001 — `CXD90057.dat` provenance

- [x] Identify the likely PMCA tool/workflow associated with architecture `.dat`
      payloads.
- [ ] Find an archived example, metadata, or independent reference if possible.
- [ ] Search for analogous `CXD90045.dat` / older-generation artifacts.
- [x] Establish the best-supported interpretation of whether "extract" meant:
  - decrypted firmware component;
  - address/signature database;
  - platform resource;
  - patch database;
  - or something else.

### RE-002 — PMCA historical archaeology

- [x] Review Sony-PMCA-RE source/history around 2021–2023.
- [x] Review relevant historical commits.
- [x] Search materially divergent forks for CXD90057, Mira, senser/service changes, and new-menu
      generation work.
- [ ] Separate updater-mode limitations from service-mode limitations.

## Phase 2 — Firmware corpus

### RE-003 — Early BIONZ XR corpus

Index earliest obtainable official firmware for:

- [x] ILCE-7SM3
- [x] ILME-FX3
- [x] ILME-FX3A
- [x] ILCE-1
- [x] ILCE-7M4
- [x] ILME-FX30

Normalize:

- model ID;
- firmware version;
- DAT chunk layout;
- FDAT format;
- decryptable prefix;
- filesystem/main-firmware offsets;
- IV/trailer structure;
- protected-body behavior under known prior-generation decrypters.

Goal: identify a transition, plaintext component, packaging mistake, or generation
difference. **Do not treat additional ciphertext as a brute-force path against AES.**

## Phase 3 — Sony platform / OSS differential

### RE-004 — BIONZ XR crypto/platform comparison

- [ ] Compare `elpspacc` releases across BIONZ XR cameras (only FX3A currently found).
- [x] Compare CXD90057 device-tree/clock definitions across six official kernels.
- [x] Track public `SEC_KEY`, `SK_LOAD`, `SK_KEY`, HSM/key-store references.
- [x] Search the compared releases for additional Sony-specific glue.
- [x] Distinguish ordinary Linux raw-key SPAcc use from the absent protected-key caller.

## Phase 4 — Plaintext foothold

Hard milestone:

> Recover one proprietary CXD90057 Sony executable or shared library in plaintext.

Then determine:

- [ ] ELF architecture/ABI;
- [ ] interpreter and shared-library dependencies;
- [ ] filesystem/config paths;
- [ ] IPC mechanisms;
- [ ] device-node access;
- [ ] ioctl usage;
- [ ] startup behavior.

## Phase 5 — Selective rehosting

- [ ] QEMU-user startup probe.
- [ ] Stub only required filesystem/config dependencies.
- [ ] Stub IPC and device dependencies.
- [ ] Capture normalized behavior.
- [ ] Compare behavior against existing real-camera evidence.

Full-system camera emulation remains optional.

## Phase 6 — CrSDKPy/SPTFS fidelity loop

- [ ] Keep CrSDKPy's existing simulator canonical.
- [ ] Translate research observations into simulator regression fixtures.
- [ ] Add timing/order/error envelopes where justified by evidence.
- [ ] Allow firmware/rehosted behavior to improve simulator fidelity without creating
      a hard dependency on Sony_MCRE.
- [ ] Validate SPTFS workflows against the improved offline Sony model.
