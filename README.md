<p align="center"><img src="docs/header.svg" width="100%" alt="DC Assistant, an Android file manager and organiser"></p>

# DC Assistant: Android file manager, organiser and private vault

DC Assistant sorts, finds and looks after the files on your Android phone. It has **no ads, no account, no tracking and no server**.

**[Download DC-Assistant.apk](https://github.com/deepakchhajer/dc-assistant/raw/main/DC-Assistant.apk)** (version 4.0, 8 MB, Android 8.0 or newer)

## Screenshots

<p align="center">
  <img src="docs/screens/home.png" width="31%" alt="DC Assistant screenshot. Home: storage at a glance">
  <img src="docs/screens/organise.png" width="31%" alt="DC Assistant screenshot. Organise: see the plan first">
  <img src="docs/screens/library.png" width="31%" alt="DC Assistant screenshot. Library: files by type">
</p>

<p align="center">
  <img src="docs/screens/vault.png" width="31%" alt="DC Assistant screenshot. Private vault">
  <img src="docs/screens/laptop.png" width="31%" alt="DC Assistant screenshot. Send to laptop">
  <img src="docs/screens/looks.png" width="31%" alt="DC Assistant screenshot. Five looks">
</p>

<sub>Shown with sample files.</sub>

## What it does

- **Sorts files** into folders you already have, asks what to name new ones, and can undo every move
- **Finds files** by name, or by the words inside PDFs, Word, Excel and text files
- **Cleans up** duplicates, large files, old downloads and WhatsApp leftovers. What you remove goes to a bin for 30 days
- **Locks private files** in a vault encrypted with AES-256
- **Makes and edits PDFs**: scan pages, sign them, or shrink a file under 200 KB for a form
- **Reads text from photos** in English, Hindi and Gujarati, on the phone itself
- **Sends files to a laptop** over your own Wi-Fi, with nothing to install on the laptop
- **Changes its look**: folders, school notebook, keypad phone, truck art, or big and simple
- **Warns about disguised files**, such as an app pretending to be a wedding card, challan or bill

## Install

1. Open this page on your phone and download `DC-Assistant.apk`.
2. Open the file. Android will ask you to allow installs from your browser.
3. Open DC Assistant and turn on **Allow access to manage all files**.

It isn't on the Play Store, so Play Protect may ask you to confirm. To check your download, its SHA-256 is:

```
67073eed95596eac65afc9f6fef158aa3063eb423e8eae7b8b56cdf3fd9031bd
```

## Permissions

| Permission | Why |
| :-- | :-- |
| All files access | To show, sort and move your files |
| Internet | Only for sending files to your laptop over Wi-Fi. It is off until you start it |
| Notifications | To show notices from the app |

## Good to know

- The vault PIN can't be reset, and removing the app deletes everything in the vault. Take your files out first.
- The disguised-file check isn't an antivirus.

See [PRIVACY.md](PRIVACY.md) for what the app can see, and [CHANGELOG.md](CHANGELOG.md) for what is new.

## Credits

Built by **[Deepak Chhajer](https://github.com/deepakchhajer)**. It uses PDF.js, pdf-lib, Tesseract and open fonts. See [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).
