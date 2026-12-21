<div align="center">

# ⚽ LiveRoundGoals v1.6

**Real-Time Broadcast Goal Notifications with 7 Built-In TV Presets, 3D Ball Transition, Custom Themes & Live Round Results for eFootball PES 2021 (Sider)**

[![Version](https://img.shields.io/badge/version-1.6-00e676?style=for-the-badge)](https://github.com/uWaazy/LiveRoundGoals-Mod/releases)
[![PES 2021](https://img.shields.io/badge/eFootball-PES%202021%20%2F%20FL-132544?style=for-the-badge)](#compatibility)
[![Sider](https://img.shields.io/badge/Sider-LuaJIT%20%2B%20D3D11-f7c600?style=for-the-badge)](#installation)
[![Themes](https://img.shields.io/badge/Themes%20%26%20Fonts-Guide-ff9f1c?style=for-the-badge)](THEMES_GUIDE.md)

**Languages:** 🇺🇸 **English** | 🇧🇷 [Português (Brasil)](README.pt-BR.md) | 🇪🇸 [Español](README.es.md)

<br/>

<img src="../Previews/preview_3d_transition.gif" alt="LiveRoundGoals v1.6 — 3D Ball Transition Preview" width="82%"/>

</div>

---

## ✨ Features

- **📺 7 Built-In TV Broadcast Visual Presets (`F4` — Single-Key Switch + Instant Live Preview):**
  - Tap **`F4`** anytime to cycle between the adaptive default card and **7 authentic TV broadcast presets**: **Globo / SporTV Clean** *(frameless + Smooth Fade)*, **ESPN / Libertadores**, **Premier League Flash**, **Globo / Premiere Pill**, **Prime Video / CazéTV Glass**, **UEFA / TNT Sports Official** *(with 3D UCL Starball)*, and **DAZN / Serie A Minimal** — each with its own matched procedural **3D Ball style**.
- **⚽ Smooth 3D Ball Transition ("Gol da Rodada" Broadcast Style):**
  - Real-time GPU 3D-shaded spinning football shader with **6 procedural ball designs** at full frame rate with zero stutter.
  - On the default card (`auto` / custom themes), cycle transitions live with **`End`** (`3D Ball Globo`, `Elastic Bounce`, `TV Slide`, `Smooth Zoom`, `Smooth Fade`).
- **🎨 User-Customizable Themes, Fonts & Goal Audio ([Read the Themes Guide](THEMES_GUIDE.md)):**
  - Edit colors, opacity, borders, rounded corners, 3D transition, **any Windows font or custom `.ttf`/`.otf` file** on the default card in `modules\LiveRoundGoals\themes\<theme>\theme.ini`, and **replace the goal notification chime/beep** with any `.wav` audio at `content\LiveRoundGoals\gol.wav` *(or by replacing `modules\LiveRoundGoals\gol.wav`)*.
- **🌟 Official Master League & Become a Legend (BAL) Support:**
  - Officially supports both **Master League** and **Become a Legend (BAL)**, including silent score catch-up when subbed on mid-match without spamming old notifications.
- **📅 Toggleable Round Match Filter (`F5`):**
  - **Same Day & Time (Default):** Shows only matches scheduled on the same day and time window as your match.
  - **Full Round:** Press **`F5`** (or `[2]` in Sider) anytime to toggle and track all matches of the entire round.
- **🫥 Smart Ball-Occlusion Auto-Fade:**
  - Automatically fades to `25%` opacity only when the player carrying the ball passes over the corner occupied by the card.
- **📊 Integrated Round Results Panel (Pause / Halftime / Fulltime):**
  - Starts **disabled by default** on a compact bottom bar synced with PES 2021's menu animation.
  - Press **`R3` / `L3`** on controller **or** **`]` / `[`** (`PgUp` / `PgDn`, `Numpad 7/9`) on keyboard to open the **2-Column Broadcast Grid** 100% synced with official career standings.

---

## 🖼️ Previews

### 📊 Round Results Panel (`L3` / `R3`)
<p align="center">
  <img src="../Previews/preview_08_painel_resultados_rodada.png" alt="2-Column Broadcast Round Results Panel" width="96%"/>
</p>

### 📺 Built-In TV Broadcast Presets (Animated — Switch with `F4`)
<p align="center">
  <img src="../Previews/preview_preset_sportv_clean.gif" alt="Globo / SporTV Clean (Frameless + Smooth Fade)" width="48%"/>
  <img src="../Previews/preview_preset_espn_broadcast.gif" alt="ESPN / Libertadores (3D ESPN Ball)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_pl_goal_flash.gif" alt="Premier League Flash (3D Flight Ball)" width="48%"/>
  <img src="../Previews/preview_preset_premiere_pill.gif" alt="Globo / Premiere Pill (3D Premiere Ball)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_prime_glass.gif" alt="Prime Video / CazéTV Glass (3D Cyber Ball)" width="48%"/>
  <img src="../Previews/preview_preset_ucl_broadcast.gif" alt="UEFA / TNT Sports Official (3D UCL Starball)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_dazn_minimal.gif" alt="DAZN / Serie A Minimal (3D DAZN Ball)" width="48%"/>
</p>

---

## 📦 Installation

> ⚠️ **Patch Compatibility Notice:** This mod was **built and developed on top of BMPES**, and received **some fixes for SP Football Life 2027 (FL27)** *(may or may not work depending on your build/setup)*. Compatibility with **other patches** is not guaranteed.

1. Download **`LiveRoundGoals_v1.6.zip`** from the [Releases](https://github.com/uWaazy/LiveRoundGoals-Mod/releases/tag/v1.6) tab (or copy the `modules` folder from this package).
2. Extract/copy the **`modules`** folder into your main PES 2021 / Sider directory (where `sider.ini` is located).
3. Open **`sider.ini`** in Notepad and ensure these options are enabled:
   ```ini
   luajit.ext.enabled = 1
   match-stats.enabled = 1
   ```
4. Add this line to your Lua modules list in **`sider.ini`**:
   ```ini
   lua.module = "LiveRoundGoals.lua"
   ```
5. Save `sider.ini` and launch the game through **Sider**.

French localization reviewed by [ITRecords38](https://github.com/ITRecords38). Select French with F3 or set lang=fr in config.ini. If the schedule is unavailable, the mod retries at kickoff and skips unverified fixtures. To report a problem, set debug_log=1, restart the game and share the [SCAN] and layout lines from modules/LiveRoundGoals/live_debug.log after removing personal paths.

---

## 🎮 Controls (Controller & Conflict-Free Keyboard)

### Inside Pause / Halftime / Fulltime Menu
| Controller | Keyboard *(unused keys, zero conflict)* | Action |
| :--- | :--- | :--- |
| **`R3`** *(Right Stick Click)* | **`]`** or **`PageDown`** or **`Numpad 9`** | Open Round Results / Next Page |
| **`L3`** *(Left Stick Click)* | **`[`** or **`PageUp`** or **`Numpad 7`** | Previous Page / Back to Stats |
| **`Y` / Triangle** or **`SELECT`** | **`DEL`** or **`Numpad 0`** | Hide / Show Overlay |
| **`A` / `X`** | **`Backspace`** | Close Panel & Return to Stats |

### Global Keyboard Shortcuts *(work anytime without opening Sider — zero conflict with LiveStatsHub)*
| Key | Action |
| :--- | :--- |
| **`F4`** | Cycle Style / Broadcast Preset + **Instant Live Preview** (`auto` / 7 TV presets / custom themes) |
| **`F5`** | Toggle Round Filter *(Same Day & Time [Default] / Full Round)* |
| **`F3`** | Switch Language (`PT-BR` / `EN` / `ES` / `FR`) |
| **`F9`** | Replay Current Preset Test Card |
| **`DEL`** / **`SELECT + L3`** | Hide / Dismiss Overlay in Match or Menus |
| **`End`** | Cycle 3D Transition Style on Default Card *(3D Ball Globo / Bounce / Slide / Zoom / Fade)* |

### Sider Overlay (`Spacebar`)
| Input *(in Sider menu)* | Action |
| :--- | :--- |
| **`[1]`** / **`[2]`** | Cycle Custom Theme / Toggle Round Filter |
| **`[3]`** | Switch Language (`PT-BR` / `EN` / `ES` / `FR`) |
| **`[4]` / `[5]`** | Decrease / Increase Goal Alert Sound Volume (`-10%` / `+10%`) |
| **`[6]`** | Toggle Group Filter *(My Group Only [Default] / My Group + Menu / Full Round)* |
| **`[7]`** | Cycle Screen Corner |
| **`[8]` / `[9]`** | Decrease / Increase Card Scale (`-5%` / `+5%`) |
| **`[-]` / `[=]`** & **`PgUp` / `PgDn`** | Fine-tune X / Y Position |
| **`[0]`** | Toggle Smart Ball Auto-Fade |
| **`[B]`** / **`[T]`** | Cycle Custom 3D Ball Style *(works on any overlay)* / Toggle Auto TV Broadcaster Sync *(optional)* |
| **`[U]`** | Install Automatic GitHub Update *(when available — preserves `config.ini` & themes)* |
| **`[BACKSPACE]`** | Reset Default Layout |

---

## 🛡️ Compatibility & Integrity

- **Development Base:**
  - ✅ **BMPES** *(primary patch where this mod was built and tested)*
  - ⚠️ **SP Football Life 2027 (`FL27`)** *(received compatibility fixes; may or may not work depending on build/setup)*
  - ❓ **Other Patches (VirtuaRED, Dream Patch, SmokePatch, Gogosz, MARFUT, etc.):** *Not guaranteed to work, though dynamic RAM & `.cpk` readers are included.*
- Supports **Steam v1.07.02** and **CPY v1.1.0** executables with any Sider 7.x build, keyboard, and XInput / DirectInput (DualSense/DualShock/USB) controllers.
- Native C++ / Direct2D / D3D11 rendering with asynchronous background `.cpk` indexing (zero gameplay stutter) and integrity seal between `LiveRoundGoals.lua` and `LiveRoundGoals.dll`. Do not rename or modify `LiveRoundGoals.lua`.

---

## 📜 License & Terms of Use

**Copyright © 2026 uWaazy — All Rights Reserved.** See the full [LICENSE](../LICENSE) file.

> 🆓 **100% FREE MOD:** LiveRoundGoals is completely free. **If you paid anyone for this mod, you were scammed.**

- ✅ **Allowed:** Free download and personal, non-commercial offline use in PES 2021 / SP Football Life.
- ❌ **Prohibited without permission from uWaazy:** Re-uploading/mirroring files, bundling into third-party patches/modpacks *(patch creators interested in native integration must contact uWaazy first)*, commercial use/resale, or reverse-engineering/modifying `LiveRoundGoals.dll` and `LiveRoundGoals.lua`.
- ⚠️ **Disclaimer:** Provided **"AS IS"** without warranty. Intended strictly for offline modes (Master League, League, Cup).
