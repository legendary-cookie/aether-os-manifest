# aether-os-manifest — Pinned AOSP 16 QPR2 + Digitalis ARM64 Manifest

This repository pins every upstream AOSP 16 QPR2 and Digitalis ARM64 repository revision used to build **AetherOS 16** (ether_x86_64) reproducibly.

## Sync

`ash
repo init -u https://github.com/legendary-cookie/aether-os-manifest.git -b main --depth=1 --git-lfs
repo sync -c -j4 --no-tags --no-clone-bundle --retry-fetches=8
`

Then build with [legendary-cookie/aether-os](https://github.com/legendary-cookie/aether-os).
