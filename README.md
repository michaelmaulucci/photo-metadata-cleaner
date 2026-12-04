# Photo Metadata Cleaner

**For Lightroom Classic photographers: see which exports carry only edit history in their Content Credentials (C2PA) and which are AI-tagged, and remove the AI flag that small edits like Generative Remove add to real photos.**

A free app for **Mac, Windows and Linux** by **M Media Collective**. No ads, no accounts, no tracking. Your photos never leave your computer.

> **Not an AI-content remover.** Content Credentials are a good thing, and this app isn't meant to hide AI-generated images. It only works on Content Credentials written by **Adobe Lightroom Classic**, and it refuses everything else. [What it won't do ↓](#what-it-wont-do)

![Photo Metadata Cleaner](docs/screenshot.png)

## ⬇️ Download

Pick your system. Every version is free and works the same way.

| System | Download | Requirements |
|---|---|---|
| 🍎 **Mac** | [Photo-Metadata-Cleaner-1.3-Installer.pkg](../../releases/latest/download/Photo-Metadata-Cleaner-1.3-Installer.pkg) | macOS 14 Sonoma or later, Apple silicon or Intel |
| 🪟 **Windows** | [Photo-Metadata-Cleaner-1.3-Windows-Setup.exe](../../releases/latest/download/Photo-Metadata-Cleaner-1.3-Windows-Setup.exe) | Windows 10 or 11, 64-bit |
| 🐧 **Linux (any distro)** | [Photo-Metadata-Cleaner-1.3-Linux.AppImage](../../releases/latest/download/Photo-Metadata-Cleaner-1.3-Linux.AppImage) | 64-bit, with Perl (installed on almost every distro) |
| 🐧 **Linux (Ubuntu / Debian)** | [Photo-Metadata-Cleaner-1.3-Linux.deb](../../releases/latest/download/Photo-Metadata-Cleaner-1.3-Linux.deb) | Ubuntu 22.04+, Debian 12+ |

All files are also listed on the [latest release](../../releases/latest) page with their checksums.

## Why it exists

Lightroom Classic can add **Content Credentials (C2PA)** to your exports: a signed record of how the photo was edited. That's useful. But when you use a generative tool for something small, like **Generative Remove** to take out a sign or a stray person, the credentials mark the whole photo as AI, and social networks may label your real photograph **"AI info"** or **"Made with AI"**.

Photo Metadata Cleaner shows you exactly what each photo's credentials say, so you can decide.

## What it does

Every photo gets a clear label:

| Label | What it means | What the app does |
|---|---|---|
| ✓ **No C2PA** | No Content Credentials | Nothing to do |
| 🔵 **C2PA · Edit history** | Lightroom Classic recorded normal edits (exposure, crop, masking, Denoise, healing). No AI. | Can be removed if you want, or kept |
| 🟠 **C2PA · AI-tagged (removal)** | Generative AI was used to **remove** something (Lightroom's Generative Remove) | Removed when you choose, no questions |
| 🔴 **C2PA · AI-tagged (added content)** | The credentials say AI content was **added** to the photo | Asks first: **Approve Removal** or **Decline** |
| 🔒 **C2PA · Not supported** | Made by another app, fully AI-generated, stored online only, or unreadable | **Never removed** |

- **Remove AI-Tagged C2PA** cleans only the AI-tagged photos and leaves edit-history credentials in place.
- **Remove C2PA from Selected** cleans the photos you tick (use **Select: All · AI-tagged · History only · None**).
- **Shows all your other metadata, sorted by category.** EXIF, GPS location, XMP, IPTC, camera maker notes and more. Tick single tags or whole categories (for example GPS location) and remove only those.
- **Keeps a backup by default.** Before anything changes, the original is saved next to it as `photo_original.jpg`. An existing backup is never replaced.
- **Keeps the file dates**, so your library sorting doesn't change.
- **Works with folders.** Drag in a folder and every photo inside is added (backups are skipped).
- **Optional update check.** The app can check GitHub for new versions and install them for you. It asks first, and you can turn it off.

## What it won't do

- **It won't remove Content Credentials from other apps:** Photoshop, the cloud version of Lightroom, ChatGPT, Gemini, Firefly or anything else. Only **Lightroom Classic** is supported.
- **It won't remove them from fully AI-generated images**, whatever made them.
- **It asks before removing credentials that say AI content was added** (for example Generative Fill or Generative Expand). Approve only when the addition is minor, such as extending the edges to change the crop.
- **It can't remove invisible watermarks** in the pixels, or the copy of the credentials **Adobe keeps online** for some edits. It cleans the file on your computer, nothing else.
- **It isn't a way to pass off AI images as real photos.** You're responsible for following the rules of the sites where you post, and any laws about disclosing AI.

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
  chmod +x Photo-Metadata-Cleaner-1.3-Linux.AppImage && ./Photo-Metadata-Cleaner-1.3-Linux.AppImage
  ```
  If it complains about **FUSE** (common on Ubuntu 22.04 and newer), install it and try again: `sudo apt install libfuse2` (on Ubuntu 24.04 and newer: `sudo apt install libfuse2t64`).
- **Ubuntu / Debian:** install the `.deb`:
  ```bash
  sudo apt install ./Photo-Metadata-Cleaner-1.3-Linux.deb
  ```

### Checking a download (optional)

Compare the file's SHA-256 checksum with the one in the release notes. On Mac or Linux: `shasum -a 256 <file>`. On Windows (PowerShell): `Get-FileHash <file>`.

## How to use it

1. Open **Photo Metadata Cleaner**.
2. Drag your Lightroom Classic exports, or a whole folder, onto the window. You can also click **Add Photos** (or **+** on Mac), or right-click photos and choose **Open with**.
3. Check the labels. Click a photo to see exactly what its credentials record.
4. Click **Remove AI-Tagged C2PA** to clean only the AI-tagged photos, or tick photos and click **Remove C2PA from Selected**.

To remove other metadata, select a photo, tick what you want gone, and click **Remove Selected…**. You'll be asked whether to apply it to that photo only or to every photo in the list. Content Credentials can only be removed with the C2PA buttons, so the rules above always apply.

## Updates

On first launch the app asks whether to check for updates automatically. When a new version is out it shows what's new and offers **Download & Install**: it downloads the right installer for your system from this page, checks its SHA-256 fingerprint, and starts it. On Linux, the AppImage updates itself; if you installed the `.deb`, download the new `.deb` from the release page. You can also choose **Check for Updates** at any time (Mac: app menu; Windows/Linux: the ⓘ button).

## Support the app ☕

Photo Metadata Cleaner is free and will stay free. If it saves you time, you can buy me a coffee:

**[ko-fi.com/michaelmaulucci](https://ko-fi.com/michaelmaulucci)**

Tips are optional and don't unlock anything. They help pay for updates and for code-signing on Mac and Windows.

## Contact

Questions, ideas or bug reports: message **[@michaelmacalusomaulucci](https://www.instagram.com/michaelmacalusomaulucci/)** on Instagram, or [open an issue](../../issues).

## Credits and license

- **Photo Metadata Cleaner** © 2026 M Media Collective. Free for personal use. You may share the original, unmodified installer. You may not sell it or distribute modified copies. Provided "as is", without warranty of any kind. Always keep copies of photos you can't replace.
- **ExifTool** by Phil Harvey ([exiftool.org](https://exiftool.org)) does the metadata reading and removal. It is free software, distributed under the same terms as Perl itself (the Artistic License or the GNU General Public License). It is included unchanged, with its copyright notice and full source code, inside each app's `exiftool` folder. Phil Harvey accepts donations for ExifTool on his website.

Photo Metadata Cleaner is an independent app. It is not affiliated with, endorsed by, or sponsored by Adobe, the Coalition for Content Provenance and Authenticity (C2PA), or Phil Harvey. Adobe, Lightroom and Photoshop are trademarks of Adobe Inc. Mac and macOS are trademarks of Apple Inc. Windows is a trademark of Microsoft Corporation. Linux is a registered trademark of Linus Torvalds.
