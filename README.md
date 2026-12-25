# ThinkPad Backlight Controller

Cross-platform desktop & CLI app (**Linux, Windows, macOS**) for controlling ThinkPad keyboard backlight brightness and lighting effects.

👉 **Download Latest Release:** [Releases Page](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest)

---

## Installation

### Linux (`x86_64`)
1. Download **`backlight-linux-x86_64.tar.gz`** from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest).
2. Open Terminal and run:
   ```bash
   cd ~/Downloads
   tar -xzf backlight-linux-x86_64.tar.gz
   cd backlight-linux-x86_64
   ./install.sh
   ```
3. Launch **ThinkPad Backlight Controller** from your Applications menu (or run `backlight-gui`).

> **Optional — Enable Global Shortcuts & Reactive Mode across all apps (Linux):**
> ```bash
> sudo usermod -aG input $USER
> ```
> Then log out and log back in once.

---

### Windows (`x86_64`)
1. Download **`backlight-windows-x86_64.zip`** from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest).
2. Right-click the `.zip` file → **Extract All**.
3. Open the extracted folder and right-click **`install.ps1`** → **Run with PowerShell** (or run `.\install.ps1` in PowerShell).
   - You can also run **`backlight-gui.exe`** directly without installing.
4. Launch **ThinkPad Backlight Controller** from the Start Menu.

> **Note:** Requires the Lenovo Power Management Driver on ThinkPad laptops. If Windows SmartScreen prompts *Unknown Publisher*, click **More info → Run anyway**.

---

### macOS (Apple Silicon & Intel)
1. Download the archive for your Mac from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest):
   - **Apple Silicon (M1 / M2 / M3 / M4):** `backlight-macos-aarch64.tar.gz`
   - **Intel Mac:** `backlight-macos-x86_64.tar.gz`
2. Extract the archive, then either:
   - Drag **`ThinkPad Backlight Controller.app`** into **Applications**, **or**
   - Run `./install.sh` in Terminal to install both the app and `backlight-cli`.

> **Note:** If macOS Gatekeeper blocks the first launch, right-click the app → **Open** (or allow it in **System Settings → Privacy & Security**).

---

## How to Use

### Desktop App (`backlight-gui`)
- **Brightness Level:** Click **Off**, **Low**, or **High** to set static brightness instantly.
- **Effect Mode:** Choose any of the **10 lighting effects** and fine-tune speed/timing with the sliders or preset buttons (**Slow / Normal / Fast**).
- **Dark / Light Mode:** Click the **Sun / Moon** icon in the top-right corner to switch themes.
- **Live Keyboard Preview:** Shows real-time backlight level and highlights keys pressed in **Reactive** mode.
- **Background Effects:** Effects keep running smoothly even while using other apps.

### Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt + Up` / `Alt + Down` | Increase / decrease brightness |
| `Alt + Left` / `Alt + Right` | Switch to previous / next effect |
| `Alt + Esc` | Turn backlight off |
| `Alt + S` | **Static** — Steady constant brightness |
| `Alt + B` | **Breathing** — Smooth pulse up and down |
| `Alt + K` | **Blink** — Clean on/off blink |
| `Alt + Y` | **Step Cycle** — Cycles through brightness levels |
| `Alt + H` | **Heartbeat** — Double-pulse heartbeat rhythm |
| `Alt + O` | **SOS Morse** — Classic `... --- ...` signal |
| `Alt + C` | **Candle** — Organic candle-like flicker |
| `Alt + T` | **Strobe** — Fast high-intensity flash |
| `Alt + U` | **Ramp Up** — Gradually builds to max then resets |
| `Alt + R` | **Reactive** — Lights up while typing, fades when idle |

*(When the app window is focused, `Up`/`Down`, `Left`/`Right`, and `Esc` also work directly without holding `Alt`.)*

### Command Line (`backlight-cli`)
```bash
# Check detected hardware & current brightness
backlight-cli info

# Set static brightness (0 = Off, 1 = Low, 2 = High)
backlight-cli set 2

# Run an effect from terminal
backlight-cli effect breathing --period-ms 2000
backlight-cli effect reactive --timeout-ms 2000 --fade-ms 600
```

---

## Uninstall

**Linux:**
```bash
rm -f ~/.local/bin/backlight-gui ~/.local/bin/backlight-cli \
      ~/.local/share/applications/thinkpad-backlight.desktop \
      ~/.local/share/icons/hicolor/scalable/apps/thinkpad-backlight.svg
```

**Windows (PowerShell):**
```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\ThinkPadBacklight"
Remove-Item -Force "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\ThinkPad Backlight Controller.lnk"
```

**macOS:**
```bash
rm -rf ~/Applications/"ThinkPad Backlight Controller.app" ~/.local/bin/backlight-gui ~/.local/bin/backlight-cli
```

---

## Security & Verification
- **100% Offline:** No network requests, no telemetry, and no keystroke logging.
- **Official OS APIs Only:** Uses `UPower` / `sysfs` (Linux), `WMI` (Windows), and `IOKit` (macOS).
- **Checksum Verification:** Every release includes `SHA256SUMS.txt`:
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```

## Author
Created by **khafidzdev** ([github.com/khafidzdev](https://github.com/khafidzdev)).
