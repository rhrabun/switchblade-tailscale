# Switchblade Tailscale

A [Switchblade](https://anoma.ly/switchblade/) extension that controls the Tailscale local CLI.

## Requirements

- Switchblade 0.1.1 or newer
- Tailscale installed and logged in
- `tailscale` available on Switchblade's executable search path (Homebrew `/opt/homebrew/bin/tailscale`, `/usr/local/bin/tailscale`, or the standalone CLI)

## Install

```sh
switchblade ext install github:rhrabun/switchblade-tailscale
```

Switchblade installs the `switchblade.toml` asset from the latest GitHub release.

## Commands

- Tailscale: Connect / Disconnect
- Tailscale: Toggle DNS
- Tailscale: Accept Routes On / Off
- Tailscale: Shields Up On / Off
- Tailscale: IP Address
- Tailscale: Use Exit Node / Clear Exit Node
- Tailscale: Ping Machine
- Tailscale: Open Admin Console

This is a declarative `schema = 1` pack using direct `argv` calls plus one AppleScript toggle for DNS; no WASM plugin is needed.

## Postponed

Status, machines, exit-node lists, netcheck and whoami commands are postponed until Switchblade has interactive List/Detail support for local CLI output.

## Limits

Current Switchblade Tier 0 packs have no interactive List/Detail UI or live refresh. This pack focuses on direct state-changing commands and small command results rather than a selectable machine list and menu bar.

On macOS, install the Tailscale CLI wrapper on `PATH` (for example `/usr/local/bin/tailscale`). Pointing directly at `/Applications/Tailscale.app/Contents/MacOS/Tailscale` can make Tailscale try to launch its GUI instead of running CLI commands.

## License

MIT
