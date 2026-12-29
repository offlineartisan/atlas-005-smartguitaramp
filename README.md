# atlas-005-smartguitaramp

**Heated glass** · Drive a tube-style amp or load a GuitarML model.

![Atlas 005 Heated glass CLAP editor with Heat, Cathode, Air and Output controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [GuitarML/SmartGuitarAmp](https://github.com/GuitarML/SmartGuitarAmp) (Apache-2.0) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Neural-network tube guitar amplifier emulator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-005-smartguitaramp/releases) page:

- **Linux (`x86_64`)**: `atlas-005-smartguitaramp-linux-x86_64.clap.tar.gz` — extract `atlas-005-smartguitaramp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-005-smartguitaramp-macos-arm64.clap.tar.gz` — extract `atlas-005-smartguitaramp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=5 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_005_smartguitaramp.so` to `atlas-005-smartguitaramp.clap`.
On macOS, package `target/release/libatlas_005_smartguitaramp.dylib` into `atlas-005-smartguitaramp.clap/Contents/MacOS/atlas-005-smartguitaramp`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
