<div align="center">

<img src="assets/app-icon.png" width="200" height="200" alt="SoundRoute" />

<h2>SoundRoute</h2>
<p>Per-app audio routing for Mac.<br/>Route each app to different speakers, headphones, or monitors — with per-app volume, EQ, and profiles.</p>

<a href="https://soundroute.toolab.dev"><img src="https://img.shields.io/badge/Download-SoundRoute-6366F1?style=for-the-badge&logo=apple&logoColor=white" alt="Download SoundRoute"/></a>

<br/><br/>

<a href="https://soundroute.toolab.dev"><img src="https://img.shields.io/badge/website-soundroute.toolab.dev-blue?style=flat" alt="Website"/></a>
<img src="https://img.shields.io/badge/platform-macOS%2014.2+-lightgrey?style=flat&color=blue" alt="Platform"/>
<img src="https://img.shields.io/badge/version-1.0.1-blue?style=flat" alt="Version"/>
<img src="https://img.shields.io/badge/license-proprietary-lightgrey?style=flat" alt="License"/>

</div>

<br/>

## About

**SoundRoute** is a lightweight macOS menu bar app that lets you route each app's audio to a different output device. Send Slack to your AirPods, Spotify to your speakers, and games to your headset — all at once. Per-app volume control, 10-band EQ, and audio profiles included.

Built on Apple's Core Audio Taps (macOS 14.2+), SoundRoute provides native, low-latency per-app audio routing without virtual audio drivers.

## Key Features

- **Per-App Audio Routing** — Route each app to a different output device. Slack to AirPods, YouTube to speakers, games to headset.
- **Per-App Volume Control** — Individual volume sliders for every audio app, independent of the system volume.
- **Multi-Device Output** — Send one app's audio to multiple devices simultaneously.
- **10-Band EQ** — Per-app equalizer with built-in presets (Bass Boost, Vocal, Podcast, Gaming, Movie, and more).
- **Volume Boost** — Amplify any app up to 4x beyond the system maximum.
- **Audio Profiles** — Save and switch between complete audio routing setups with one click or keyboard shortcut.
- **Live Activity Detection** — Filter to show only apps currently producing audio.
- **VU Meter** — Real-time audio level visualization per app.
- **Pin & Ignore** — Pin frequently used apps to the top, hide apps you don't need.
- **Device Auto-Detection** — Instantly detects when you connect or disconnect headphones, speakers, or monitors.
- **Automatic Updates** — Built-in Sparkle updater keeps the app current.

## How It Works

SoundRoute uses **Core Audio Taps**, an official Apple API introduced in macOS 14.2, to intercept per-app audio output and redirect it to any connected device — without installing audio drivers or kernel extensions.

```
App Audio Output
    ↓  Core Audio Tap (per-app capture)
    ↓  Aggregate Device (tap + target device)
    ↓  AVAudioEngine (volume, EQ, VU meter)
    ↓
Target Output Device (AirPods / Speaker / USB / HDMI)
```

## Getting Started

### Download
1. Visit **[soundroute.toolab.dev](https://soundroute.toolab.dev)** to download the latest version.
2. Open the `.dmg` file and drag SoundRoute to your Applications folder.
3. Launch SoundRoute — it appears as an icon in your menu bar.

### Quick Start
1. Click the menu bar icon to open the SoundRoute panel.
2. You'll see a list of apps currently using audio.
3. Click the output device button next to any app to choose where its audio goes.
4. Adjust per-app volume with the slider, or expand the EQ section to fine-tune.

## Pricing

| Plan | Price | |
|------|-------|-|
| **Lifetime** | **$12.99** | **One-time purchase** |

<p align="center">
<a href="https://soundroute.toolab.dev/#pricing"><b>View pricing &#8594;</b></a>
</p>

## System Requirements

- **macOS 14.2 (Sonoma)** or later

## Comparison

| Feature | SoundSource | Audio Hijack | Loopback | **SoundRoute** |
|---------|-------------|--------------|----------|----------------|
| Per-app volume | Yes | Yes | No | Yes |
| Per-app routing | Yes | Yes | Yes | Yes |
| 10-band EQ | Yes | Yes | No | Yes |
| VU meter | No | Yes | No | Yes |
| Multi-device output | No | Yes | Yes | Yes |
| Audio profiles | No | No | No | Yes |
| Price | $39 | $59 | $99 | **$12.99** |

## Links

- **Website:** [soundroute.toolab.dev](https://soundroute.toolab.dev)
- **Contact:** [contact@toolab.dev](mailto:contact@toolab.dev)

---

<div align="center">
<sub>Made by <a href="https://toolab.dev">toolab.dev</a></sub>
</div>
