# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Signal K connection now recovers after the server closes it, for example on a
  server restart ([SignalK/SensESP#1095](https://github.com/SignalK/SensESP/issues/1095)).
  SensESP is pinned to upstream commit `49fdb8a` until a release includes the fix.

### Changed

- Manual: troubleshooting now describes the delay in rejoining WiFi after a
  power loss (about 86 seconds measured once on a Raspberry Pi access point).

## [0.1.2] - 2026-10-23

First release checked against a real CV7: the sensor is read through OPTO_IN
and wind and temperature appear on NMEA 2000 and in SignalK (one board, one
sensor).

### Added

- System health in SignalK: `sensorDevice.sh-esp32-cv7.uptime`, `.freeMemory`,
  `.systemHz`, `.ipAddress` and `.wifiSignalLevel`.
- WiFi watchdog: the board restarts after 180 s without WiFi (editable in the
  web UI card "WiFi Watchdog"). It arms only after the first connection, so a
  board without a configured network keeps running.

### Changed

- `rx_invert` now defaults to on. On the test unit (yellow to ISO_IN, green to
  ISO_GND) the sensor decodes cleanly only with it on; with it off almost no
  sentence got through. Boards that already saved the setting keep their saved
  value, and a flash of the merged image resets it to the new default.
- Manual, spec and test plan updated with the measured behaviour.
- Manual: the setup access point name and password (`sh-esp32-cv7` /
  `thisisfine`) and the setup page address are now documented (sections 3.4
  and 4).

## [0.1.1] - 2026-10-23

Fixes from a code review and from the first run on a real SH-ESP32. The board
boots, starts its web server and answers the serial console with USB and the
NMEA 2000 bus connected. The CV7 input and the NMEA 2000 output are still not
verified on hardware.

### Fixed

- Serial console and the version banner printed nothing, because `Serial.begin`
  was never called (SensESP's `SetupLogging()` does not start it). The console
  commands from the manual (section 7.3) now work. Found on hardware with 0.1.0.
- `raw on`: a window that dropped lines now always prints one
  `rx: (N lines not shown)` note. Before, the note depended on the uptime
  and could stay silent for a sensor sending every 500 ms.
- IIMWV angles of exactly 360 (for example 360.0 from rounding 359.95) are
  now accepted and normalised to 0 instead of dropping the sentence.
  Angles above 360 are still rejected.
- PGN 130312 (temperature) is now sent with SID 0xFF (not available) instead of
  the wind SID, so the temperature and wind PGNs no longer imply a shared
  sample. Built and unit tested only, not verified on hardware.
- Serial console: a line longer than 159 characters is now ignored as a whole
  with one error message. Before, its tail was run as a separate command.
- The temperature SignalK path is now validated in the web UI and the serial
  console: dot separated names of letters, digits and underscore, no spaces,
  no leading, trailing or doubled dot, at most 120 characters. Before, any
  text up to 120 characters was accepted and the SignalK server then ignored
  the deltas silently. A saved path that does not pass is ignored on load and
  the default is kept.

## [0.1.0]

First release. **Untested on hardware.** The firmware builds, and the NMEA
0183 parser and the conditioning code have native unit tests, but it has not
been run on a real SH-ESP32 with a real CV7. Whether OPTO_IN can receive the
CV7 current loop, and the wire polarity, are open questions
([SPEC.md](SPEC.md) section 13). The checklist for finding out is
[docs/HARDWARE_TESTS.md](docs/HARDWARE_TESTS.md).

### Added

- NMEA 0183 input on UART2, RX on GPIO 35 (OPTO_IN), 4800 baud by default,
  optional RX inversion. Parses IIMWV (apparent wind) and WIXDR (air
  temperature in Celsius). Sentences with a bad checksum or any other
  content are dropped.
- Conditioning in this order: wind speed scale, wind angle offset, damping.
  Output rate limiter with an interval from 500 ms to 60000 ms.
- NMEA 2000 output on CAN (TX GPIO 32, RX GPIO 34): PGN 130306 (apparent
  wind) and PGN 130312 (temperature, with a configurable instance).
- SignalK output over a SensESP WebSocket client: `environment.wind.angleApparent`,
  `environment.wind.speedApparent` and a configurable temperature path
  (default `environment.outside.temperature`), in SI units.
- A quantity stops being published when no valid sentence for it has arrived
  for 3 seconds.
- SensESP web UI with login (default `admin` / `cv7admin`), WiFi and SignalK
  provisioning, OTA updates (default password `cv7ota`), and a settings card
  "CV7 sensor and outputs" persisted to flash.
- USB serial console at 115200 baud: `help`, `get`, `set`, `save`.
- Console command `status` (counters, last readings and their age, output
  counts, SignalK and WiFi state, baud, rx_invert), `status reset` and
  `raw [on|off]`.
- Firmware version derived from `git describe`.
- Release workflow: on a `v*` tag, CI builds the firmware and attaches a
  merged flash image (`sh-esp32-cv7-<version>-merged.bin`) and the OTA image
  (`sh-esp32-cv7-<version>-ota.bin`). Tags with a hyphen suffix are
  published as prereleases.
- Apache-2.0 license.

[Unreleased]: https://github.com/BoatHacks/SH-ESP32-CV7-firmware/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/BoatHacks/SH-ESP32-CV7-firmware/releases/tag/v0.1.2
[0.1.1]: https://github.com/BoatHacks/SH-ESP32-CV7-firmware/releases/tag/v0.1.1
[0.1.0]: https://github.com/BoatHacks/SH-ESP32-CV7-firmware/releases/tag/v0.1.0
