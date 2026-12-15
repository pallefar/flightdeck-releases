# FlightDeck releases

Download page for the **AI Innovation Lab** and the **FlightDeck Companion** desktop apps, for TE Connectivity colleagues.

**Download page:** https://pallefar.github.io/flightdeck-releases/ — always the newest version, with release notes and install steps.
All versions: [Releases](https://github.com/pallefar/flightdeck-releases/releases).

This repository holds **releases only, no code**. The source code is private.

## Install

| | Windows (x64) | macOS (Apple silicon) |
|---|---|---|
| AI Innovation Lab | `AI-Innovation-Lab-<version>-win-x64.zip` | `AI-Innovation-Lab-<version>-mac-arm64.zip` |
| FlightDeck Companion | `FlightDeck-Companion-<version>-win-x64.zip` | `FlightDeck-Companion-<version>-arm64-mac.zip` |

**Windows**
1. Download the `win-x64` zip, right-click it → **Extract All**.
2. Open the folder and start the app's `.exe`.
3. If Windows SmartScreen says "Windows protected your PC": click **More info → Run anyway** (the apps are not yet signed with a code-signing certificate).

**macOS**
1. Download the `mac` zip and double-click it to unpack.
2. Move the app to **Applications**.
3. The first time: **right-click the app → Open**, then **Open** again in the dialog (the apps are not notarised by Apple yet). After that it opens normally.

## Updates

- **AI Innovation Lab** updates itself from the pre-release `ai-innovation-lab-updates` in this repository: signed with the Lab's update key, checked (signature and SHA-256) before it installs. No account or token needed.
- **FlightDeck Companion** (0.18.3 and newer) updates itself from the pre-release `companion-updates` in this repository: signed, checked before it installs, as a small update package; no account or token needed. Modules are chosen in *Apps → Library*. **Installed 0.18.2 from this page? Download and install the current version once** – 0.18.2 cannot reach the public update channel; after that, updates arrive by themselves.

## Tags

- `ai-innovation-lab-v<version>` – installers of a Lab version
- `flightdeck-companion-v<version>` – installers of a Companion version
- `companion-updates` – the Companion's signed update catalogue, update packages and modules
- `ai-innovation-lab-updates` – the Lab's update channel (`app-latest.json` + zips), replaced with each release
