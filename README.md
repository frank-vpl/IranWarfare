<div align="center">

# IRAN WARFARE

**Enter the arena. Build your operator. Complete the mission.**

An offline, single-player first-person action game by **Hossein Pira** · **Fox Games**

<a href="https://github.com/frank-vpl/IranWarfare/releases/latest">
  <img src="https://img.shields.io/badge/DOWNLOAD-LATEST%20RELEASE-FFB82E?style=for-the-badge&logo=github&logoColor=101820" alt="Download the latest release">
</a>
<a href="https://github.com/frank-vpl/IranWarfare/releases/latest">
  <img src="https://img.shields.io/github/v/release/frank-vpl/IranWarfare?style=for-the-badge&label=VERSION&color=263540" alt="Latest release version">
</a>

**Windows · macOS · Linux · FreeBSD · Android · Web**

[Download](#download) · [Installation](#installation) · [Controls](#controls) · [Build from source](#build-from-source) · [Support](#support)

<a href="https://github.com/frank-vpl/IranWarfare/releases/latest">
  <img src="./main-menu.png" alt="Iran Warfare actual main menu, showing the operators, play button, shop and mission selector" width="100%">
</a>

<sub>Actual in-game main menu · 1920 × 1080 · Release 1.3.5</sub>

</div>

---

## The game

Iran Warfare is designed for quick, responsive action on desktop and mobile. Choose an operator, customize your loadout, fight through escalating waves, rescue hostages when required, and earn rewards to unlock more of the game.

| Your mission | Your progression |
| :--- | :--- |
| **Three arenas and modes** — Persepolis Survival, Sunset Ridge Blitz and Tehran, unlocked at level 15. | **Operators and equipment** — unlock characters and weapons, earn coins, and personalize your gear. |
| **Responsive combat** — aim, sprint, crouch, slide, jump, reload and use cover. | **Difficulty and records** — choose your challenge and keep separate local high scores. |
| **Dynamic encounters** — changing enemy types, vehicle encounters, airborne reinforcements and rescue objectives. | **Play without an account** — no sign-in, online matchmaking or server connection required for gameplay. |

The full **Story Campaign** is coming soon. The existing story prologue is available from the main menu.

---

## Download

**[Open the latest GitHub release →](https://github.com/frank-vpl/IranWarfare/releases/latest)**

Always use the latest release page rather than a fixed version link. Under **Assets**, choose the file that matches your operating system and CPU.

### Choose your platform

| Platform | Architecture / minimum target | Recommended package |
| :--- | :--- | :--- |
| Windows | x64 · Windows 10 / 11 | `.exe` installer |
| macOS | Apple Silicon (arm64) or Intel (x64) · macOS 12+ | Matching `.zip` app |
| Linux | x86_64 / amd64 · glibc 2.39+ | `.deb`, `.rpm` or `.AppImage` |
| FreeBSD | amd64 · built against FreeBSD 14.4 | `.pkg` or portable `.tar.gz` |
| Android | Android 7.0 (API 24) or newer | `.apk` |
| Web | Current desktop or mobile browser | Standalone `.html` |

Desktop builds use **Rust + Tauri** and a native system webview. Android uses its own native Java/WebView wrapper. The standalone web build needs no separate game engine, installer or asset directory.

> [!NOTE]
> The filenames below describe release **1.3.5**. Future releases may have different version suffixes. Use the latest release page to check which assets have been published; the optional builds and source bundles may not appear there until they are attached.

### Complete release file catalogue

#### Playable builds

| System | File | Purpose |
| :--- | :--- | :--- |
| Android | `Iran-Warfare-Android-1.3.5.apk` | Signed Android application |
| Windows | `Iran-Warfare-Windows-x64-Setup-1.3.5.exe` | Standard Windows installer |
| Windows | `Iran-Warfare-Windows-x64-Portable-1.3.5.zip` | Portable Windows build |
| macOS | `Iran-Warfare-macOS-Apple-Silicon-1.3.5.zip` | Apple Silicon app |
| macOS | `Iran-Warfare-macOS-Intel-1.3.5.zip` | Intel Mac app |
| Linux | `Iran-Warfare-Linux-amd64-1.3.5.deb` | Debian / Ubuntu package |
| Linux | `Iran-Warfare-Linux-x86_64-1.3.5.rpm` | Compatible RPM-based distributions |
| Linux | `Iran-Warfare-Linux-x86_64-1.3.5.AppImage` | Portable, single-file AppImage |
| Linux | `Iran-Warfare-Linux-x86_64-1.3.5.tar.gz` | Portable native executable archive |
| FreeBSD | `Iran-Warfare-FreeBSD-14-amd64-1.3.5.pkg` | Native FreeBSD package |
| FreeBSD | `Iran-Warfare-FreeBSD-14-amd64-1.3.5.tar.gz` | Portable native FreeBSD archive |
| Web | `Iran-Warfare-Web-1.3.5.html` | Self-contained offline browser build |

#### Developer packages

| File | Contents |
| :--- | :--- |
| `Iran-Warfare-Tauri-Source-1.3.5.zip` | Rust/Tauri desktop project, built web frontend, configuration and icons |
| `Iran-Warfare-Android-Source-1.3.5.zip` | Android Studio Java project with offline game assets |

The release's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives are repository snapshots, not the playable desktop/mobile installers or the dedicated developer bundles.

---

## Installation

Download the appropriate file from the **[latest release](https://github.com/frank-vpl/IranWarfare/releases/latest)** before following the instructions. Commands below use the 1.3.5 filenames; substitute the actual filename if a new version is available.

### Windows

**Requirements:** 64-bit Windows 10 or Windows 11, a working display/graphics driver, and the Microsoft Edge WebView2 Evergreen Runtime. Prefer a currently supported Windows release.

**Installer (recommended)**

1. Download `Iran-Warfare-Windows-x64-Setup-1.3.5.exe`.
2. Run the installer and follow its instructions.
3. Launch **Iran Warfare** from the Start menu or its shortcut.

The installer can bootstrap WebView2 if it is missing; that initial download may require internet access. You can also install the [official Microsoft WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) separately.

**Portable ZIP**

1. Extract `Iran-Warfare-Windows-x64-Portable-1.3.5.zip` into a folder.
2. Keep the executable and `WebView2Loader.dll` together.
3. Launch `Iran-Warfare.exe`.

> The Windows binaries are not Authenticode-signed. Windows may show a security prompt. Verify the download source before opening it; do not disable system security protection.

### macOS

**Requirements:** macOS 12 Monterey or newer, on either Apple Silicon or Intel. The app uses the system WKWebView.

1. Check **Apple menu → About This Mac** to identify your processor.
2. Download the matching Apple Silicon or Intel ZIP.
3. Extract the archive and move `Iran Warfare.app` to **Applications**.
4. Open the app.

The Mac builds are ad-hoc signed, not Apple-notarized. If Gatekeeper blocks an app that you have verified and trust, first try opening it, then use **System Settings → Privacy & Security → Open Anyway** if available. On older macOS versions, use the equivalent **Security & Privacy** pane. Do not disable Gatekeeper globally.

### Linux

**Requirements:** x86_64 (amd64), **glibc 2.39 or newer**, a graphical desktop session, graphics drivers, GTK3, WebKitGTK 4.1, and GStreamer for audio. Ubuntu 24.04 / Debian 13 or similarly recent distributions are appropriate targets. Older distributions with earlier glibc versions are not supported by these native builds.

#### Debian / Ubuntu — DEB

Install the local package with APT so dependency resolution is handled automatically:

```bash
sudo apt update
sudo apt install ./Iran-Warfare-Linux-amd64-1.3.5.deb
```

Open **Iran Warfare** from the desktop application menu, or run:

```bash
iran-warfare
```

#### Fedora / compatible RPM-based systems — RPM

```bash
sudo dnf install ./Iran-Warfare-Linux-x86_64-1.3.5.rpm
iran-warfare
```

This package requires a distribution with compatible `gtk3`, `webkit2gtk4.1`, GStreamer and glibc packages. RPM format alone does not guarantee compatibility with every RPM-based distribution.

#### AppImage — no installation

The AppImage includes core GTK/WebKit libraries and selected GStreamer components, so it is larger than the other native packages. You still need a sufficiently recent Linux system and working graphics/audio support.

```bash
chmod +x Iran-Warfare-Linux-x86_64-1.3.5.AppImage
./Iran-Warfare-Linux-x86_64-1.3.5.AppImage
```

If FUSE is unavailable, the AppImage runtime also supports extraction-based execution:

```bash
./Iran-Warfare-Linux-x86_64-1.3.5.AppImage --appimage-extract-and-run
```

#### Portable TAR.GZ

Install the runtime libraries first, unless they are already present.

For modern Debian/Ubuntu:

```bash
sudo apt update
sudo apt install libgtk-3-0t64 libwebkit2gtk-4.1-0 gstreamer1.0-plugins-good
```

For compatible Fedora systems:

```bash
sudo dnf install gtk3 webkit2gtk4.1 gstreamer1-plugins-good
```

Extract and launch the game as a normal user:

```bash
tar -xzf Iran-Warfare-Linux-x86_64-1.3.5.tar.gz
cd Iran-Warfare-Linux-x86_64-1.3.5
./run.sh
```

### FreeBSD

**Requirements:** FreeBSD amd64, built against **14.4-RELEASE**. A compatible 14.x desktop installation (14.4 or newer within the 14.x series), GTK3, WebKitGTK 4.1, GStreamer and an X11/Wayland graphical session are required. This is a true native FreeBSD build — Linux emulation is not needed.

Install these runtime dependencies as root (or through your preferred privilege elevation tool):

```sh
pkg install gtk3 webkit2-gtk_41 gstreamer1-plugins-good gstreamer1-plugins-mpg123
```

**Native package**

Run from the download directory as root:

```sh
pkg add ./Iran-Warfare-FreeBSD-14-amd64-1.3.5.pkg
```

Then launch the game **as a regular desktop user** from the application menu or with:

```sh
iran-warfare
```

**Portable archive**

Once the dependencies are installed, extract as a regular user:

```sh
tar -xzf Iran-Warfare-FreeBSD-14-amd64-1.3.5.tar.gz
cd Iran-Warfare-FreeBSD-14-amd64-1.3.5
./run.sh
```

> The FreeBSD native executable and both package structures have been verified. A full graphical session test on FreeBSD hardware is still pending.

### Android

**Requirements:** Android **7.0 (API 24) or later**, an up-to-date Android System WebView (or your device's active WebView provider), and landscape display support.

1. Download `Iran-Warfare-Android-1.3.5.apk` to your device.
2. Open it using the system file manager.
3. If prompted, allow **Install unknown apps** for that specific file manager/browser, then confirm the installation. You can revoke the permission afterward.
4. Launch **Iran Warfare** and rotate the phone to landscape.

The APK is already signed. To update an existing installation without losing local progress, use an APK signed with the same signing key; do not uninstall the existing app merely to update if the signatures match.

### Web

**Requirements:** a modern browser with HTML5 Canvas, JavaScript and Web Audio support — such as a current Chrome, Edge, Firefox or Safari.

1. Download `Iran-Warfare-Web-1.3.5.html`.
2. Open the downloaded file in your browser.
3. On phones/tablets, use landscape mode. On desktop, click the arena to capture the mouse when prompted.

All game resources are contained in the HTML file. An internet connection or web server is not required for local gameplay. Browser restrictions on local files, audio autoplay or local storage can vary; tap/click the game to enable sound if necessary. Local progress belongs to that browser/profile, and private browsing or clearing data may remove it.

The repository also includes a web entry point, but the standalone release HTML is the recommended offline download. **There is no native iOS or Windows ARM64 installer in this release.**

---

## Controls

| PC / desktop | Action |
| :--- | :--- |
| `W` `A` `S` `D` | Move |
| Mouse / arrow keys | Look and aim |
| Left mouse / `F` | Fire |
| Right mouse / `Q` | Toggle aim / zoom |
| `Shift` + `W` | Sprint |
| `Space` | Jump |
| `C` | Crouch |
| `Shift` + `C` / `V` | Slide |
| `R` | Reload |
| `1` / `2` | Use equipped consumables |
| `Esc` / `P` | Pause / resume |
| `F11` | Toggle fullscreen |

On mobile, use the left movement stick, swipe the right side to aim, and use the on-screen fire, zoom, reload, jump, crouch and slide buttons. Push the movement stick to its outer edge to sprint. You can fire from either side.

When a rescue objective is active, clear the enemies and approach the highlighted hostage markers. Visit the **Controls** screen in the game for the complete reference.

---

## Build from source

The dedicated source bundles are intended for developers. They do not contain the private signing keystore or its password.

### Desktop — Rust / Tauri

Install Rust **1.92+**, the appropriate native compiler/platform SDK, and the [Tauri v2 prerequisites](https://v2.tauri.app/start/prerequisites/) for your operating system.

- Windows: Microsoft C++ Build Tools, Windows SDK and WebView2.
- macOS: Xcode Command Line Tools.
- Linux: native C development toolchain, GTK3/WebKitGTK 4.1 development libraries, and the Tauri prerequisites for your distro.
- FreeBSD: native Rust, `pkgconf`, GTK3 and `webkit2-gtk_41`; build the executable directly using Cargo.

Extract the Tauri source ZIP:

```bash
cd Iran-Warfare-Tauri/src-tauri
cargo build --locked --release
```

To build a supported native desktop installer/bundle, install the Tauri CLI v2 and use the project's Tauri configuration:

```bash
cargo install tauri-cli --version "^2" --locked
cargo tauri build
```

FreeBSD packages require platform-specific packaging; Cargo builds the native executable. The portable game frontend and resources are embedded in the binary.

### Android — Java / Android Studio

Extract the Android source ZIP and open the project in Android Studio.

| Build setting | Value |
| :--- | :--- |
| Application ID | `com.foxgames.iranwarfare` |
| JDK | 17 |
| Android Gradle Plugin | 8.7.3 |
| Gradle | 8.9 |
| Minimum API | 24 |
| Compile / target SDK | 35 |

Install Android SDK 35 through SDK Manager, sync Gradle, and build a release APK. Use **Build → Generate Signed Bundle / APK → APK** with your own signing credentials, or the original release signing key if you are the authorized maintainer publishing an update.

The source archive intentionally excludes signing credentials and Gradle binaries.

---

## Support

**Created by Hossein Pira · Fox Games**

- **Email:** [h3dev.pira@gmail.com](mailto:h3dev.pira@gmail.com)
- **Telegram:** [@h3dev](https://t.me/h3dev)
- **Bug reports:** [GitHub Issues](https://github.com/frank-vpl/IranWarfare/issues)

When reporting a problem, include your game version, operating system, CPU architecture, package type and the error message or screenshot.

**Release notes:** [View releases and changelogs](https://github.com/frank-vpl/IranWarfare/releases).

**Credits:** Menu music — *Violin* by Toneloom. Radio voice, font and other asset credits are included in the source materials where applicable.

> [!NOTE]
> These builds were prepared for the indicated platforms and their native package/ELF/PE/Mach-O structures were checked as applicable. Compatibility can still depend on your system's webview, graphics and audio stack. Full graphical testing across every supported OS and hardware combination has not been completed.

---

<div align="center">

**Ready to play?**

<a href="https://github.com/frank-vpl/IranWarfare/releases/latest">
  <img src="https://img.shields.io/badge/GET%20THE%20GAME-LATEST%20RELEASE-FFB82E?style=for-the-badge&logo=github&logoColor=101820" alt="Get the game from the latest release">
</a>

</div>
