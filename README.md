<div align="center">

  # Whisky Reborn 🥃
  *Wine on macOS — Rebuilt, Restored & Modernized*

  A modern macOS Apple Silicon SwiftUI wrapper for **Wine 11.0 (`MSync`)**, **D3DMetal (Metal 4 / GPTK)**, **DXMT**, **DXVK 3**, **KosmicKrisp**, **Smart Winetricks**, and **Full Controller Support**.

</div>

> [!NOTE]
> Upstream Whisky (`Whisky-App/Whisky`) was discontinued and its original engine servers went offline. This fork restores and modernizes Whisky using live **Sikarugir Wine 11.0** + **Template `1.0.27`** runtimes, an interactive **Apple GPTK / D3DMetal `.dmg`** updater, modern DirectX-to-Metal/Vulkan layers, controller support, and bottle management tools.

---

## 🎮 Live In-Game & Launcher Showcase

### Live Gameplay with Metal HUD (*Need for Speed Rivals*)
Running Windows games smoothly on Apple Silicon via **DXVK `1.10.3` Legacy** (`MoltenVK`, **DXVK Async** & **Anti-Flicker Fixes**) at native **Retina `3024×1964` (`2.0x`)** with **macOS Game Mode On** and live **Metal HUD** telemetry:

<p align="center">
  <img width="850" alt="Need for Speed Rivals running via Whisky with Metal HUD" src="./images/08-gameplay-nfs-rivals-metal-hud.png">
</p>

---

### Full Windows Game Launchers Out of the Box
Run **Steam** and **EA App** smoothly inside your Windows 11 bottle — complete with store browsing, downloads, and game launching:

<p align="center">
  <img width="850" alt="Steam running inside Whisky on macOS" src="./images/06-steam-running.png">
</p>

<p align="center">
  <img width="850" alt="EA App running inside Whisky on macOS" src="./images/07-ea-app-running.png">
</p>

---

## ⚙️ App Features & Screenshots

### 1. Whisky Settings, macOS Game Mode & Apple GPTK Updater
View installed **Wine (`11.0` MSync)**, **DXMT (`v0.80`)**, **DXVK 3 (`3.2-gplasync`)**, **DXVK Legacy (`1.10.3`)**, and **D3DMetal (`4.0b3`)** versions at a glance, switch accent **Color Themes**, control **Official macOS Game Mode** (`Auto` / `On` / `Off` with auto-restore on quit), check for App & Engine updates, or **drag and drop an Apple *Game Porting Toolkit* / *Evaluation environment* `.dmg`** directly into Settings to update D3DMetal anytime.

<p align="center">
  <img width="460" alt="Whisky Settings, macOS Game Mode and D3DMetal GPTK Updater" src="./images/01-whisky-settings.png">
</p>

---

### 2. Bottle Dashboard, Drag-to-Reorder & Desktop Shortcuts
Launch pinned Windows shortcuts straight from your bottle dashboard — **drag and drop pinned icons inside the bottle to reorder them** (saved per bottle), or **drag any pinned app directly onto Desktop / Finder to create a standalone macOS `.app` launcher shortcut**, inspect **Installed Programs**, **Running Processes**, and **Wine Logs**, or jump straight to **Open C: Drive**, **Terminal**, **Winetricks**, and **Run**.

<p align="center">
  <img width="850" alt="Bottle Dashboard with pinned apps and quick tools" src="./images/02-bottle-dashboard.png">
</p>

---

### 3. Bottle Configuration, DirectX Backends & Tuning
Per-bottle controls for **Windows 11**, **Retina Mode (High Resolution Mode)**, **MSync / ESync**, **AVX**, one-click **Compatibility Presets**, **5 DirectX Backends** (*D3DMetal*, *DXMT*, *DXVK 3*, *DXVK Legacy*, *WineD3D*), **Vulkan Driver** (*MoltenVK* / *KosmicKrisp*), **DLSS (`MetalFX`)**, **Metal 4**, **FPS Limit**, **HDR / Color Mode**, **GPU Identity Spoof**, and quick launch buttons for **Control Panel**, **Registry Editor**, **Wine Configuration**, and **Task Manager**.

<p align="center">
  <img width="850" alt="Bottle Configuration Wine and Graphics Backend settings" src="./images/03-bottle-config-graphics.png">
</p>

---

### 4. Force Metal HUD, Controllers, macOS Game Mode & Metal
Configure **Force Metal HUD** (live On/Off via `metalperftrace` across direct, **Steam**, and **EA App** games) with `Fn + Shift + F9` / `Fn + Shift + F12` in-game shortcuts, test and map **Xbox, DualSense, DualShock 4, Switch Pro & MFi** controllers (**Test...**, **Open Game Controllers** / `joy.cpl`, driver selection, XInput mapping, PS4/PS5 rumble, and Switch labels), set per-bottle **Official macOS Game Mode** (**Auto-enable when launching programs**), or toggle **Metal Trace** & **DirectX Raytracing**.

