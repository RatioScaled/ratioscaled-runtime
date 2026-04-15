# ratioscaled-runtime

Prebuilt firmware runtimes for [RatioScaled](https://github.com/RatioScaled) Chronobox devices.

Each runtime is published as a GitHub release. Tags follow the pattern
`<chip>-<product>-<runtime>-v<semver>`, e.g. `rp2040-chronobox-mp-v1.0.0`.

## Available runtimes

| Tag prefix | Chip | Runtime | Notes |
|------------|------|---------|-------|
| `rp2040-chronobox-mp` | RP2040 | MicroPython | 4×4 macropad with IS31FL3731 LED matrix |

See the [Releases](../../releases) page for downloads and per-build notes.

## Installing

For RP2040-based devices: hold BOOTSEL while connecting USB, then drop the
`firmware.uf2` from the release onto the `RPI-RP2` mass-storage mount that
appears.
