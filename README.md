# Only Weather — Native Taskbar Weather (Windhawk Mod)

Built to strip away Microsoft's bloated Widgets board, MSN news feed, and WebView2 clutter — replacing it with the clean, lightweight, 100% native Windows 11 taskbar weather it should have been from the start.

No Windows Widgets (`Widgets.exe`), no Edge/WebView2, no clickbait news — **only weather**.

## Preview
| Dark Mode (Acrylic) | Light Mode (Acrylic) |
| :---: | :---: |
| ![Only Weather Dark Mode](preview-dark.png) | ![Only Weather Light Mode](preview-light.png) |

## Features
- **100% Native Windows 11 UI (WinUI / XAML)**:
  - Injected directly into `Taskbar.TaskbarFrame > RootGrid` inside `explorer.exe`.
  - Uses Windows `ThemeResource` brushes, `Segoe UI Variable` typography, automatic Light/Dark mode, and crisp Fluent vector weather icons.
- **Fluent Design Weather Flyout**:
  - Click the taskbar weather button to slide in a native WinUI `Flyout` from the left edge of the screen (matching Windows 11 Widgets' slide-in animation and exact `12px` taskbar margin) with Acrylic translucency, rounded corners, and light-dismiss.
  - Shows current temperature, feels-like, today's high/low, humidity, wind speed + direction, rain chance, 6-hour forecast, and 5-day forecast, plus a manual refresh button.
- **Zero WebView / Zero API Key / Privacy-First**:
  - Fetches lightweight JSON in the background via native `WinHTTP` from [Open-Meteo](https://open-meteo.com/) with coordinates rounded to 3 decimals.
- **Rock-Solid Live Settings Reload & Multi-Monitor**:
  - Changing settings updates every taskbar safely on the UI dispatcher and auto-reattaches if the taskbar rebuilds — no disappearing button or disable/re-enable needed.
- **Customizable in Windhawk Settings**:
  - **Location source**: `Windows Location (Auto)` via Windows Location Services (requires *"Let desktop apps access your location"* enabled — includes a 1-click button to open Windows Location Settings if disabled) or `Manual` (type a city name or `"lat, lon"` in one field)
  - Celsius (`°C`) / Fahrenheit (`°F`)
  - **Taskbar position**: `Auto (Follow Windows)` (Left when taskbar is centered, automatically Right next to System Tray when taskbar is left-aligned so it never covers Start), `Left`, or `Right`
  - Two-line native style or compact single-line temperature
  - Option to auto-hide the built-in Windows Widgets button
  - **Flyout theme**: `System default (Auto)`, `Dark`, or `Light` — and automatically respects Windows' **Transparency effects** setting (Acrylic when ON, solid matte Windows 11 surface when OFF)
  - **18 Languages**: `Auto (Follow Windows / Default EN)` or pick manually (A–Z) — **Chinese Simplified, Chinese Traditional, Dutch, English, French, German, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Thai, Turkish, Ukrainian, Vietnamese**
  - **Custom font family & size**: Leave empty for native Windows 11 font (`Segoe UI Variable`), or enter any installed font name + base taskbar font size

## How to Install & Test in Windhawk
1. Open **Windhawk**.
2. Click **Create a new mod** (top-right).
3. Replace the template code with the entire contents of `only-weather.wh.cpp`.
4. Click **Compile mod** (Ctrl+B), then **Exit editing mode**.
5. Open the mod's **Settings** tab to set your city, language, and taskbar position.

## Notes
- Targets **Windows 11** (`explorer.exe` / `Taskbar.View.dll`).
- First load may take a few seconds while Windhawk downloads symbols for `Taskbar.View.dll`.

## Acknowledgements
Inspired by **Taskbar Weather** by **DavidHiFi** and **Skyglass — Live Weather Taskbar** by **EvZem**. Special thanks to both creators for the great ideas and inspiration!
