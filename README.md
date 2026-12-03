# Photo Metadata Cleaner

**Remove C2PA Content Credentials from your Lightroom exports in one click, and choose exactly which other metadata to keep.**

A free app for **Mac, Windows and Linux** by **M Media Collective**. No ads, no accounts, no tracking. Everything happens on your own computer.

![Photo Metadata Cleaner](docs/screenshot.png)

## ⬇️ Download

Pick your system. Every version is free and works the same way.

| System | Download | Requirements |
|---|---|---|
| 🍎 **Mac** | [Photo-Metadata-Cleaner-1.2-Installer.pkg](../../releases/latest/download/Photo-Metadata-Cleaner-1.2-Installer.pkg) | macOS 14 Sonoma or later, Apple silicon or Intel |
| 🪟 **Windows** | [Photo-Metadata-Cleaner-1.2-Windows-Setup.exe](../../releases/latest/download/Photo-Metadata-Cleaner-1.2-Windows-Setup.exe) | Windows 10 or 11, 64-bit |
| 🐧 **Linux (any distro)** | [Photo-Metadata-Cleaner-1.2-Linux.AppImage](../../releases/latest/download/Photo-Metadata-Cleaner-1.2-Linux.AppImage) | 64-bit, with Perl (installed on almost every distro) |
| 🐧 **Linux (Ubuntu / Debian)** | [Photo-Metadata-Cleaner-1.2-Linux.deb](../../releases/latest/download/Photo-Metadata-Cleaner-1.2-Linux.deb) | Ubuntu 22.04+, Debian 12+ |

All files are also listed on the [latest release](../../releases/latest) page with their checksums.

## What it does

- **Finds C2PA.** Every photo with Content Credentials is marked **Has C2PA** in orange.
- **Removes it in one click.** Do one photo, or every photo in the list with **Remove C2PA from All**.
- **Shows all your metadata, sorted by category.** EXIF, GPS location, XMP, IPTC, camera maker notes and more, with a short explanation of each.
- **Lets you choose what goes.** Tick single tags or whole categories (for example GPS location) and remove only those, from one photo or all of them.
- **Keeps a backup by default.** Before anything changes, the original is saved next to it as `photo_original.jpg`. An existing backup is never replaced, so it always holds the untouched file.
- **Keeps the file dates.** The original modification date stays the same, so your library sorting doesn't change.
- **Works with folders.** Drag in a folder and every photo inside is added (backups are skipped).

Supported formats: JPEG, PNG, TIFF, HEIC, DNG, WebP, AVIF, JPEG XL and other formats ExifTool can write.

## Installing

### Mac

1. Download the `.pkg` file and double-click it. The app goes into your **Applications** folder.
2. **"Apple could not verify…" message?** The app isn't signed with a paid Apple Developer certificate yet, so macOS asks you to confirm it the first time:
   1. Click **Done** (or **OK**) on the warning.
   2. Open **System Settings → Privacy & Security**.
   3. Scroll down to the message about *Photo Metadata Cleaner Installer* and click **Open Anyway**.
   4. Confirm with your password or Touch ID, then run the installer as normal.

### Windows

1. Download the `Setup.exe` file and double-click it.
2. **"Windows protected your PC" message?** The app isn't code-signed yet, so Microsoft SmartScreen asks you to confirm it: click **More info**, then **Run anyway**.
3. Follow the installer. No administrator password is needed. The app appears in the Start menu.

### Linux

- **AppImage:** make it executable, then double-click it, or run:
  ```bash
  chmod +x Photo-Metadata-Cleaner-1.2-Linux.AppImage && ./Photo-Metadata-Cleaner-1.2-Linux.AppImage
  ```
  If it complains about **FUSE** (common on Ubuntu 22.04 and newer), install it and try again: `sudo apt install libfuse2` (on Ubuntu 24.04 and newer: `sudo apt install libfuse2t64`).
- **Ubuntu / Debian:** install the `.deb`:
  ```bash
  sudo apt install ./Photo-Metadata-Cleaner-1.2-Linux.deb
  ```

### Checking a download (optional)

Compare the file's SHA-256 checksum with the one in the release notes. On Mac or Linux: `shasum -a 256 <file>`. On Windows (PowerShell): `Get-FileHash <file>`.

## How to use it

1. Open **Photo Metadata Cleaner**.
2. Drag your exported photos, or a whole folder, onto the window. You can also click **Add Photos** (or **+** on Mac), or right-click photos and choose **Open with**.
3. Click **Remove C2PA from All**. Done.

To remove other metadata, select a photo, tick what you want gone, and click **Remove Selected…**. You'll be asked whether to apply it to that photo only or to every photo in the list.

## Support the app ☕

Photo Metadata Cleaner is free and will stay free. If it saves you time, you can buy me a coffee:

**[ko-fi.com/michaelmaulucci](https://ko-fi.com/michaelmaulucci)**

Tips are optional and don't unlock anything. They help pay for updates and for code-signing on Mac and Windows.

## Contact

Questions, ideas or bug reports: message **[@michaelmacalusomaulucci](https://www.instagram.com/michaelmacalusomaulucci/)** on Instagram, or [open an issue](../../issues).

## Credits and license

- **Photo Metadata Cleaner** © 2026 M Media Collective. Free for personal use. You may share the original, unmodified installer. You may not sell it or distribute modified copies. Provided "as is", without warranty of any kind. Always keep copies of photos you can't replace.
- **ExifTool** by Phil Harvey ([exiftool.org](https://exiftool.org)) does the metadata reading and removal. It is free software, distributed under the same terms as Perl itself (the Artistic License or the GNU General Public License). It is included unchanged, with its copyright notice and full source code, inside each app's `exiftool` folder. Phil Harvey accepts donations for ExifTool on his website.

Photo Metadata Cleaner is an independent app. It is not affiliated with, endorsed by, or sponsored by Adobe, the Coalition for Content Provenance and Authenticity (C2PA), or Phil Harvey. Adobe and Lightroom are trademarks of Adobe Inc. Mac and macOS are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. Linux is a registered trademark of Linus Torvalds.
