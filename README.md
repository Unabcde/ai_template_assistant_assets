# AI Template Assistant Assets

Public runtime assets for AI Template Assistant.

This repository is used only for downloadable release assets such as the local cutout engine package. The main application source code is not stored here.

## Cutout engine

Release asset name:

```text
cutout_engine_win_x64_v1.0.0.zip
```

The desktop app reads `tools/cutout/manifest_release.json`, downloads this package from GitHub Releases, verifies its SHA-256 hash, and installs it into the user's local Godot data directory.