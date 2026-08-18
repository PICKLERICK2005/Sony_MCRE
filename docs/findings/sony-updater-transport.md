# Sony legacy updater transport

## Scope

Only the updater information useful for locating the crypto boundary is preserved here.
Sony-PMCA-RE already contains mature public implementation of this transport.

## Initial observations — OBSERVED

The investigated FX3 updater:

- recognizes Sony DAT chunk types;
- performs integrity/CRC checks;
- negotiates update state/version;
- streams firmware in bounded packets;
- uses Windows SCSI pass-through.

The legacy transport uses Sony vendor SCSI command `0x7A` and application commands
corresponding to init, guard check, version query, mode switch, firmware write,
complete, and get-state.

## Interpretation — INFERRED

The Windows host primarily validates/transports the protected firmware rather than
performing the CXD90057 protected-body decryption itself.
