# SiteWatchIQ ChirpStack Lab

This ARM64 lab app uses US915 sub-band 2 with a local Semtech UDP gateway.
Installation requires authorized GHCR package-read access.

Before first start, set a unique bootstrap password (at least 12 characters)
in Configuration. Store it in your password manager. The ChirpStack username
is `admin`. The optional HTTP console port is disabled initially. Enable it
only on a trusted, isolated management LAN or use an established secure
tunnel. Send gateway traffic to the appliance LAN address on UDP 1700.
Keep both ports off the WAN. After verifying login, clear the bootstrap
option. The admin credential remains in the app database.

Include this app in an encrypted Home Assistant backup. The app uses cold
backups and retains its device keys and gateway records in private app data.
