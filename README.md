# Miksher

**English** | [Русский](README.ru.md)

![Java](https://img.shields.io/badge/Java-23-orange?style=flat-square)
![Windows](https://img.shields.io/badge/Platform-Windows-blue?style=flat-square)
![License](https://img.shields.io/github/license/Zvezdo444et/Miksher?style=flat-square)

A small Windows app that plays the same PC sound on several output devices at once — speakers, headphones, a headset — each with its own volume. Windows normally plays to only one output at a time, so Miksher goes through a virtual cable (VB-CABLE): it captures the sound from the cable and replays it to every device you tick.

## Features

- The same audio stream goes to all ticked devices at once; no need to switch outputs in Windows settings.
- Volume per device: a 0–150% slider for each output, independent of the others.
- Each device can be turned on and off separately; unticking stops its playback immediately.
- Output devices are detected automatically via `javax.sound.sampled`; virtual `port` entries are filtered out.
- Closing the window only hides the app to the system tray. Double-click the tray icon to open it back, **Exit** in the tray menu quits for real.
- Plain Java Swing with the system look — no UI frameworks and no audio dependencies to install.

## How it works

1. **Capture.** `DeviceManager.getSystemCaptureLine()` finds the VB-CABLE capture endpoint (the mixer's name contains `cable` and `output`) and reads the system audio from it as a `TargetDataLine` (44 100 Hz, 16-bit, stereo). For this to work, `CABLE Input` has to be set as the default Windows playback device.
2. **Fan-out.** Every captured chunk is handed to each enabled device panel in `MainFrame`.
3. **Playback.** Each device has its own `AudioPlayer` that opens a `SourceDataLine` on its mixer; the panel slider maps onto the line's `MASTER_GAIN` control.

## Requirements

- Windows 10/11 (64-bit)
- [VB-CABLE](https://vb-audio.com/Cable/) virtual audio cable — the installer below puts it there for you
- To build from source: JDK 23+, Apache Maven 3.9+

## Installation

Download **`Miksher_Setup.exe`** from the [latest release](https://github.com/Zvezdo444et/Miksher/releases/latest) and run it. The installer installs Miksher together with the VB-CABLE driver. Then:

1. In Windows *Settings → System → Sound*, set **`CABLE Input`** as the default output device.
2. Launch Miksher and tick the devices you want to hear.
3. Set the volume for each device with its slider.

## Usage

1. Route the sound through the cable (step 1 above). Everything Windows plays now goes into the virtual cable instead of a physical device.
2. Launch Miksher — all available output devices appear as a list, one row per device.
3. Tick the devices you need. Each ticked device starts receiving the same sound immediately.
4. Adjust the volume per device. Devices stay independent: headphones at 40% do not affect speakers at 100%.
5. Close the window when done — the app keeps running in the system tray.

## Building from source

```bash
git clone https://github.com/Zvezdo444et/Miksher.git
cd Miksher
mvn clean package
java -jar target/miksher-1.0-SNAPSHOT.jar
```

Or just run the `zvezdo4et.Main` class from your IDE (IntelliJ IDEA recommended). To make a distributable installer, the jar is wrapped into an `.exe` with [Launch4j](https://launch4j.sourceforge.net/) and packaged with [Inno Setup](https://jrsoftware.org/isinfo.php) — a sample script is included as [`InnoSetupCode.iss`](InnoSetupCode.iss).

## Project structure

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

Stack: Java 23 · Swing · `javax.sound.sampled` · Maven · Inno Setup / Launch4j · VB-CABLE

## Troubleshooting

| Problem | What to check |
|---|---|
| No sound in any device | Is **`CABLE Input`** set as the default Windows playback device, and is VB-CABLE installed? Without it there is nothing to capture. |
| Capture error dialog («Ошибка захвата») | The capture line could not be opened. Install VB-CABLE (or run `Miksher_Setup.exe`, it installs the driver) and make sure no other app is hogging the cable. |
| A device is missing from the list | Only real output devices are shown (`port` entries are filtered out). Check the device is connected and enabled in Windows sound settings, then restart Miksher. |
| The window "disappeared" after closing | It did not crash — it hid to the **system tray**. Double-click the Miksher tray icon to restore it. |
| Sound plays on only one device | Tick every device you need in the list; unticked devices receive nothing. |

## License

MIT — see [LICENSE](LICENSE). © 2026 [Zvezdo4et](https://github.com/Zvezdo444et).
