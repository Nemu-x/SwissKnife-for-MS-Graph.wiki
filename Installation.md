# Installation

Grab the latest build from the [Releases page](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/releases)
or the [download site](https://nemu-x.github.io/SwissKnife-for-MS-Graph/).

## Windows

- **Installer:** `SwissKnifeGraph-windows-amd64-installer.exe` — adds Start-menu shortcut and uninstaller (ARM64: `-arm64-installer.exe`, best-effort).
- **Portable:** `SwissKnifeGraph-windows-amd64-portable.exe` — just run it, no install.

Package managers *(pending first submission — the commands work once the packages are accepted)*:

```powershell
winget install Nemu-x.SwissKnifeGraph
# or, portable build via Scoop:
scoop bucket add nemu-x https://github.com/Nemu-x/scoop-bucket
scoop install swissknife-graph
```

The build is currently unsigned, so SmartScreen may warn on first run — choose *More info → Run anyway*.

## macOS

Download `SwissKnifeGraph-macos-arm64.dmg` (Apple Silicon) or `SwissKnifeGraph-macos-intel.dmg`, open it and drag the app to Applications.
It's not notarized yet, so if it's blocked double-click "Fix Quarantine.command" inside the DMG, or run:

```bash
xattr -dr com.apple.quarantine /Applications/SwissKnifeGraph.app
```

Homebrew *(pending first submission)*: `brew install --cask Nemu-x/tap/swissknife-graph`

## Linux

Packages: `.deb`, `.rpm`, or the portable `.tar.gz`. They need `webkit2gtk-4.1` and `gtk3` from your distro.

AppImage: self-contained since 1.1.0 — GTK, WebKitGTK and its helper processes are bundled, so it runs on any distro with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, current Fedora/Arch/openSUSE) without installing anything. `chmod +x` and run; the file is named `SwissKnifeGraph-x86_64.AppImage` / `SwissKnifeGraph-aarch64.AppImage`.

```bash
# Debian/Ubuntu
sudo apt install ./SwissKnifeGraph-linux-amd64.deb
# Fedora/RHEL
sudo dnf install ./SwissKnifeGraph-linux-amd64.rpm
```

### Arch (AUR) — recommended, auto-updates

```bash
yay -S swissknife-graph-bin
```

## Verify your download

Every release ships `SHA256SUMS.txt`, signed with [minisign](https://jedisct1.github.io/minisign/).
The public key is [`minisign.pub`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/blob/main/minisign.pub).

```bash
minisign -Vm SHA256SUMS.txt -P "$(cat minisign.pub)"
sha256sum -c SHA256SUMS.txt
```

### Signing status

Windows and macOS builds are **not yet code-signed** — the signed checksum file is the way to verify
what you downloaded. The release pipeline already contains gated steps for Azure Trusted Signing
(Windows Authenticode) and Apple Developer ID signing + notarization (macOS); they switch on
automatically once the certificates are in place. Details and progress:
[`packaging/SIGNING.md`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/blob/main/packaging/SIGNING.md).

## Updating

Use **Settings → Check for updates** inside the app — it compares your version to the latest
release and links the download. Arch users get updates through their AUR helper automatically.