<p align="center">
  <img width="850" alt="Force Metal HUD, Controllers, macOS Game Mode and Metal settings" src="./images/04-bottle-config-hud-controllers.png">
</p>

---

### 5. Smart Winetricks Browser
Categorized **Apps**, **Benchmarks**, **DLLs**, **Fonts**, and **Settings** tabs with instant search, custom icons, updated installers (*Steam*, *EA App*, *Battle.net*, *Epic Games*, *GOG Galaxy*, *Rockstar Games*, *WinRAR*, *7zip*), and the one-click **All-in-One MegaPack** (`VC++ 2015–2022`, `All Fonts`, `DirectX 9`, `D3DCompiler 43/47`, `MSXML 6`, `XACT Engine`).

<p align="center">
  <img width="720" alt="Smart Winetricks Browser" src="./images/05-winetricks-apps.png">
</p>

---

## 🛠️ Additional Built-In Tools
* **Per-Program Overrides:** Override DirectX backend, FPS limit, **Force Metal HUD** (`Follow Bottle` / `On` / `Off`), locale, launch arguments, and environment variables per individual `.exe`.
* **Storage & Backups:** Inspect live bottle disk usage, **Clone...**, **Export (`.tar.gz`)...**, and **Import Bottle Backup (`.tar.gz` / `.zip`)...**.
* **Running Processes & Wine Logs:** Live Windows process viewer (`tasklist.exe /FO CSV`) with **Force HUD**, one-click process stop/kill-all, plus a searchable **Wine Logs** viewer.
* **Built-In Release Updater:** Checks [SOHAM4884/Whisky Releases](https://github.com/SOHAM4884/Whisky/releases) for updates directly inside the app.

---

## 💻 System Requirements
* **CPU:** Apple Silicon (`M1` / `M2` / `M3` / `M4` series)
* **OS:** macOS Sonoma `14.0` or later *(macOS Tahoe / `27+` supported for Metal 4 features)*

---

## 📦 Installation
1. Download **`Whisky_v1.dmg`** from the [Latest Release](https://github.com/SOHAM4884/Whisky/releases/latest).
2. Open the `.dmg` and drag **Whisky** into **Applications**.
3. **First-Time Open (Unsigned / Ad-Hoc Build):** Because this build is not notarized with a paid Apple Developer ID, if macOS Gatekeeper blocks opening it, go to **System Settings → Privacy & Security → Open Anyway**, or run:
   ```bash
   xattr -cr /Applications/Whisky.app
   ```

---

## 🙏 Credits & Special Thanks
Huge thanks to the developers and open-source projects whose work makes this project possible:

* **[Whisky-App/Whisky](https://github.com/Whisky-App/Whisky)** — **Isaac Marovitz & Contributors** for building the original Whisky macOS app and SwiftUI codebase.
* **[Sikarugir Project](https://github.com/Sikarugir-App/Sikarugir)** ([Engines](https://github.com/Sikarugir-App/Engines) · [Template](https://github.com/Sikarugir-App/Template)) — for maintaining the Wine 11.0 engines and runtime templates that brought Whisky back to life.
* **[DXMT (`3Shain/dxmt`)](https://github.com/3Shain/dxmt)** — **Feifan He & CodeWeavers** for native DirectX 10/11-to-Metal translation and MetalFX upscaling.
* **Apple** — **D3DMetal (Game Porting Toolkit)**, **MetalFX**, **Metal HUD**, `GameController`, and `CoreHaptics`.
* **[DXVK](https://github.com/doitsujin/dxvk) & [DXVK-macOS](https://github.com/Gcenx/DXVK-macOS)** — **Philip Rebohle (`doitsujin`)** & **`Gcenx`** for DXVK and macOS Vulkan compatibility.
* **[MoltenVK](https://github.com/KhronosGroup/MoltenVK) & Mesa3D KosmicKrisp** — **KhronosGroup** and Mesa Vulkan-on-Metal contributors.
* **[CrossOver / Wine](https://www.codeweavers.com/crossover) & [wine-msync](https://github.com/marzent/wine-msync)** — **CodeWeavers**, **WineHQ**, and **`marzent`**.
* **[Winetricks](https://github.com/Winetricks/winetricks)** — **Winetricks contributors** for Windows runtime and installer scripts.
* **Swift Packages:** [SemanticVersion](https://github.com/SwiftPackageIndex/SemanticVersion) (SwiftPackageIndex) · [swift-argument-parser](https://github.com/apple/swift-argument-parser) (Apple) · [SwiftyTextTable](https://github.com/scottrhoyt/SwiftyTextTable) (`scottrhoyt`) · [Progress.swift](https://github.com/jkandzi/Progress.swift) (`jkandzi`).

---

<table>
  <tr>
    <td>
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./images/cw-dark.png">
          <img src="./images/cw-light.png" width="500">
        </picture>
    </td>
    <td>
        Whisky wouldn't exist without Wine and CrossOver. Consider supporting CodeWeavers' upstream Wine work.
    </td>
  </tr>
</table>
