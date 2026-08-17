# Firmware triage methodology

## Purpose

Determine whether an official Sony firmware image contains directly identifiable
filesystems, executables, platform markers, or recognizable Sony container structure
before committing to deeper reverse engineering.

## Procedure

1. Record exact filename, byte size, SHA-256, source, model, and firmware version.
2. Inspect beginning/end and broad binary structure.
3. Measure block entropy to distinguish obvious plaintext/compressed regions from a
   uniformly high-entropy protected payload.
4. Search for standard executable/filesystem signatures.
5. Search for Linux/userspace, filesystem, bootloader, Sony/PTP/USB, and competing
   RTOS markers.
6. If wrapped in a known Sony container, parse the container before blind carving.
7. Preserve durable findings in the research manifest rather than committing
   diagnostic output.

## FX3A result

The ILME-FX3A 2.02 `BODYDATA.DAT` image showed near-maximal entropy across the main
payload, while the outer Sony DAT container remained structurally recognizable.
