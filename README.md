<div align="center">

<img src="zvuk.png" width="128" alt="Miksher icon">

# 🎧 Miksher

### Hear your PC on every device at once

**A desktop audio mixer that plays the same system sound to several output devices simultaneously — speakers, headphones, a headset — each with its own on/off switch and its own volume.**

[![Java](https://img.shields.io/badge/Java-23-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Zvezdo444et/Miksher/releases)
[![License](https://img.shields.io/github/license/Zvezdo444et/Miksher?style=for-the-badge)](LICENSE)
[![Release](https://img.shields.io/github/v/release/Zvezdo444et/Miksher?style=for-the-badge)](https://github.com/Zvezdo444et/Miksher/releases/latest)

[![Downloads](https://img.shields.io/github/downloads/Zvezdo444et/Miksher/total?style=flat-square)](https://github.com/Zvezdo444et/Miksher/releases)
[![Stars](https://img.shields.io/github/stars/Zvezdo444et/Miksher?style=flat-square)](https://github.com/Zvezdo444et/Miksher/stargazers)
[![Forks](https://img.shields.io/github/forks/Zvezdo444et/Miksher?style=flat-square)](https://github.com/Zvezdo444et/Miksher/network/members)

**[🇬🇧 English](README.md)** | **[🇷🇺 Русский](README_RU.md)**

</div>

---

> 🎚️ **One sound — many devices.** Normally Windows can play to only one output at a time. Miksher captures the system sound through a virtual audio cable and replays it to every device you tick, so a movie, a game or music can be heard on speakers and headphones at the same time.

## 📑 Contents

- [✨ Features](#-features)
- [⚙️ How it works](#️-how-it-works)
- [📥 Installation](#-installation)
- [▶️ Usage](#️-usage)
- [🔨 Build from source](#-build-from-source)
- [🗂️ Project structure](#️-project-structure)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

## ✨ Features

- 🔊 **Simultaneous multi-device output** — the same audio stream is sent to all enabled devices at once, with no re-routing in Windows settings.
- 🎚️ **Volume per device** — every output gets its own slider (0–150 %), applied through the device's master gain, independently of the others.
- ☑️ **Enable / disable per device** — tick only the devices you need right now; unticking a device stops its playback immediately.
- 🔍 **Automatic device detection** — output devices are enumerated via `javax.sound.sampled`, virtual `port` entries are filtered out.
- 🖥️ **System tray mode** — closing the window hides the app to the tray; double-click the tray icon to bring it back, or use **Exit** in the tray menu.
- 🎨 **Native look & feel** — plain Java Swing with the system appearance, no heavy UI frameworks.
- ⚡ **Lightweight** — pure JDK audio APIs (`javax.sound.sampled`), a handful of classes, no audio dependencies to install.

## ⚙️ How it works

```mermaid
flowchart LR
    A["🎮 Game / 🎬 Movie / 🎵 Music<br/>Windows default output:<br/><b>CABLE Input</b>"] --> B["VB-CABLE<br/>virtual cable"]
    B --> C["Miksher<br/>captures <b>CABLE Output</b><br/>44.1 kHz · 16-bit · stereo"]
    C --> D["🔊 Speakers<br/>own volume"]
    C --> E["🎧 Headphones<br/>own volume"]
    C --> F["🎙️ Headset / other device<br/>own volume"]
```

1. **Capture** — `DeviceManager.getSystemCaptureLine()` looks for the VB-CABLE capture endpoint (`cable` + `output` in the mixer name) and reads the system audio from it as a `TargetDataLine` (44 100 Hz, 16-bit, stereo).
2. **Fan-out** — every chunk of captured audio is handed to each enabled device panel in `MainFrame`.
3. **Playback** — an `AudioPlayer` per device opens a `SourceDataLine` on its mixer and writes the stream; the panel slider maps linearly onto the line's `MASTER_GAIN` control.
4. **Tray** — `Main` hides the frame on close (`HIDE_ON_CLOSE`) and keeps the app alive in the system tray.

> ⚠️ **VB-CABLE is required.** Miksher captures sound from the virtual cable, so it must be installed and set as the default playback device (see [Usage](#️-usage)). The ready-made installer puts it there for you.

## 📥 Installation

### Ready-made installer (recommended)

1. Download **`Miksher_Setup.exe`** from the [latest release](https://github.com/Zvezdo444et/Miksher/releases/latest).
2. Run the installer — it installs Miksher and the [VB-CABLE](https://vb-audio.com/Cable/) virtual audio driver for you.
3. Launch **Miksher** from the Start menu, set `CABLE Input` as the default Windows playback device (step 1 under [Usage](#️-usage)), tick your devices — batteries of settings are not needed.

### From source

See [Build from source](#-build-from-source) — you need a JDK 23 and Maven, plus VB-CABLE for actual playback.

### Requirements

| | |
|---|---|
| **OS** | Windows 10 / 11 (64-bit) |
| **Audio driver** | [VB-CABLE](https://vb-audio.com/Cable/) virtual audio cable (installed automatically by `Miksher_Setup.exe`) |
| **For building from source** | JDK 23+, Apache Maven 3.9+ |

## ▶️ Usage

1. **Route the sound through the cable.** In Windows → *Settings → System → Sound*, set **`CABLE Input`** as the default output device. Everything Windows plays now goes into the virtual cable instead of a physical device.
2. **Launch Miksher.** All available output devices appear as a list — one row per device.
3. **Tick the devices you want to hear.** Each ticked device starts receiving the same sound immediately.
4. **Adjust the volume** with the slider next to each device. Devices stay independent: headphones at 40 % do not affect speakers at 100 %.
5. **Close the window** when done — the app keeps running in the system tray. Double-click the tray icon to reopen it, or choose **Exit** from its menu to quit for real.

## 🔨 Build from source

```bash
git clone https://github.com/Zvezdo444et/Miksher.git
cd Miksher
mvn clean package
```

Then either run the packaged jar:

```bash
java -jar target/miksher-1.0-SNAPSHOT.jar
```

or simply run the `zvezdo4et.Main` class from your IDE (IntelliJ IDEA recommended).

To produce a distributable installer, the jar is wrapped into an `.exe` with [Launch4j](https://launch4j.sourceforge.net/) and packaged with [Inno Setup](https://jrsoftware.org/isinfo.php) — a sample script is included in the repo as [`InnoSetupCode.iss`](InnoSetupCode.iss).

## 🗂️ Project structure

```text
Miksher/
├── src/main/java/zvezdo4et/
│   ├── Main.java                      # entry point, system tray
│   ├── core/
│   │   ├── AudioPlayer.java           # playback to one device + its volume
│   │   └── DeviceManager.java         # output enumeration, VB-CABLE capture line
│   └── ui/
│       ├── MainFrame.java             # main window, capture loop
│       └── DeviceControlPanel.java    # one device: enable checkbox + volume slider
├── InnoSetupCode.iss                  # installer script (Inno Setup)
├── zvuk.png / zvuk.ico                # app icon
├── pom.xml                            # Maven build (Java 23)
└── LICENSE                            # MIT
```

**Tech stack:** Java 23 · Swing · `javax.sound.sampled` · Maven · Inno Setup / Launch4j · VB-CABLE

## 🛠️ Troubleshooting

| Problem | What to check |
|---|---|
| **No sound in any device** | Is **`CABLE Input`** set as the default Windows playback device, and is VB-CABLE installed? Without it there is nothing to capture. |
| **`Ошибка захвата` (capture error) dialog** | The capture line could not be opened — install VB-CABLE (or run `Miksher_Setup.exe`, which installs it) and make sure no other app is hogging the cable. |
| **A device is missing from the list** | Only real output devices are shown (`port` entries are filtered out). Check the device is connected and enabled in Windows sound settings, then restart Miksher. |
| **The window "disappeared" after closing** | It did not crash — it hid to the **system tray**. Double-click the Miksher tray icon to restore it. |
| **Sound plays but only on one device** | Tick every device you need in the list; unticked devices receive nothing. |

## 🤝 Contributing

Issues and pull requests are welcome — see the [Issues](https://github.com/Zvezdo444et/Miksher/issues) page. Small fixes, new features and translations are all appreciated.

## 📄 License

Released under the [MIT License](LICENSE) — © 2026 [Zvezdo4et](https://github.com/Zvezdo444et).

---

<div align="center">

⭐ **If Miksher is useful to you, please star the repo** ⭐

[![GitHub stars](https://img.shields.io/github/stars/Zvezdo444et/Miksher?style=social)](https://github.com/Zvezdo444et/Miksher/stargazers)

</div>
