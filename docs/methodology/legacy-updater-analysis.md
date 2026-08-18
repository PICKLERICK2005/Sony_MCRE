# Legacy updater analysis methodology

## Goal

Determine whether Sony's legacy PC updater decrypts CXD90057 firmware on the host or
primarily validates/transports the protected firmware to the camera.

## Procedure

1. Acquire the official legacy updater package.
2. Separate generic self-extractor code from the actual updater payload.
3. Inventory updater executables, DLLs, and firmware payloads.
4. Inspect the real updater binary for DAT handling, CRC validation, transport,
   cryptographic API imports, known Sony AES material, and AES implementation
   fingerprints.
5. Recover only enough protocol structure to locate the decryption boundary.
6. Compare with existing public PMCA updater protocol implementation before
   re-reversing solved transport details.

## Initial conclusion

The investigated Windows updater clearly parses Sony DAT chunks, verifies integrity,
negotiates update state, and streams firmware through a vendor SCSI transport. No
convincing host-side CXD90057 protected-body decrypt path was identified.
