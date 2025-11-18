# N64 Modem Function Classification Report

This document has been split into three separate files for better organization:

- **docs/public_api.md**: Public API functions exported for external use
- **docs/private_functions.md**: Internal implementation functions
- **docs/os_imports.md**: External N64 OS functions imported by the binary

## Summary

The modem ELF binary contains 772 functions total:

- **Public API**: ~22 functions (TOM and CallControl APIs)
- **Private/Internal**: ~750 functions (ASIC, IPC, protocols, utilities, etc.)
- **OS Imports**: 38 external N64 OS functions

The public API provides high-level modem control, while private functions handle the complex implementation details of modem protocols, hardware interfaces, and signal processing.