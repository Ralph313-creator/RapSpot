# RapSpot Releases

Official precompiled binary releases for **RapSpot** (portable OpenWrt & Linux PisoWiFi captive portal with ESP32 coinslot, vouchers, pause time, and per-user traffic shaping).

## Supported Targets
- `rapspot-linux-mipsle` — Newifi 3 D2 & MT7621 OpenWrt routers
- `rapspot-linux-arm64` — ARM64 OpenWrt routers & SBCs (AX3000T, NanoPi, Orange Pi, Raspberry Pi 4/5)
- `rapspot-linux-armv7` — ARMv7 OpenWrt routers & SBCs (Orange Pi One, Raspberry Pi 2/3)
- `rapspot-linux-amd64` — AMD / Intel x86_64 (OpenWrt x86_64 or Debian/Ubuntu Linux)
- `rapspot-windows-amd64.exe` — Local Windows `--mock` simulator
- `SHA256SUMS.txt` — SHA-256 verification hashes used by the built-in Admin updater

## Updating an Existing Router
Open **RapSpot Admin** (`http://10.0.0.1/admin`) → **Firmware & Updates** → click **Check for Updates** → **Download & Install Update**.