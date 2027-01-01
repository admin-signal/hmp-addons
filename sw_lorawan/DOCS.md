# SiteWatchIQ LoRaWAN Bridge

Install only at sites using SiteWatchIQ ChirpStack and a LoRaWAN gateway.
The package requires authorized private registry access.

Start ChirpStack and the Mosquitto broker first. Enable MQTT discovery
in Home Assistant. Use the private installation guide to register the
gateway, verify forwarding and then set up sensor profiles. No host ports
or device keys are needed by this app.

Include the bridge in encrypted Home Assistant backups. Its site bindings
and pending readings are stored in persistent app data.
