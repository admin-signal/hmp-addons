# Changelog

## 0.8.11

- Check the active KNOT route before recovery and during uploads. Report the Home Assistant time zone for weekly 4 AM backups.

## 0.8.10

- Support weekly and on-demand encrypted full recovery backups without Recorder history using the local Home Assistant recovery automation.

## 0.8.9

- Retrieve enrolled sensor history up to 365 days where Home Assistant Recorder has retained it.
- Report daily data disk capacity and available space to HMP Admin without extra permissions.

## 0.8.8

- Keep unchanged sensor and binary sensor reports at their Home Assistant report times. Update the LoRaWAN Bridge to 0.7.2 for repeated MQTT values.

## 0.8.7

- Read reporting settings at durable startup, enrollment and on Admin request. No scheduled settings polling.

## 0.8.6

- Add supported reporting interval reads and locked Beta changes with readback. Requires compatible Cloud support.

## 0.8.5

- Recover missing monitored EM300-ZLD reports with compatible local ChirpStack and Cloud support.

## 0.8.4

- Backfill EM300-ZLD sensor history with the compatible LoRaWAN bridge and Cloud in durable mode.

## 0.8.3

- Admin-enabled cellular reporting using the HAOS gateway and encrypted, temporary password delivery. Enable the site in Cellular Management. This replaces local SSH key setup.

## 0.8.2

- Optional KNOT uplink reporting for durable installations with a dedicated read-only SSH account. Compatible HMP cloud support is required.

## 0.8.1

- Show Home Assistant manufacturer and model in compatible HMP Admin device discovery.

## 0.8.0

- Migrate both standard and durable Edge messaging to MQTT 5.0.
- Preserve existing topics, payloads, authorization, persistent data and outbound mutual TLS on TCP 8883.
- Validate broker rejection codes and preserve bounded durable receipt/reconnect handling.

## 0.7.0

- Upload encrypted recovery backups with per-home HMP authorization and verified replacement.
- Read-only backup access; retain default Supervisor role and private administration.
- Save the Home Assistant emergency kit separately; configure daily backups excluding history/media.
- Include HMP and sensor-related add-on data; replacement radios require separate recovery qualification.
- Requires compatible Cloud support and explicit per-home enablement.

## 0.6.1

- Complete older-history request/reply routing in durable MQTT mode.
- Keep history subscription failures separate from existing durable telemetry delivery.
- Authorize each reading against current enrollment and monitoring permissions.
- Return compressed observations with accurate partial coverage; historical reads never trigger live alerts.
- Requires compatible Cloud history support. Recorder retention is configured globally and separately.
- Preserve persistent data, existing grants, private administration and amd64/ARM64 selection.

## 0.6.0

- Add bounded, read-only sensor history retrieval through the existing outbound connection.
- Authorize each reading against current enrollment and monitoring permissions.
- Return compressed observations with accurate partial coverage; historical reads never trigger live alerts.
- Requires compatible Cloud history support. Recorder retention is configured globally and separately.
- Preserve persistent data, existing grants, private administration and amd64/ARM64 selection.

## 0.5.8

- Classify enabled ZHA LQI diagnostics and Zigbee/Z-Wave protocol using HA registry metadata.
- Show LQI separately from dBm RSSI, with Z-Wave LQI labeled unsupported. Explicit onboarding remains required.
- Requires the compatible LQI Cloud discovery validator before this add-on update.
- Preserve persistent data, explicit reading permissions, private administration and amd64/ARM64 selection.

## 0.5.7

- Expand remote discovery from 100 to 1000 readings so later-sorted battery/RSSI entities are available.
- Retain the 120 KiB MQTT response budget and explicit partial-list reporting, with efficient payload fitting.
- Requires the expanded Cloud discovery validator before this add-on update.
- Preserve persistent data, explicit reading permissions, private administration and amd64/ARM64 selection.

## 0.5.6

- Identify enabled Z-Wave node RSSI diagnostics through Home Assistant registry metadata.
- Associate signal-strength readings with their physical devices for the HMP Admin battery/RSSI screen.
- Reuse explicitly authorized, change-suppressed telemetry with dBm units and startup/reconnect readings.
- Preserve persistent data, permissions, private administration and amd64/ARM64 selection.

## 0.5.5

- Remove a configured device and all its HMP readings while leaving it paired in Home Assistant.
- Resume interrupted removals and confirm completion after the running registry reloads.
- Reject old onboarding/removal requests after fresh onboarding.
- Preserve existing appliance identity, permissions, private administration and amd64/ARM64 selection.

## 0.5.4

- Fix Tailscale status using fixed Supervisor metadata reads with the default role.
- Add staff-only status/start/stop for the fixed Community Tailscale add-on.
- Require manual boot, disabled watchdog and an enabled verified Running switch before Start.
- No Supervisor management role; preserve existing monitoring/device authorization.
- Separate amd64 and ARM64 images with automatic architecture selection.
- Optional staff pairing with device-generated key and persistent identity.

## 0.5.3

- Add staff-only status/start/stop for the fixed Community Tailscale add-on.
- Require manual boot, disabled watchdog and an enabled verified Running switch before Start.
- Preserve Supervisor permissions and existing monitoring/device authorization.
- Separate amd64 and ARM64 images with automatic architecture selection.
- Optional staff pairing with device-generated key and persistent identity.

## 0.5.2

- Separate amd64 and ARM64 images with automatic architecture selection.
- Optional staff pairing with device-generated key and persistent identity.

## 0.5.0

- Optional staff pairing with device-generated key and persistent identity.

## 0.4.0

- Group discovered readings by their Home Assistant device.
- Add selected existing readings with reviewed names, rooms and visibility.
- Recoverable monitoring activation; device control remains disabled.

## 0.3.2

- Add Home Assistant telemetry subscription and capture diagnostics for durable mode.
- Log telemetry publication acknowledgment without exposing entity IDs or state values.

## 0.3.1

- Add native/durable MQTT connection and subscription diagnostics.
- Log initial status publication and sanitized native transport failures.

## 0.3.0

- Optional stored-event delivery and appliance health reporting.
