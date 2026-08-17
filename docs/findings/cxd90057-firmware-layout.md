# CXD90057 firmware layout — initial FX3/FX3A findings

## FX3A 2.02

- model: `ILME-FX3A`
- firmware: `2.02`
- file: `BODYDATA.DAT`
- size: `786,758,048` bytes
- SHA-256:
  `3c5e549c690fbbf4cdc5f98d5f6f03445c5a9cfc2cd1a442d3ebd64eaebf5b4f`

### Outer container — OBSERVED

Recognizable Sony DAT chunks include `DATV`, `PROV`, `UDID`, `FDAT`, and `DEND`.

### Decryptable FDAT metadata — OBSERVED

The common first-stage Sony AES layer yields valid `UDTRFIRM` metadata.

Recovered values:

- firmware version: `2.02`
- model ID: `0x91030081`
- region: `0x00000000`
- updater-filesystem offset: `0x00000200`
- updater-filesystem size: `0x00132000`
- main-firmware offset: `0x00132200`
- main-firmware size: `0x2EA2EE00`

### FX3 comparison — OBSERVED

Investigated legacy FX3 2.04/2.05 images used model ID `0x91030080` and showed the same
updater-filesystem offset/size and main-firmware starting offset.
