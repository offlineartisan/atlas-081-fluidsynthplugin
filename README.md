# atlas-081-fluidsynthplugin

**Rank sampler** · Play SoundFont presets or a layered sample loop.

![Atlas 081 Rank sampler CLAP editor with Tune, Upper, Body and Damp controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [prof-spock/FluidSynthPlugin](https://github.com/prof-spock/FluidSynthPlugin) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — FluidSynth SoundFont2 wrapper plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-081-fluidsynthplugin/releases) page:

- **Linux (`x86_64`)**: `atlas-081-fluidsynthplugin-linux-x86_64.clap.tar.gz` — extract `atlas-081-fluidsynthplugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-081-fluidsynthplugin-macos-arm64.clap.tar.gz` — extract `atlas-081-fluidsynthplugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=81 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_081_fluidsynthplugin.so` to `atlas-081-fluidsynthplugin.clap`.
On macOS, package `target/release/libatlas_081_fluidsynthplugin.dylib` into `atlas-081-fluidsynthplugin.clap/Contents/MacOS/atlas-081-fluidsynthplugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
