<div align="center">

# KLYNTRO

**A modern desktop Digital Audio Workstation for music production, mixing, mastering, and AI-assisted composition.**

[![Latest Release](https://img.shields.io/github/v/release/BitReign/KLYNTRO-releases?style=for-the-badge&color=E5A00D&label=Latest%20Release)](https://github.com/BitReign/KLYNTRO-releases/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-111419?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/BitReign/KLYNTRO-releases/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-x64%20Installer-111419?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/BitReign/KLYNTRO-releases/releases/latest)

[Download Latest Release](https://github.com/BitReign/KLYNTRO-releases/releases/latest) · [Features](#features) · [Screenshots](#screenshots) · [Installation](#download--installation) · [AI Co-Producer](#ai-co-producer-optional)

<br />

![KLYNTRO Studio Overview](./docs/screenshots/studio-overview.png)

</div>

---

## About KLYNTRO

**KLYNTRO** is a studio-focused desktop Digital Audio Workstation built around a real-time Web Audio & AudioWorklet engine. It combines multi-track arrangement, built-in synthesizers and drum kits, a full bus-routing mixer, parameter automation, mastering meters, and an optional AI Co-Producer in a fast, dark studio interface.

All projects, recordings, and sample libraries are stored locally on your machine with automatic crash-recovery snapshots and unsaved-session protection.

---

## Features

### Arrangement, Composition & MIDI
- **Multi-Track Arrangement Timeline:** Audio, Instrument, and Drum tracks with grid snapping, clip splitting/duplication, loop regions, timeline section markers, and drag-and-drop sample import.
- **Piano Roll & Step Sequencer:** Full MIDI note and velocity editing with scale highlighting, quantization, `.mid` import/export, and a 16/32-step drum sequencer with swing and accents.
- **Built-In Instruments & Drum Kits:** Polyphonic synths (Subtractive, Bass, Lead, Pad, Pluck, Piano, Electric Piano) and studio drum kits (`808 Studio`, `Acoustic Tight`, `Electro Crisp`).
- **Hardware MIDI & Musical Typing:** Web MIDI hardware controller support plus QWERTY musical typing keyboard (`Z–M` / `Q–I`).
- **13 Genre Starter Templates:** Pre-configured multi-track templates (Trap, Drill, Drift Phonk, Boom Bap, Lo-Fi, Deep House, Peak-Time Techno, EDM, Synth-Pop, and more) plus custom user templates.

### Mixing, Effects & Automation
- **Studio Mixer Console:** Per-track faders, stereo pan, mute/solo-in-place, stereo level meters, Group Buses, and Pre/Post-fader Aux Sends (`Reverb Aux`, `Delay Aux`, custom buses).
- **Real-Time Audio Effects:** Modular insert and master FX chains with live visualizers and custom preset management.
- **Parameter Automation:** Linear, exponential, and step breakpoint curves for volume, pan, sends, and effect parameters.

### Recording, Sample Library & Audio Editing
- **PCM Recording Studio:** Microphone recording via AudioWorklet with take management and automatic track insertion.
- **Sound Browser & DSP Analysis:** Local sample library with waveform previews, favorites, custom categories/packs, and built-in BPM & musical key detection.
- **Non-Destructive Audio Editor:** Trim, fade, normalize, and reverse audio clips directly inside the workstation.

### Mastering & Export
- **Mastering Studio:** Live Stereo Vectorscope, phase correlation meter, LUFS loudness targets (`-14`, `-11`, `-9`, `-16 LUFS`), brickwall limiter, and one-click mastering chains.
- **Offline Rendering & Stems:** High-resolution offline export to **WAV** (16/24/32-bit), **FLAC**, **Opus**, and individual **track stems**.

### AI Co-Producer (Optional)
- **Producer Chat:** Session-aware mixing, sound design, and arrangement guidance.
- **MIDI & Pattern Generation:** Generate playable MIDI clips and step-sequencer drum grooves directly onto tracks.
- **Sample Organizer & Arrangement Coach:** Smart sample categorization/tagging and full song structure planning.

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>Piano Roll & Velocity Editor</strong><br /><br />
      <img src="./docs/screenshots/piano-roll.png" alt="KLYNTRO Piano Roll" />
    </td>
    <td width="50%">
      <strong>Mastering Studio & Loudness Metering</strong><br /><br />
      <img src="./docs/screenshots/mastering-studio.png" alt="KLYNTRO Mastering Studio" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <strong>AI Co-Producer (Bring Your Own Gemini API Key)</strong><br /><br />
      <img src="./docs/screenshots/ai-coproducer.png" alt="KLYNTRO AI Co-Producer" />
    </td>
  </tr>
</table>

---

## Download & Installation

Download the installer for your operating system from the [**Latest Release**](https://github.com/BitReign/KLYNTRO-releases/releases/latest) page:

| Platform | File | Notes |
| --- | --- | --- |
| **macOS (Apple Silicon — M1/M2/M3/M4)** | `KLYNTRO-*-arm64.dmg` | Open the `.dmg` and drag **KLYNTRO** to Applications. |
| **macOS (Intel)** | `KLYNTRO-*.dmg` | Open the `.dmg` and drag **KLYNTRO** to Applications. |
| **Windows (64-bit)** | `KLYNTRO.Setup.*.exe` | Run the installer and follow the setup wizard. |

> **Unsigned build notice:** Until Apple notarization and Windows Authenticode code signing certificates are enabled on releases, macOS Gatekeeper or Windows SmartScreen may display a warning on first launch.

---

## Automatic Updates

KLYNTRO checks this repository for new releases on startup and via **KLYNTRO → Check for updates**.

- You choose when to download an available update and when to restart to install it.
- If you have unsaved session changes when closing or quitting, KLYNTRO prompts you to save before exiting.

---

## AI Co-Producer (Optional)

KLYNTRO works completely offline for music production, recording, mixing, and exporting.

To use the optional **AI Assistant** tab:
1. Open **AI Assistant** in the bottom dock.
2. Enter your own **Google Gemini API key** and click **Save**.
3. Your key is encrypted locally using your operating system's secure credential storage (`safeStorage`) and can be removed at any time.

---

## Platform Scope

- Audio processing uses Chromium's Web Audio API and AudioWorklet engine.
- Native VST3 / Audio Unit / LV2 plugin hosting and low-level ASIO drivers are not included in this build; a local loopback bridge protocol is available in **Audio Settings** for future native host integration.
- This repository hosts **compiled release binaries and update metadata only**.
