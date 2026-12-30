https://github.com/user-attachments/assets/d5774ef9-370f-4920-b7e5-347b506a2fc0

<p align="center">
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1"><img src="docs/images/hero.png" width="100%" alt="Vibe Mic 3. Use the DJI Mic 3 transmitter to send Fn, Return and Command Z on your Mac."></a>
</p>

<p align="center"><strong><a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/download/mic3-v0.2.1/Vibe-Mic-3-0.2.1-macOS-arm64-notarized.zip">Download for Mac</a></strong> <sub> Apple silicon, macOS 26+ | Notarized by Apple</sub></p>

<h3 align="center">Copy this prompt and send it to your coding agent</h3>

```text
Install Vibe Mic 3 on my Mac from https://github.com/JosssphZhou/dji-vibe-mic. Leave listening paused and keep my existing microphone settings.
```

<p align="center"><sub>Use a DJI Mic 3 receiver connected by USB. Try the settings in offline preview without a microphone.</sub></p>

<!-- badges:start -->
<p align="center">
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/stargazers"><img src="https://img.shields.io/github/stars/JosssphZhou/dji-vibe-mic" alt="GitHub stars"></a>
  <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1"><img src="https://img.shields.io/badge/Vibe_Mic_3-0.2.1-ef8118" alt="Vibe Mic 3 0.2.1"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B-26282b" alt="macOS 26 and later">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-26282b" alt="MIT license"></a>
</p>
<!-- badges:end -->

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a> | <a href="https://github.com/JosssphZhou/dji-vibe-mic/releases/tag/mic3-v0.2.1">Release notes</a> | <a href="TESTING.md">Testing</a>
</p>

<p align="center">
  <strong>Forked from <a href="https://github.com/Misakago/dji-vibe-mic">Misakago/dji-vibe-mic</a>.</strong> This fork focuses on DJI Mic 3 and USB control on macOS.
</p>

## What Vibe Mic 3 is

Vibe Mic 3 maps the two buttons on a DJI Mic 3 transmitter to three Mac shortcuts. Tap the link button to start dictation, tap it again to stop, then tap power to press Return. Your dictation app needs to respond to a single Fn press for this example to work.

<p align="center">
  <img src="docs/images/settings.png" width="752" alt="Vibe Mic 3 offline preview with a rotatable transmitter, a language switch and three editable shortcuts.">
</p>

Switch between **中文** and **English** at the top right. The menu bar changes with the window. Drag the transmitter to see its buttons and clip. Click a button on the model or a gesture name to preview the mapping without sending a keystroke.

## Why Vibe Mic 3

| Transmitter gesture | Default shortcut | What happens on the mic |
| --- | --- | --- |
| Tap link | Fn | Fires on release, without waiting for a double tap. |
| Tap power | Return | Starts a recording. The app requests a stop and waits for confirmation. |
| Double-tap power | ⌘Z | Toggles noise cancellation. The app restores the previous state and checks it. |

- **Choose your own shortcuts.** Click a shortcut, press a new key combination, or press Esc to cancel. Each mapping has a switch. Changes apply across apps and are saved locally.
- **Connect over USB.** The app finds one supported receiver and monitors one transmitter in any of its four slots. No serial number, audio driver or cloud account is required.
- **Keep the link button responsive.** Only single taps are mapped on this button. Double-tapping it can switch the transmitter's wireless mode.

> [!IMPORTANT]
> Pause listening before making a recording you want to keep. Power gestures are inferred from recording and noise cancellation changes. Receiver screen controls can also trigger shortcuts. A tap may leave a short audio file. The app never deletes recordings. If the receiver disconnects, check the recording light and noise cancellation on the transmitter.

## How to use

### Install Vibe Mic 3 on your Mac

[Download Vibe Mic 3 v0.2.1](https://github.com/JosssphZhou/dji-vibe-mic/releases/download/mic3-v0.2.1/Vibe-Mic-3-0.2.1-macOS-arm64-notarized.zip) for Apple silicon running macOS 26 or later. Unzip the archive and drag **Vibe Mic 3.app** into Applications. The prerelease is signed with Developer ID and notarized by Apple.

1. Connect one DJI Mic 3 receiver (`2ca3:4015`) by USB and pair one transmitter. The app starts paused and stays paused while dji-vibe-mic or Mic3 Power is running.
2. For Fn alone, turn off both power mappings. To use power gestures, enable both button controls on the receiver and disable loop recording, automatic recording at power-on and low-battery recording. Check free space. The app leaves these settings and vibration unchanged.
3. Click **Allow access**. Accessibility lets the app check focus and send shortcuts. Input Monitoring lets it read the link button. Click the status under the app name to check permissions or retry.
4. Click **Start listening**. Wait for **Connected and listening**, then test in a blank document. Return can send a chat message. Use **Pause** before recording audio.

Click the reset arrow next to **Shortcuts** to restore all three shortcuts and turn their switches on. Duplicate bindings are rejected, even for disabled rows. Disabling a power mapping leaves that gesture's native mic behavior in place.

### Build and preview

Use Xcode command line tools with Swift 6.2 or later and C++17. The scripts verify and build the bundled libusb source offline. Local builds use an ad hoc signature.

```sh
git clone https://github.com/JosssphZhou/dji-vibe-mic.git
cd dji-vibe-mic
./test.sh
./build.sh
".build/Vibe Mic 3.app/Contents/MacOS/VibeMic3" --self-test
open ".build/Vibe Mic 3.app" --args --preview
```

Click **Play demo** to preview enabled gestures in sequence. Offline preview never connects to a device, sends keystrokes or saves edits. Normal launches remember your language and shortcuts. The interface has been tested on a Mac. [Physical Mic 3 testing](TESTING.md) of the unified build is still pending.

## Community

Please include your macOS version, firmware version and the gesture you tested when reporting a problem in [Issues](https://github.com/JosssphZhou/dji-vibe-mic/issues). Omit device serials, recordings and private messages.

We forked [dji-vibe-mic v0.3.3](https://github.com/Misakago/dji-vibe-mic/tree/6e6e709974ea10b351b5349d309ed8d8cd697956) and adapted its USB input, keyboard safeguards and shortcut recorder. This fork adds Mic 3 power gestures using the telemetry parsers from [SanMurakami/mic3-bridge](https://github.com/SanMurakami/mic3-bridge). It does not install the upstream virtual microphone. Thanks to both projects.

<p align="center"><sub>Independent community project. No affiliation with DJI. <a href="LICENSE">MIT license</a> | <a href="NOTICE.md">Upstream credits and third-party licenses</a></sub></p>
