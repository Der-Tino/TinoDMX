<p align="center"><img src="docs/logo/tinodmx-256.png" width="150" alt="TinoDMX logo"></p>

<h1 align="center">TinoDMX</h1>

<p align="center"><b>A live light show controller and DMX test tool for Android – over Art-Net.</b><br>
Big scene pads, effects in time with the music, your own fader desk – on the phone or tablet you already have.</p>

<p align="center">
<a href="https://github.com/Der-Tino/TinoDMX/releases/latest"><img src="https://img.shields.io/github/v/release/Der-Tino/TinoDMX?label=download&color=f0b53a" alt="Latest release"></a>
<a href="https://github.com/Der-Tino/TinoDMX/actions/workflows/build.yml"><img src="https://github.com/Der-Tino/TinoDMX/actions/workflows/build.yml/badge.svg" alt="Build"></a>
<img src="https://img.shields.io/badge/Android-8.0%2B-3ddc84" alt="Android 8.0+">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="GPL-3.0"></a>
</p>

<p align="center"><img src="docs/screenshots/show.png" width="820" alt="The Show page: scene pads for every song part, show keys, fixtures, colour palette and effects"></p>

Patch your fixtures from a library of **1781 devices**, then play the show from big pads – colour, dimmer and movement effects follow the tempo, BLACKOUT / SMOKE / STROBE / BLINDER are one finger away. Built after the Wolfmix idea: quick to learn, nothing technical in the way. Keys and pads look and light up like a hardware controller, so on a dark stage you see at a glance what is on.

No ads, no tracking, no account. Free and open source.

## What's in it

### Show – play the light
- **Scene pads** for every song part out of the box: Intro, Verse, Chorus, Breakdown, Bridge, Solo, Drop, Outro and a dim *Changeover* light. The playing scene lights up and glows.
- **LIVE / EDIT** – in EDIT the output keeps running untouched while you change scenes blind; **+** on an empty pad makes a new one, *→ Send live* puts your edit out.
- **⏺** stores whatever is running onto a pad.
- **Show keys** – BLACKOUT, SMOKE, STROBE, BLINDER and **TAP** tempo.
- **Fixtures and groups** – tap to choose, long-press for *only this one*.
- **Colour, Dimmer, Move, Beam** pages with 24 effects (rainbow, chase, wave, pulse, circle, figure 8 …), speed in beats, size and fan; gobo, prism, zoom and more straight from the fixture definitions.
- **Stage view** – every lamp glows in the colour it outputs; tap lamps to choose them, drag them to where they hang, make a group of them.
- **Help built in** – the **?** key explains the page, a long press explains any effect.

