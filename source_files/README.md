# Local source artifacts

This directory contains pristine vendor/source downloads used during Sony_MCRE
research. The artifacts are excluded from Git; only this README,
`SHA256SUMS.txt`, and `manifest.json` are tracked.

## Local organization

```text
source_files/
|-- firmware/
|   |-- ILCE-1/2.01/Update_ILCE1V201.zip
|   |-- ILCE-7M4/1.05/BODYDATA.DAT
|   |-- ILCE-7SM3/3.01/Update_ILCE7SM3V301.zip
|   |-- ILME-FX3/3.00/
|   |   |-- Update_ILMEFX3V300.dmg
|   |   `-- Update_ILMEFX3V300.zip
|   |-- ILME-FX30/1.05/BODYDATA.DAT
|   `-- ILME-FX3A/2.02/BODYDATA.DAT
|-- oss/
|   |-- ILCE-1/baseline/linux-kernel.tar.gz
|   |-- ILCE-7M4/baseline/linux-kernel.tar.gz
|   |-- ILCE-7SM3/baseline/linux-kernel.tar.gz
|   |-- ILME-FX3/baseline/linux-kernel.tar.gz
|   |-- ILME-FX30/baseline/linux-kernel.tar.gz
|   `-- ILME-FX3A/2.00/
|       |-- elpspacc.tar.gz
|       `-- linux-kernel.tar.gz
|-- README.md
|-- SHA256SUMS.txt
`-- manifest.json
```

Directories disambiguate Sony's generic `BODYDATA.DAT` filename without altering
the pristine downloads. An updater package's directory uses its advertised version;
the package may also contain an older prerequisite updater.

Extracted executables and firmware payloads belong under
`Private sandbox/mira_corpus/`, not here. The canonical identity of every pristine
artifact is its SHA-256 plus exact byte size.
