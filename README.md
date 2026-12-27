# aether-os-manifest — Pinned AOSP 16 QPR2 + Digitalis ARM64 Manifest

This repository pins all **1,011** upstream AOSP 16 QPR2 (`android16-qpr2-release`) and Digitalis ARM64 repositories to exact full-length commit SHAs used to build **AetherOS 16** (`aether_x86_64`) reproducibly.

## Sync

```bash
repo init -u https://github.com/legendary-cookie/aether-os-manifest.git -b main --depth=1 --git-lfs
repo sync -c -j4 --no-tags --no-clone-bundle --retry-fetches=8
```

Then build with [legendary-cookie/aether-os](https://github.com/legendary-cookie/aether-os).
