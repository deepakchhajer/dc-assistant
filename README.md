<p align="center"><img src="docs/icon.png" width="96" alt="DC Assistant icon"></p>
<h1 align="center">DC Assistant: Android file manager and private vault</h1>
<p align="center"><b>Every file in its place.</b><br>A free Android file manager that sorts, finds and locks the files on your phone.<br>Built by <a href="https://deepakchhajer.github.io/deepak-portfolio/"><b>Deepak Chhajer</b></a>.</p>

<p align="center">
  <a href="https://github.com/deepakchhajer/dc-assistant/raw/main/DC-Assistant.apk"><b>Download for Android</b></a> ·
  <a href="https://deepakchhajer.github.io/dc-assistant/">Home page</a> ·
  <a href="https://deepakchhajer.github.io/dc-assistant/privacy.html">Privacy</a> ·
  <a href="CHANGELOG.md">What's new</a>
</p>

[![A tour of DC Assistant: storage, sorting 148 files, the library, the private vault, sending to a laptop, and four other looks](docs/screenshots/tour.webp)](https://deepakchhajer.github.io/dc-assistant/)

Downloads, bills, tickets, notes and WhatsApp files pile up until nothing is easy to find. DC Assistant puts loose files into folders, shows you the plan before anything moves, and can undo it. It has no ads, no account, no tracking and no server.

## What it does

- **Sorts files** into folders you already have, and asks what to name new ones.
- **Shows you first.** You see the whole plan before a file moves, and can undo every move.
- **Finds files** by name, or by the words inside PDFs, Word, Excel and text files.
- **Frees up space.** It finds duplicates, large files and old downloads. What you remove waits in a bin for 30 days.
- **Locks private files** in a vault encrypted with AES-256, opened by your PIN or fingerprint.
- **Makes PDFs.** Scan pages, sign them, or shrink a file under 200 KB for a form.
- **Reads text from photos** in English, Hindi and Gujarati, on the phone itself.
- **Sends files to a laptop** over your own Wi-Fi, with nothing to install on the laptop.
- **Spots disguised files,** such as an app pretending to be a wedding card, challan or bill.

## Screenshots

These use sample files.

| Check the plan before files move | See every file by type |
|---|---|
| ![Plan to move 148 files into 5 folders](docs/screenshots/organise.webp) | ![Library showing study notes, bills, tickets and certificates](docs/screenshots/library.webp) |
| **Lock private files** | **Send files to a laptop** |
| ![Private vault with three files](docs/screenshots/vault.webp) | ![Address and code to open on a laptop](docs/screenshots/laptop.webp) |

### Five looks

<p align="center">
  <img src="docs/screenshots/look-folders.webp" width="19%" alt="Folders look">
  <img src="docs/screenshots/look-notebook.webp" width="19%" alt="School notebook look">
  <img src="docs/screenshots/look-keypad.webp" width="19%" alt="Old keypad phone look">
  <img src="docs/screenshots/look-truck.webp" width="19%" alt="Truck art look">
  <img src="docs/screenshots/look-simple.webp" width="19%" alt="Big and simple look">
</p>

## Install

1. On your phone, download [`DC-Assistant.apk`](https://github.com/deepakchhajer/dc-assistant/raw/main/DC-Assistant.apk) and open it. It needs Android 8 or newer.
2. Android may ask you to allow installs from your browser.
3. Open DC Assistant and turn on **Allow access to manage all files**.

It isn't on the Play Store, so Play Protect may ask you to confirm. The SHA-256 of version 4.0 is `67073eed95596eac65afc9f6fef158aa3063eb423e8eae7b8b56cdf3fd9031bd`.

## Permissions

| Permission | Why |
|---|---|
| All files access | To show, sort and move your files |
| Internet | Only to send files to your laptop over Wi-Fi. It is off until you start it |
| Notifications | To show notices from the app |

## Good to know

- The vault PIN can't be reset, and removing the app deletes everything in the vault. Take your files out first.
- Files sent to a laptop aren't encrypted on the way, so use Wi-Fi you trust.
- The disguised-file check isn't an antivirus.
- This repository holds the app to install and its home page, not the app's source code.

## Help

[Open an issue](https://github.com/deepakchhajer/dc-assistant/issues). Issues are public, so leave out private details.

## Credits

Built by **Deepak Chhajer**. It uses PDF.js, pdf-lib, Tesseract and open fonts. See [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).
