# Scoop bucket for Latch

[![Tests](https://github.com/latch-remote/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/latch-remote/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/latch-remote/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/latch-remote/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) manifest for [Latch](https://github.com/latch-remote/latch-releases), low-latency desktop and game streaming between your own computers over Tailscale.

```pwsh
scoop bucket add latch https://github.com/latch-remote/scoop-bucket
scoop install latch/latch
```

Latch installs itself to `%LOCALAPPDATA%\Latch` and updates itself. Open Latch Host and click **Set up as administrator** on the Sharing tab to share the PC. Latch needs [Tailscale](https://tailscale.com) (`scoop install extras/tailscale`).

The Excavator workflow here checks [latch-releases](https://github.com/latch-remote/latch-releases) every four hours and commits new versions.

