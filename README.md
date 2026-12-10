# TallyFire

TallyFire receives tally from a vision mixer and sends OSC, UDP or TCP messages when a camera goes On Air, to Preview, or Off.

**Download the latest version from [Releases](../../releases/latest).**

## Supported mixers

- **Any TSL UMD 3.1 or 5.0 mixer**, over UDP or TCP. Ross Carbonite is preset.
- **Blackmagic ATEM**: connects over the network. No extra hardware needed.
- **vMix**: uses its built-in TCP API (port 8099).
- **OBS Studio 28+**: uses its built-in WebSocket server (port 4455). Each scene is a camera.

## Windows

Needs Windows 10 or 11 (64-bit). Download one of these:

- **`TallyFire-Setup-<version>.exe`** is the installer. It adds TallyFire to the Start menu and the desktop, and lets you double-click `.tallyfire` project files to open them.
- **`TallyFire-Portable-<version>.exe`** is a single file. Double-click to run; nothing gets installed.

The builds are not code-signed yet. The first time you run one, Windows SmartScreen may say "Windows protected your PC". Click **More info ▸ Run anyway**.

## Mac

Needs macOS 12 or later. Download the one for your Mac (Apple menu ▸ **About This Mac** shows the chip):

- **`TallyFire-Mac-<version>-arm64.dmg`** for Apple silicon (M1 and newer).
- **`TallyFire-Mac-<version>-x64.dmg`** for Intel Macs.

Open the .dmg and drag TallyFire to Applications. The builds are not notarised yet. The first time you open TallyFire, macOS says it can't check it for malicious software. Click **Done**, then open **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**. If macOS asks whether TallyFire may accept incoming network connections, click **Allow**, or the mixer's tally can't get through.

On a Mac, the keyboard shortcuts use ⌘ instead of Ctrl.

## Getting started

The first time you start TallyFire, a two-step wizard asks which mixer, protocol and port you use. Cameras then appear on the **Live** page automatically as the mixer sends tally. Add the devices you want to control, then add rules saying what to send when each camera goes On Air, to Preview, or Off.

## Tally lights (M5Stick)

Want a red ON AIR light on each camera? Use an **M5Stack StickS3** running [M5 Tally Light](https://github.com/Splashaudio/M5_Tally_light). It's a small WiFi tally light that TallyFire controls with OSC. Its [web installer](https://splashaudio.github.io/M5_Tally_light/) sets it up from Chrome or Edge, and you set up its WiFi from your phone.

To connect a Stick:

1. Press the Stick's front button to see its IP address.
2. In TallyFire, open **Devices** and add a device: **OSC** over **UDP**, the Stick's IP address, port **8000**.
3. On **Rules**, add rules for that camera:
   - When it goes **On Air**, send OSC `/tally/onair` to the Stick.
   - When it goes **Off**, send `/tally/off`.
   - When it goes to **Preview**, send `/tally/preview` (the Stick stays dark on preview).

Use one Stick per camera. Each one needs its own device and rules.

## Projects

Use the project menu at the top left (it shows the project's name):

- **Save** (Ctrl+S) and **Save as…** (Ctrl+Shift+S) write a `.tallyfire` file. It holds everything: the mixer input, cameras and their names, devices, rules and settings.
- **Open project…** (Ctrl+O) loads one. Recent projects are listed in the same menu.
- **New project** starts from scratch.

A dot next to the name means there are unsaved changes. TallyFire asks before discarding them. Your current work is also kept automatically between sessions, even if you never save a project.
