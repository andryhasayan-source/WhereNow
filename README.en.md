<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0D0F14?style=for-the-badge" />
  <img src="https://img.shields.io/badge/python-3.10+-FFB020?style=for-the-badge" />
</p>

# WhereNow?

[Русская версия](README.md)

A Windows tool that determines your real internet exit point (IP, country, city) and monitors the stability of that location while a VPN or proxy connection is active.

![screenshot](screenshots/main.png)

## What it does

- Detects current IP, country and city — regardless of connection type
- Tracks location changes in real time
- Catches the moment a VPN tunnel drops (traffic falling back to your real IP)
- Useful for testing the stability of any VPN/proxy configuration

## Supported connection types

- Full TUN/TAP tunnels (WireGuard, OpenVPN, Amnezia, Outline, system VPN)
- System HTTP/SOCKS proxy (Windows registry)
- Proxy via environment variables (HTTP(S)_PROXY / ALL_PROXY)
- PAC / AutoConfigURL (best-effort)
- Local clients: Xray/V2Ray/Clash/Mihomo/sing-box/Hiddify/Nekoray/Shadowsocks/Tor (automatic port scan)

## Implementation highlights

- Runs from the system tray: closing the window doesn't quit the app — a compact desktop widget keeps showing the current location
- Capsule-shaped widget (country flag + code/name), always on top, resizable via corner drag
- Auto-check interval configurable from the tray/widget menu: 15 sec / 30 sec / 1 min, saved between launches
- Multi-service consensus voting for geolocation to filter out false positives
- Double confirmation before reporting a country change
- Single-instance protection
- Remembers window and widget position between launches

## Installation

1. [Releases](https://github.com/andryhasayan-source/WhereNow/releases) → download the latest `WhereNow.exe`
2. Run it — no installation needed

Requirements: Windows 10 / 11

## What's new in this version

- App now minimizes to the tray instead of quitting; a location widget stays on the desktop
- Configurable auto-check interval (15 sec / 30 sec / 1 min)
- Smoother, sharper widget rendering (anti-aliased edges, translucent backing, shadow)
- Fixed a bug that could leave the process running in memory after the window was closed

## Feedback

Bugs and suggestions — in [Issues](https://github.com/andryhasayan-source/WhereNow/issues).

## License

[MIT](LICENSE)
