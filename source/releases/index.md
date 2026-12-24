---
title: Releases
status: DRAFT
---

# Releases

## Version Naming Convention

UniSDK follows the **MAJOR.MINOR.PATCH** format (e.g., `1.2.3`):

- **MAJOR**: Incompatible API changes
- **MINOR**: Backward-compatible feature additions
- **PATCH**: Backward-compatible bug fixes

## Current Version

Current version information is defined in `common/include/tlk_sdk_version.h`.

## Version Compatibility

### Chip Support Matrix

| SDK Version | TL321X | TL721X | TLSR922X | TLSR952X | TL322X | Notes |
|---------|--------|--------|----------|----------|--------|------|
| 0.2.0 | ✅ | ✅ | ✅ | ✅ | - | Initial version |
| 0.3.0 | ✅ | ✅ | ✅ | ✅ | - | Adds BLE Host v2, MCUboot, TL321X i2s |
| 0.4.0 | ✅ | ✅ | ✅ | ✅ | - | Modular SDK: TLKPKG packages, registry server, git fallback |
| 0.4.1 | ✅ | ✅ | ✅ | ✅ | - | New UART API, logger refactor, pinmux aliases/reservation; MCU packages 0.1.2 |
| 0.4.2 | ✅ | ✅ | ✅ | ✅ | ✅ (preliminary) | FreeRTOS, BLE host and MCUboot packages, new build system; MCU packages 0.1.3, TL322X 0.1.0 |

### Toolchain Versions

| Component | Version Requirement |
|------|---------|
| CMake | >= 3.20.0 |
| Python | >= 3.10 |
| Ninja | >= 1.10 |
| West | >= 0.14.0 |
| RISC-V GCC | V5.4.1+ |

## Version History

### v0.4.2

- [v0.4.2 Release Notes](0.4.2/Unified_SDK_Release_Note.md)

### v0.4.1

- [v0.4.1 Release Notes](0.4.1/Unified_SDK_Release_Note.md)

### v0.4.0

- [v0.4.0 Release Notes](0.4.0/Unified_SDK_Release_Note.md)

### v0.3.0

- [v0.3.0 Release Notes](0.3.0/Unified_SDK_Release_Note.md)

### v0.2.0

- [v0.2.0 Release Notes](0.2.0/Unified_SDK_Release_Note.md)

## Upgrade Guide

Detailed upgrade guides and migration instructions will be provided with future version releases.