### Patch – what hangs where
- **1781 QLC+ fixtures** (searchable), generic templates and your own fixtures; modes, number of devices, universe and address (the next free one is suggested).
- **Groups** – create them and tick their members right in the patch.
- **Outputs per universe** – own Art-Net IP or off.
- **Import** `.dmxpatch` / `.fixture` from the [Tino MIDI2DMX plugin](https://github.com/Der-Tino/MIDI_2_DMX) for Reaper, its whole folder as `.zip`, QLC+ projects (`.qxw`) and fixtures (`.qxf`).

### Fader – your own desk
- **Short vertical faders** with desk caps and a **FLASH** key under each one.
- Build the desk yourself: **+ Fixture** (from the patch, or any library fixture at a start address) or **+ Channels**; every group gets a bar with its name, every fader its function in colour.
- **Off / Test / Hold** – nothing goes out by accident; Test ends when you leave the page.
- Colour lamps, presets, *Clear faders* with undo.

### Monitor and Tinotronix – see what's on the wire
- **Monitor** – all 512 channels as readable tiles (8 to 32 per row), every Art-Net device on the network in one table: what it sends, what it puts out.
- **Tinotronix** – a phosphor DMX scope after the Tektronix 475, with MEMORY, TRACE and zoom. Runs full screen.
- Show either, both or neither as a tab (settings).

### Save and share
- **💾 Save show** as a **TinoDMX file** (`.tinodmx` – everything: patch, scenes with effects, stage, faders, settings) or as a **QLC+ project** (`.qxw`).
- Share everything via WhatsApp, mail or Drive, back it up to Downloads; opening the file restores it.
- One **Send** switch for the whole app, and a line under the tabs that always says who is sending where.

## Install

1. Download `TinoDMX-vX.Y.Z.apk` from the [latest release](https://github.com/Der-Tino/TinoDMX/releases/latest) and open it on your phone or tablet.
2. Allow installing from this source once when Android asks.
3. Updates install over the old version – your patches and scenes stay.

| Android | |
| --- | --- |
| **10 and newer** | **Recommended.** Everything incl. Wi-Fi low-latency mode for steady Art-Net receiving. |
| 9 | Works fully; Wi-Fi uses the older high-performance mode. |
| 8.0 / 8.1 | Works, without the glow around the playing scene and without notch handling in full screen. |
| 7 and older | Not supported. |

Tested so far in BlueStacks and on an Android tablet – reports from other devices are very welcome in [Compatibility](https://github.com/Der-Tino/TinoDMX/discussions/categories/compatibility).

## Quick start

1. Put the phone on the same Wi-Fi as your Art-Net node.
2. **Patch** → *+ Fixture*: pick your lights, universe and start address.
3. **Show** → choose fixtures, tap a colour or an effect; tap **⏺** and a pad to keep it.
4. Switch **Send** on (top right). The line under the tabs shows where it goes, e.g. `● Sending: Show (U0) → 255.255.255.255 · 44/s`.

Broadcast to 255.255.255.255 works out of the box on any Wi-Fi; enter a node's IP in the settings to send to it directly.

## Troubleshooting

| Problem | Check |
|---|---|
| Nothing lights up | **Universe numbering:** Art-Net counts from 0, some software (e.g. QLC+) calls universe 0 “Universe 1”. Try one lower or higher. |
| Nothing lights up | Is the fixture's start address in the patch the one set on the device? |
| Values flicker or jump back | Another controller sends the same universe. The Monitor's device table shows who. |
| “No Wi-Fi / local network found” | Mobile data alone won't do – connect to the stage Wi-Fi. |
| Wi-Fi keeps disconnecting | Android may drop Wi-Fi without internet; answer *Stay connected* with *Yes / always*. |
| Broadcast doesn't arrive | Some networks block broadcasts – enter the node's IP in the settings. |

## Community

- 💡 **Ideas and wishes:** [Feature Requests](https://github.com/Der-Tino/TinoDMX/discussions/categories/feature-requests)
- 📱 **Which phones, tablets and nodes work:** [Compatibility](https://github.com/Der-Tino/TinoDMX/discussions/categories/compatibility)
- 🐞 **Something broken:** [open an issue](https://github.com/Der-Tino/TinoDMX/issues)

## Build and contribute

Plain Android framework and Kotlin – no third-party libraries, no Google services, no internet access beyond your local network.

```
./gradlew assembleDebug testDebugUnitTest
```

Changes go in through pull requests; every pull request is built and tested by GitHub Actions. A release is made when `versionName` in `app/build.gradle.kts` changes on `main` – the notes come from `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`.

## Support

TinoDMX is free and stays free. If it helps your shows, you can support it via [Ko-fi](https://ko-fi.com/dertino) or [GitHub Sponsors](https://github.com/sponsors/Der-Tino).

## Credits and license

- Fixture library: [QLC+ fixture definitions](https://github.com/mcallegari/qlcplus) (Apache License 2.0, see `app/src/main/assets/library/QLCPLUS-LICENSE.txt`)
- Tinotronix uses **Share Tech Mono** by Carrois Type Design, SIL Open Font License 1.1 (`app/src/main/assets/fonts/ShareTechMono-OFL.txt`)
- TinoDMX: [GPL-3.0-or-later](LICENSE)

<sub>Art-Net™ Designed by and Copyright Artistic Licence Holdings Ltd.</sub>
