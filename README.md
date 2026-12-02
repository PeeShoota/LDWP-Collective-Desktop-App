# LDWP Collective Desktop App

The official desktop application for the **LDWP Collective** project.

A simple desktop wrapper around [ldwp.org](https://ldwp.org), available for:

- **Windows**: a **WebView2**-based app created in Visual Studio LTSC 18.11 (source in [`LDWP Collective Desktop App/`](LDWP%20Collective%20Desktop%20App/))
- **Linux**: a **Rust + GTK 4 + WebKitGTK** app distributed as a Flatpak (source in [`linux/`](linux/))

## Windows

- **Please note that the standard *win32* release has been discontinued due to my switch back to Linux on the desktop, and all development is now focused on the Linux version (Flatpak) that is maintained by XiaoLing. Feel free to fork either, but the windows release should keep working for a relatively good amount of time given it's WebView2.**

### Installation

#### Version 1.0.2 and newer
1. Download the latest `LDWP-Collective-Desktop-App-Setup.exe`
2. Run the installer and follow the steps

#### Older versions (Pre 1.0.2)
1. Download the release zip
2. Extract the zip anywhere and put the folder somewhere safe
3. Run `LDWP Collective Desktop App.exe`

### Prerequisites

- **Windows 10** or **Windows 11**
- **.NET 10** (`net10.0-windows`)
- **Microsoft.Web.WebView2** (version 1.0.3650.58 or compatible)

## Linux

The Linux version is a native re-implementation in Rust using GTK 4 and WebKitGTK. It was built and tested on **Fedora 45 (KDE Plasma) by XiaoLing** and tested independently on **Solus 4.9 by Solutary** and should work on any distribution with Flatpak.

### Installation

1. Download `LDWP-Collective-Desktop-App-x86_64.flatpak` and `SHA256SUMS` from the latest release
2. (Optional) Verify the download:
   ```sh
   sha256sum -c SHA256SUMS
   ```
3. Make sure Flathub is set up (the app uses the GNOME 51 runtime from Flathub):
   ```sh
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```
4. Install the bundle:
   ```sh
   flatpak install --user LDWP-Collective-Desktop-App-x86_64.flatpak
   ```

To uninstall: `flatpak uninstall --user org.ldwp.CollectiveDesktop`

### Usage

Launch **LDWP Collective** from your application menu, or run:

```sh
flatpak run org.ldwp.CollectiveDesktop
```

- Your sign-in, cookies and site data are kept between sessions (stored in `~/.var/app/org.ldwp.CollectiveDesktop/`).
- Downloads are saved to your `~/Downloads` folder. A bar at the bottom of the window shows progress, with **Open** and **Show in Folder** buttons when a download finishes.
- Links to LDWP pages that would open a new window stay in the app. Links to other websites open in your default browser.
- Keyboard shortcuts:

  | Shortcut | Action |
  | --- | --- |
  | `F5` / `Ctrl+R` | Reload |
  | `Ctrl+F5` / `Ctrl+Shift+R` | Reload, bypassing the cache |
  | `Alt+Left` / `Alt+Right` | Back / Forward |
  | `Alt+Home` | Go to the LDWP home page |
  | `Ctrl++` / `Ctrl+-` / `Ctrl+0` | Zoom in / out / reset |
  | `F11` | Toggle fullscreen |
  | `F12` / `Ctrl+Shift+I` | Web inspector |

### Building from source

Requirements: `flatpak` and `python3`. Everything else is installed as user Flatpaks, so you don't need root.

```sh
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub org.flatpak.Builder
cd linux
./build-flatpak.sh
```

The script installs the GNOME 51 SDK and the Rust extension if they're missing, builds the app, and writes these files to `linux/dist/`:

- `LDWP-Collective-Desktop-App-x86_64.flatpak`: the installable bundle
- `SHA256SUMS`: its checksum

If you change dependencies, the script regenerates `cargo-sources.json` from `Cargo.lock` with `build-aux/flatpak-cargo-generator.py`, because Flatpak builds run offline.

To build without Flatpak, you need the GTK 4 and WebKitGTK 6.0 development packages (on Fedora: `sudo dnf install gtk4-devel webkitgtk6.0-devel`). Then run `cargo run --release` inside `linux/`.

### Differences from the Windows version

- **WebView2 runtime installer:** not needed. WebKitGTK comes with the Flatpak runtime, so the Linux version has no auto-install step.
- **Download UI:** WebView2 has a built-in download flyout and WebKitGTK does not, so the Linux app has its own download bar.
- **New-window links to other websites** open in your default browser instead of a popup window.

## Screenshots (Linux)

Homepage view:
<img width="1920" height="1080" alt="LDWP 1" src="https://github.com/user-attachments/assets/8e1b87e2-3255-4acd-9132-6dce21a12f97" />


What downloading a package looks like:
<img width="1920" height="1080" alt="LDWP 2" src="https://github.com/user-attachments/assets/86510bac-b11b-4b45-b093-8b4853ac5431" />


## Contributors

- **XiaoLing6028**: created the Linux version (Rust / GTK 4 / WebKitGTK Flatpak)
- **Solutary (Original Creator)**: created the Windows version (C++ / WinForm / WebView2) used as a base for forks/re-implementations on other platforms
