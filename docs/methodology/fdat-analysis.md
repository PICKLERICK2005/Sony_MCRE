# DAT / FDAT analysis methodology

## Goal

Identify and parse the Sony firmware container without assuming that the complete
protected firmware body can be decrypted.

## Procedure

1. Verify artifact identity by SHA-256 and exact byte size.
2. Parse the outer Sony DAT structure.
3. Locate the `FDAT` chunk.
4. Compare its framing against public `fwtool.py` knowledge.
5. Apply only publicly known/common first-stage decryption where justified.
6. Validate decryption through expected structural plaintext (`UDTRFIRM`).
7. Parse model/version/filesystem/main-firmware metadata from the decryptable prefix.
8. Test known prior-generation decrypters only as falsifiable hypotheses.
9. Record failures explicitly.

## Initial finding

The FX3A 2.02 image retains recognizable Sony DAT/FDAT structure. The common Sony
first-stage AES layer recovers the FDAT metadata prefix and expected `UDTRFIRM`
structure, while the post-prefix CXD90057-protected body is not recovered by the known
CXD90045 path.
