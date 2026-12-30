# MAAK firmware updates

This repository distributes signed application updates for MAAK devices over Bluetooth. It contains no development sources or factory programming images.

## Stable channel

The MAAK app selects the hardware branch assigned to the device (for example, `version_1.1`) and reads [channels/stable.json](channels/stable.json) on that branch. The `main` branch is a disabled template. Never fall back to another branch or to the latest GitHub release. An `enabled` value of `false` means no update is offered. Release listings alone do not indicate approval for customer rollout.

When enabled, match `source_branch`, `product` and `soc` to the device, compare the four numeric version components, and offer only newer compatible firmware. Download the versioned HTTPS `url` and verify `size_bytes` and the SHA-256 of the entire file before starting the Bluetooth transfer. A missing, invalid or unreachable channel should leave the device unchanged.

## Release files

- `zephyr.signed.bin` is the signed application for BLE OTA.
- `dfu_application.zip` packages the same application for compatible DFU tools.
- `manifest.json` describes the version, target and OTA download.
- `checksums.sha256` lists file digests.

Use the MAAK app to update your device.
