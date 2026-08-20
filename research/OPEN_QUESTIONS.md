# Open questions

## Firmware / cryptography

1. What changed between the publicly known CXD90045 protected-body scheme and
   CXD90057?
2. Is CXD90057 FDAT framing fundamentally the same with a different protected key
   path, or are additional transformations involved?
3. Where is the effective update-body key selected/derived?
4. What role does the separate `CRYPT_BOOT` platform clock/domain play?
5. Which execution environment owns the relevant protected-key operation?

## `CXD90057.dat`

6. Did issue #300's author possess a private signed custom updater payload, or infer
   the filename from PMCA's existing architecture-family naming convention?
7. Did an unavailable development build ever contain `CXD90045.dat` or
   `CXD90057.dat`?
8. Can the inferred custom updater-payload role be independently corroborated?

## Plaintext acquisition

9. Can firmware earlier than the current seven-image corpus expose a transitional
   format? No transition was observed in the present corpus.
10. Did any Sony OSS release expose more proprietary crypto glue?
11. Can one proprietary Sony ELF/shared library be recovered without solving the full
    FDAT body?
12. Which proprietary component instantiates the generic UDIF interfaces or consumes
    the CXD90057 PCIe endpoint helpers?
13. What do the unresolved `RE` and `KEP` names in the SPAcc comment mean?
14. Are any official updater/recovery packages materially different in plaintext
    exposure?

## Emulation

15. Which camera-control responsibilities live in Linux userspace versus Sony AV/real-
    time software?
16. What IPC boundary joins those environments?
17. What minimum set of Sony services/device stubs would be required to rehost a useful
    camera-control process?
18. Which recovered behaviors materially improve CrSDKPy/SPTFS beyond the existing
    deterministic simulator?
