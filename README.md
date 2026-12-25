<p align="center"><img src="assets/banner.svg" alt="ADB / scrcpy Orchestrator banner" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">ADB / scrcpy Orchestrator</h1>

<p align="center">Minimal .NET example for auto-reconnecting multi-device wireless ADB sessions and arranging scrcpy mirrors in a grid.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square" alt="Platform: Android">
  <img src="https://img.shields.io/badge/.NET-C%23-512BD4?style=flat-square" alt=".NET / C#">
  <img src="https://img.shields.io/badge/scrcpy-multi--device-blue?style=flat-square" alt="scrcpy multi-device">
  <a href="https://github.com/FoxCoderGit/adb-scrcpy-orchestrator/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/adb-scrcpy-orchestrator?style=flat-square" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="#-preview-without-devices">Preview (dry run)</a> ·
  <a href="#-run-with-your-own-devices">Run with devices</a> ·
  <a href="https://github.com/Genymobile/scrcpy">scrcpy</a> ·
  <a href="https://developer.android.com/tools/releases/platform-tools">Android Platform Tools</a>
</p>

A small .NET example of monitoring several Android/VR devices, reconnecting TCP/IP ADB sessions and arranging scrcpy windows in a grid.

This publishes the implementation approach developed in VrFoxVideo as a new, minimal standalone example. It does **not** contain the private club application, device inventory, game catalog, installer or driver-management scripts.

## ✨ Highlights

| Feature | How it works |
| --- | --- |
| 🔍 Device discovery | Parses `adb devices -l`, distinguishing online, offline and unauthorized devices |
| 🔁 Auto-reconnect | Reconnects only configured TCP/IP endpoints, with bounded retries |
| 🪟 Grid mirroring | One owned scrcpy process per online device; window positions derived from a configurable grid using scrcpy's window options |
| ♻️ Self-healing | Restart exited mirrors with exponential backoff; ADB commands bounded with timeouts |
| 🛡️ Safe process handling | Arguments use `ProcessStartInfo.ArgumentList` instead of shell command interpolation; never restarts the global ADB server or stops unrelated scrcpy processes |
| 🧪 Dry run | Prints the command plan without ever invoking ADB or scrcpy |

```mermaid
flowchart LR
    A["adb devices -l"] --> B{Device state}
    B -->|online| C[Start owned scrcpy mirror]
    B -->|offline, configured TCP/IP| D[Reconnect with bounded retries]
    B -->|unauthorized| E[Skip]
    D --> A
    C --> F[Place window in grid]
    F -->|mirror exited| G[Restart with exponential backoff]
    G --> C
```

## 👀 Preview without devices

Install .NET SDK 8+:

```sh
dotnet build
dotnet run -- --config config.example.json --dry-run
```

The dry run only prints the command plan. It never invokes ADB or scrcpy.

## ▶️ Run with your own devices

Install [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) and [scrcpy](https://github.com/Genymobile/scrcpy). Put their executable directories on PATH, or set absolute executable paths in a private copy of the JSON config. Authorize/pair the devices yourself, then replace the example serials:

```sh
dotnet run -- --config config.json
```

- Both USB serials and `IP:PORT` serials can be monitored.
- TCP/IP endpoints must already be enabled and authorized; this program does not bypass pairing or enable debugging. Use a trusted network.
- Ctrl+C stops the scrcpy processes started by this instance.
- `--once` performs one reconciliation and then stops those owned processes; use it for connection diagnostics, not persistent viewing.

## 🧭 The approach

1. Parse `adb devices -l` and distinguish online, offline and unauthorized devices.
2. Reconnect only configured TCP/IP endpoints, with bounded retries.
3. Start one owned scrcpy process per online device.
4. Derive window positions from a configurable grid using scrcpy's window options.
5. Restart exited mirrors with exponential backoff; bound ADB commands with timeouts.

Window placement depends on the operating system/window manager and scrcpy version; on some Wayland desktops explicit placement is not supported.

## ✅ Offline verification

```sh
dotnet run --project tests/Orchestrator.Checks.csproj
```

These checks cover parsing, grid positions and configuration errors. The process-free dry-run command above was also checked. Live multi-headset behavior requires testing on your own hardware.

---

Русский: минимальный пример реализации из VrFoxVideo — ADB-переподключение, контроль процессов scrcpy и размещение окон, без публикации личного проекта.

## More projects by FoxCoderGit

- [assetstudio-android](https://github.com/FoxCoderGit/assetstudio-android) — experimental .NET for Android port of AssetStudio for on-device Unity asset export.
- [epk3-emoji-pack](https://github.com/FoxCoderGit/epk3-emoji-pack) — compact 64×64 emoji pack format with a Python optimizer and Android Java decoder.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — inspect APK/XAPK/APKM/ZIP files locally in your browser, no upload.
- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — unofficial Telegram client for Android with Python plugins.
