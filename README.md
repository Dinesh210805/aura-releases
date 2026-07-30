# AURA — releases

Signed Android builds of **AURA**: an app that turns a physical Android phone into a
**Model Context Protocol (MCP) server over WebRTC**, plus an on-device agent that drives
the same tools by voice or text.

Any MCP client — Claude Code, Claude Desktop, Cursor, Copilot — can drive real hardware
peer-to-peer. No root, no ADB, no cloud round-trip.

> This repository distributes **release binaries only**. It contains no source code.

## Download

Grab the latest APK from the [**Releases**](../../releases/latest) page.

## Install

1. Download the `.apk` onto your phone.
2. Android will ask you to allow installing from an unknown source. This is expected for
   any app not distributed through the Play Store.
3. Open AURA and follow onboarding — it walks you through the permissions it needs,
   including the Accessibility service the automation tools depend on.

**Requires Android 8.0 (API 26) or newer.** Builds include `arm64-v8a`, `armeabi-v7a`,
and `x86_64`.

## Connecting an MCP client

Install the bridge once (published on npm), pair with the PIN the app shows, then point
your MCP client at the local daemon:

```bash
# Pre-warm once - this downloads native WebRTC dependencies and can take a minute.
# Do this BEFORE adding AURA to your MCP client, or the client's startup timeout will
# fire during the download and the first session will look like a failure.
npx aura-mcp-connect@latest --version

# Pair with the PIN shown in the app
npx aura-mcp-connect pair <PIN>
```

The bridge runs a shared local daemon at `http://127.0.0.1:4816/mcp`, so several MCP
clients can use one phone link at the same time.

## Current limitations

- **Same network only.** Phone and computer must be on the same LAN. Cross-network
  connectivity requires a TURN relay that is not yet configured.
- **No automatic updates.** Sideloaded builds do not update themselves. The app shows a
  banner when a newer release is available and links you here.
- **Large download (~220 MB).** These are universal builds carrying on-device perception
  models and native libraries for three CPU architectures. Per-architecture builds are
  planned to cut this substantially.

## Verifying a download

Every release lists its APK SHA-256. To check what you downloaded matches:

```bash
# Windows (PowerShell)
Get-FileHash aura-<version>.apk -Algorithm SHA256

# macOS / Linux
shasum -a 256 aura-<version>.apk
```

All releases are signed with the same key, so updates install cleanly over earlier
versions without uninstalling.

## Privacy

Crash reports are collected to diagnose failures. Usage analytics record only the **name,
duration, and success or failure** of a tool call — never task content, screen content,
tool arguments, or tool results.
