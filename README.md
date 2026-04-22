# wraith-webrtc

> **Authorized use only.** This module is part of [Wraith](https://github.com/tilmana/wraith), an educational security research tool. Do not use against systems without explicit permission. See the [LICENSE](../../LICENSE) for details.

WebRTC IP leak module for Wraith.

## What it does

- Creates a disposable `RTCPeerConnection` with a public STUN server (`stun.l.google.com:19302`)
- Harvests local and public IP addresses from ICE candidates
- Bypasses VPN/proxy to reveal the target's real network addresses

## UI

- **Panel**: live status, IP count, scan count, last scan timestamp, and a "Re-scan" button for on-demand collection
- **View**: IP table with classification (Public/Private/Loopback/Link-local), first/last seen timestamps, scan history table, and CSV/JSON export

## Capture

| Type | ID | Persist | Description |
|------|----|---------|-------------|
| poll | `webrtc-ips` | yes | Polls every 1s until STUN completes, then stops |

## Commands

| ID | Description |
|----|-------------|
| `re-scan` | Trigger a fresh STUN scan on demand; results flow back through the poll |

## Screenshots

See [demo screenshots](https://github.com/tilmana/wraith#webrtc-screenshots) in the main Wraith repo.

## Install

Clone or copy this directory into the Wraith `modules/` folder, run `pnpm install`, and restart the dev server. The framework discovers modules automatically.
