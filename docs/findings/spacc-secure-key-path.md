# SPAcc and the secure-key path

## Ordinary key path — OBSERVED

Sony's published FX3A SPAcc material supports normal software-supplied cipher keys.

## Protected-key capabilities — OBSERVED

The published hardware interface also exposes secure-key/HSM-related controls and
registers, including secure-key selection/load/state and key-store concepts.

## Missing caller — OBSERVED

The Sony-specific protected-key caller/key-management layer was not found in the
initially inspected public FX3A kernel material.

## Interpretation — INFERRED

A separate Sony proprietary/secure component may select or derive protected keys for
firmware/update operations rather than exposing them through the normal Linux raw-key
API.
