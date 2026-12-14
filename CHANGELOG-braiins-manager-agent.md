# Changelog

Notable changes to the **Braiins Manager Agent** Umbrel app, newest first. The
version number is the upstream agent version (`version` in
`braiins-manager-agent/umbrel-app.yml`).

Each entry is the release description from the public release feed — the same
text shown as the in-app update notes. This file keeps the history, since the
manifest's `releaseNotes` only ever holds the current version and is
overwritten on each bump. Entries are added automatically by
`.github/scripts/bump.py` when the [`agent-update`](.github/workflows/agent-update.yml)
workflow opens a bump PR.

<!-- new entries are inserted directly below this line -->

## [4.18.0] - 2026-12-14

The Braiins Manager Agent 4.18.0 release spreads scheduled network scans over time, so that they put less load on your network.

### Improved
- Resync scans are optimized: the agent now spreads them over time and goes through the addresses in a mixed order, to balance the load on the network. Initial and manual scans run at the same speed as before.
- Improved Braiins OS installation and restore actions to ensure immediate and reliable stats polling.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.17.0] - 2026-12-10

The Braiins Manager Agent 4.17.0 release adds hashrate targets, makes data delivery more reliable, and improves error reporting.

### New
- Hashrate target: Braiins Manager can set a hashrate target on a miner, and resume the miner in the same step.

### Improved
- Offline Teraflux miners are now reported as a timeout, not as a fetch error.

### Fixed
- One invalid data item could stop all scan results of a site from reaching Braiins Manager for up to an hour.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.16.0] - 2026-11-25

The Braiins Manager Agent **4.16.0** release adds support for TLS/SSL pools on Braiins OS 26.11 and newer.

### New
- Pool configuration now accepts TLS pools (`stratum+tls`, `stratum+ssl`) on miners with Braiins OS 26.11 or newer. On a miner with older Braiins OS or other firmware, the change is refused before it starts, with a clear reason.
- The agent now reports the tuner type (normal or continuous) of Braiins OS miners. Braiins OS older than 26.11 does not report it.

### Improved
- Pools that a miner reports without a scheme, for example `btc.viabtc.io:3333`, now show as plain Stratum V1 pools. Before, such pools were missing.
- A DPS change on a Braiins OS miner with the continuous tuner type is now refused with a clear reason, and DPS shows as disabled on such a miner.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.15.1-1] - 2026-11-25

Maintenance release of the Umbrel package (Braiins Manager Agent 4.15.0 unchanged).

- The app now runs on arm64 Umbrels such as a Raspberry Pi. The arm64 image contained the wrong agent binary.
- Stopping or updating the app lets the agent shut down cleanly.
- The settings page accepts new credentials only from itself, not from other websites or apps.

## [4.15.0] - 2026-11-24

The Braiins Manager Agent **4.15.0** release makes data polling more reliable on large sites, moves Braiins OS error polling to the agent, and fixes two crashes.

### New
- The agent now controls the error polling of Braiins OS miners, which makes it more efficient.

### Improved
- A slow or unreachable miner no longer delays the next polling round. Other miners no longer miss data, which showed as short dips in power charts.
- An unreachable Braiins OS miner now fails its poll quickly, not after a series of connection timeouts.
- When the connection to Braiins Manager is slow, the agent no longer collects a backlog of waiting polls.
- A miner that does not answer in time is now reported as a timeout, not as a fetch error.
- On stock Antminers, a rejected SSH login is now clearly reported as an SSH credentials issue, not as an HTTP login issue.
- Advanced settings: a miner whose Braiins OS version no longer has a setting is skipped when that setting changes. Reset to default leaves out removed settings.
- Miners with AnthillOS firmware are now marked as unsupported.

### Fixed
- The agent stopped when a rotated log file was deleted while it ran, for example by antivirus software.
- The agent GUI crashed on computers with old or weak graphics drivers, for example Raspberry Pi.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.14.1-1] - 2026-11-23

Maintenance release of the Umbrel package (Braiins Manager Agent 4.14.0 unchanged): rebuilt on Alpine 3.24. The settings page now restarts by itself if it ever stops, and saving new credentials twice in quick succession reliably restarts the agent with the last ones.

## [4.14.0] - 2026-11-04

The Braiins Manager Agent **4.14.0** release adds faster miner scans run by the agent, reads managed network switches, and several improvements.

### New
- The agent reads Cisco Catalyst managed switches over SNMP, so Braiins Manager can show the switch port of each miner.

### Improved
- Collect Device Logs on stock Antminers shows a clear reason when it fails, for example rejected web credentials.
- Collect Device Logs now works on stock Antminer firmware without SSH. The agent downloads the logs through the miner web interface.
- A command whose miner did not answer during detection now says that the miner did not get the command.

### Fixed
- After the computer that runs the agent wakes from sleep, the agent no longer sends a burst of requests to Braiins Manager.
- After the computer wakes from sleep, the agent GUI no longer opens a series of error dialogs.
- Antminer S21 series with stock AML firmware: missing miners stats when the miner reported a damaged hashboard entry.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.13.1] - 2026-10-21

