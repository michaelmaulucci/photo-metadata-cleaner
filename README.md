# Photo Metadata Cleaner

**Remove C2PA Content Credentials from your Lightroom exports in one click, and choose exactly which other metadata to keep.**

A free Mac app by **M Media Collective**. No ads, no accounts, no tracking. Everything happens on your Mac.

![Photo Metadata Cleaner](docs/screenshot.png)

## ⬇️ Download

**[Download the latest version for Mac](../../releases/latest)**: open the release and click the `.pkg` installer under *Assets*.

Works on macOS 14 Sonoma or later, on Apple silicon and Intel Macs.

*Windows and Linux versions are on the way.*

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

1. Download the `.pkg` file from the [latest release](../../releases/latest).
2. Double-click it and follow the installer. The app goes into your **Applications** folder.

### "Apple could not verify…" message

The app isn't signed with a paid Apple Developer certificate yet, so macOS asks you to confirm it the first time:

1. Double-click the installer. When the warning appears, click **Done** (or **OK**).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about *Photo Metadata Cleaner Installer* and click **Open Anyway**.
4. Confirm with your password or Touch ID, then run the installer as normal.

You only need to do this once. If you prefer to check the file first, compare its SHA-256 checksum with the one in the release notes:

```bash
shasum -a 256 ~/Downloads/Photo-Metadata-Cleaner-*.pkg
```

## How to use it

1. Open **Photo Metadata Cleaner**.
2. Drag your exported photos, or a whole folder, onto the window. You can also click **+**, or right-click photos in Finder and choose **Open With**.
3. Click **Remove C2PA from All**. Done.

To remove other metadata, select a photo, tick what you want gone, and click **Remove Selected…**. You'll be asked whether to apply it to that photo only or to every photo in the list.

## Support the app ☕

Photo Metadata Cleaner is free and will stay free. If it saves you time, you can buy me a coffee:

**[ko-fi.com/michaelmaulucci](https://ko-fi.com/michaelmaulucci)**

Tips are optional and don't unlock anything. They help pay for updates, Apple signing, and the Windows and Linux versions.

## Contact

Questions, ideas or bug reports: message **[@michaelmacalusomaulucci](https://www.instagram.com/michaelmacalusomaulucci/)** on Instagram, or [open an issue](../../issues).

## Credits and license

- **Photo Metadata Cleaner** © 2026 M Media Collective. Free for personal use. You may share the original, unmodified installer. You may not sell it or distribute modified copies. Provided "as is", without warranty of any kind. Always keep copies of photos you can't replace.
- **ExifTool** by Phil Harvey ([exiftool.org](https://exiftool.org)) does the metadata reading and removal. It is free software, distributed under the same terms as Perl itself (the Artistic License or the GNU General Public License). It is included unchanged, with its copyright notice and full source code, inside the app (`Contents/Resources/exiftool`). Phil Harvey accepts donations for ExifTool on his website.

Photo Metadata Cleaner is an independent app. It is not affiliated with, endorsed by, or sponsored by Adobe, the Coalition for Content Provenance and Authenticity (C2PA), or Phil Harvey. Adobe and Lightroom are trademarks of Adobe Inc. Mac and macOS are trademarks of Apple Inc.
