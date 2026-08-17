# Local source artifacts

This directory contains locally acquired vendor/source material used during Sony_MCRE
research.

The actual files are intentionally excluded from Git. Only this documentation,
`SHA256SUMS.txt`, and `manifest.json` are tracked.

## Current local artifacts

Current local working set:

```text
BODYDATA.DAT
elpspacc.tar.gz
linux-kernel.tar.gz
Update_ILMEFX3V300.dmg
Update_ILMEFX3V300.zip
```

The extracted `Update_ILMEFX3V300/` directory belongs under `Private sandbox/`, not
here, because it is generated research material rather than a pristine source artifact.

## Hashing

Before relying on an artifact in a published finding, record its exact SHA-256.

PowerShell:

```powershell
Get-FileHash .\BODYDATA.DAT -Algorithm SHA256
Get-FileHash .\elpspacc.tar.gz -Algorithm SHA256
Get-FileHash .\linux-kernel.tar.gz -Algorithm SHA256
Get-FileHash .\Update_ILMEFX3V300.dmg -Algorithm SHA256
Get-FileHash .\Update_ILMEFX3V300.zip -Algorithm SHA256
```

The canonical identity of an artifact is its **hash + exact byte size**, not merely its
filename.
