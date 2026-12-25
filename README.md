# ThinkPad Backlight Controller

Official release downloads for **ThinkPad Backlight Controller** (Linux, Windows, macOS).

👉 **Download Latest Release:** [Releases Page](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest)

---

## Installation Guide

### Linux (`x86_64`)
1. Download **`backlight-linux-x86_64.tar.gz`** from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest).
2. Open Terminal and run:
   ```bash
   cd ~/Downloads
   tar -xzf backlight-linux-x86_64.tar.gz
   cd backlight-linux-x86_64
   ./install.sh
   ```
3. Open **ThinkPad Backlight Controller** from your Applications menu (or run `backlight-gui`).

> **Optional (Global Shortcuts & Reactive Mode across all apps):**
> ```bash
> sudo usermod -aG input $USER
> ```
> Then log out and log back in once.

---

### Windows (`x86_64`)
1. Download **`backlight-windows-x86_64.zip`** from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest).
2. Right-click the `.zip` file → **Extract All**.
3. Open the extracted folder, right-click **`install.ps1`** → **Run with PowerShell** (or run `.\install.ps1` in PowerShell).
   - You can also double-click **`backlight-gui.exe`** directly without installing.
4. Launch **ThinkPad Backlight Controller** from the Start Menu.

> **Note:** Requires Lenovo Power Management Driver installed on ThinkPad laptops. If Windows SmartScreen prompts *Unknown Publisher*, click **More info → Run anyway**.

---

### macOS (Apple Silicon & Intel)
1. Download the file for your Mac from the [Latest Release](https://github.com/khafidzdev/Keyboard-Backlight-Thinkpad-Releases/releases/latest):
   - **Apple Silicon (M1 / M2 / M3 / M4):** `backlight-macos-aarch64.tar.gz`
   - **Intel Mac:** `backlight-macos-x86_64.tar.gz`
2. Extract the archive, then either:
   - Drag **`ThinkPad Backlight Controller.app`** into your **Applications** folder, **or**
   - Run `./install.sh` in Terminal to install both the app bundle and CLI.

> **Note:** On first launch, if macOS Gatekeeper blocks the app, right-click the app → **Open** (or allow it in **System Settings → Privacy & Security**).

---

## Verify Download Integrity
Every release includes `SHA256SUMS.txt` so you can verify file integrity before installing:
```bash
sha256sum -c SHA256SUMS.txt
```

## Author
Created by **khafidzdev** ([github.com/khafidzdev](https://github.com/khafidzdev)).
