# Switchblade Tailscale

Draft Tier 0 extension for [Switchblade](https://anoma.ly/switchblade/) wrapping the Tailscale CLI.

## Requirements

- Switchblade 0.1.1 or newer
- Tailscale installed and logged in
- `tailscale` available on Switchblade's executable search path (Homebrew `/opt/homebrew/bin/tailscale`, `/usr/local/bin/tailscale`, or the standalone CLI)

## Install

```sh
switchblade ext install ./tailscale-switchblade
```

Or from a GitHub release containing `switchblade.toml` as an asset:

```sh
switchblade ext install github:owner/repo
```

## Commands

- Connect / Disconnect
- Copy Status (machines and peers)
- Copy Tailscale IPv4 address
- List exit nodes / Use exit node / Clear exit node
- Accept DNS on/off
- Ping a machine
- Netcheck
- Who Am I
- Open Admin Console

No WASM plugin is needed; this is a declarative `switchblade.toml` pack using direct `argv` calls.

## Limits

Current Switchblade Tier 0 packs have no interactive List/Detail UI or live refresh. This gives command/hotkey control and clipboard output rather than Raycast's selectable machine list and menu bar.