The Braiins Manager Agent **4.13.1** release fixes Antminer L7 miners showing as offline, detects reflashed MARA FW miners, and improves reliability of data from Antminer and WhatsMiner devices.

### Improved
- Miners the agent cannot poll (unrecognized firmware or a miner type mismatch) now report an error instead of sending empty data.
- Collecting agent logs for support now works on busy agents, where the archive was too large to upload. The oldest log files are left out until it fits.
- MARA FW: pausing a miner that is already paused, or resuming one that is already running, no longer shows as a failed command.

### Fixed
- Antminer L7 miners were shown as offline after the 4.13.0 update.
- Miners reflashed from MARA FW to stock firmware or Braiins OS were no longer monitored. The firmware change is now detected.
- Antminer: missing telemetry or failed network configuration on miners that report an empty hostname or MAC address, unusual fan values, or a custom firmware stats format.
- WhatsMiner: missing hashrate, power and temperatures on miners in a non-standard power mode, and missing hashboard data on some newer firmwares.
- Linux: the GUI now exits with an error message when started without a display, instead of crashing.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.13.0] - 2026-09-17

The Braiins Manager Agent 4.13.0 release adds automatic firmware correction, support new models and improves reliability.

### New
- Automatic firmware type correction - firmware type change required manual intervention on UI otherwise it was delayed until next scan Now we try to detect changes during data polling, so it should be corrected sooner.
- Support for Antminer Z15, Z15j (320ksol), Z15 Pro (860ksol) models.

### Improved
- Automatically re-detect miner when it stops providing valid data (e.g. it was reflashed outside of Braiins Manager).
- Faster delivery of data for small/mid-size farms (improved batching)

### Fixed
- Antminer: improved handling of malformed responses from the miner API, preventing missing telemetry on some devices.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.12.0] - 2026-08-17

The Braiins Manager Agent 4.12.0 release adds remote management of BOS+ advanced settings, makes the agent noticeably more resilient when processing large command batches (e.g. ramp-up after curtailment)

### New
- Advanced settings management — the agent now reads the advanced settings of your Braiins OS miners and reports them to Braiins Manager, and you can apply advanced settings changes remotely, directly from Braiins Manager.

### Improved
- Faster recovery after curtailment — duplicate commands are now filtered out before processing, so large command batches (such as resuming a whole site after curtailment) no longer pile up and delay ramp-up.
- Command timeouts — a stuck command can no longer block the agent indefinitely; an optional execution timeout can be configured.
- Firmware installations — Braiins OS+ installations on unsupported old Antminer firmware are now rejected up front with a clear error instead of failing midway.
- License application — applying a license no longer hangs indefinitely on network issues, and error messages are clearer.

### Fixed
- MARA firmware: outlet temperature is now read from the correct sensor, fixing the mismatch between the Workers List and Worker Details.
- Antminer: improved handling of malformed responses from the miner API, preventing missing telemetry on some devices.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.11.1-5] - 2026-07-29

Design polish on the setup page: standard text style in the input fields, button press feedback, corrected spacing and status colors per the Braiins design system.

## [4.11.1-4] - 2026-07-29

Setup page restyled to the Braiins design system: light and dark themes (follows your device setting), Braiins Sans now bundled with the app. The page makes no external requests.

## [4.11.1-3] - 2026-07-29

The app's settings page now shows the Braiins icon in the browser tab (favicon).

Packaging-only update; the Braiins Manager Agent itself is unchanged at 4.11.0.

## [4.11.1-2] - 2026-07-26

The app's settings page now shows the Umbrel app version in the footer, alongside the agent daemon version, so you can tell which package revision you're running.

Packaging-only update; the Braiins Manager Agent itself is unchanged at 4.11.0.

## [4.11.1-1] - 2026-07-26

Home-screen widget refresh: the Umbrel widget now shows an icon for each stat — agent status, miners found, and telemetry — matching umbrelOS's own live-usage widgets.

This is a packaging-only update; the Braiins Manager Agent itself is unchanged at 4.11.0.

## [4.11.0] - 2026-07-24

The Braiins Manager Agent **4.11.0** release adds support for Auradine Teraflux and minor improvements.

### New Features
- Support for Auradine Teraflux: Braiins Manager now supports miners running Auradine Teraflux firmware, including monitoring and management actions such as pause, resume, reboot, locate, and pool configuration.

### Improvements
- MARA FW: Miners running MARA firmware now report their control board serial number.

For help, bug reports, or feature requests, please create a [support ticket](https://help.braiins.com/en/support/tickets/new)

## [4.10.0] - 2026-07-23

Agent 4.10.0. The app page and a new home-screen widget show live agent activity: miners found and when telemetry was last sent to Braiins Manager. The app now runs unprivileged and ships for both x86 and ARM devices.
