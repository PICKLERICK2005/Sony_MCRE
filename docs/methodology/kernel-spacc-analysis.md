# Kernel / SPAcc analysis methodology

## Goal

Understand the CXD90057 crypto-accelerator interface and distinguish ordinary Linux
raw-key crypto usage from protected/secure-key mechanisms potentially relevant to
firmware update.

## Procedure

1. Acquire Sony's official OSS release.
2. Inspect `elpspacc` for cipher/key contexts, userspace/kernel APIs, AES modes,
   raw-key loading, secure-key controls, HSM/key-store registers, and exported accessors.
3. Search the published kernel tree for Sony-specific SPAcc callers.
4. Inspect CXD90057 device-tree and clock/reset definitions.
5. Record missing proprietary layers instead of assuming they exist in another GPL
   component.

## Initial result

The published SPAcc material exposes an ordinary software-supplied key path and
secure-key/HSM-related hardware controls. The Sony-specific caller/key-management layer
relevant to protected firmware was not found in the initially inspected published
kernel tree.
