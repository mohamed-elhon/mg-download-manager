# MG Download Manager · إم جي داونلودر

<p align="center"><img src="docs/images/logo.png" alt="MG logo" width="140"></p>

**MG Download Manager** is an MG edition of [Mister Download Manager](https://github.com/anefzaoui/misterdownloadmanager), an open source download manager for Windows, Linux and macOS by **Ahmed Nefzaoui and contributors**. This repository is a modified copy of the original's **v0.5.2** source, published under the same licence, the **GNU General Public License v3 or later** (see [LICENSE](LICENSE)).

It is not the original project and not an official build of it. All the credit for the program goes to its authors: see [ATTRIBUTION.md](ATTRIBUTION.md) and the original repository. If you want the original, get it from <https://github.com/anefzaoui/misterdownloadmanager/releases>.

## What the MG edition changes

- New name, MG gold monogram icon, Arabic (العربية) as the default interface language (the original's 86 languages are still there: Options, Language).
- Own installer identity (it has its own installer id and file names), and links, About page and installer credit the original project and author.
- Update checking points at this repository; the original's signed self-update is not available for these builds (download new versions from Releases).
- Browser extension: re-keyed with its own ID, so it is **not** the original's store listing. Install it by hand, see below.

Everything else is the original's code. The list of changes is the git history of this repository, on top of the original's history.

## Install

1. Download `MG-Download-Manager-<version>-setup.exe` from [Releases](../../releases/latest) (or the portable zip).
2. The build is **not code-signed**, so Windows SmartScreen may say "Windows protected your PC": click "More info", then "Run anyway".
3. Browser extension (catches downloads and shows the download button on videos): the installer registers the native host for Chrome, Edge, Brave and Firefox. The extension itself can't be installed silently by any program. For Chrome, Edge, Brave, Opera and Vivaldi: unzip `...-extension-chromium.zip` (or use the `extension\chromium` folder inside the install folder), open `chrome://extensions` (or `edge://extensions`), switch on Developer mode, click "Load unpacked" and choose the folder. Firefox only keeps unsigned add-ons until it restarts (about:debugging), so a permanent Firefox install needs the add-on signed by Mozilla, which this edition does not have yet.

## Build

Windows build is done by GitHub Actions (`.github/workflows/build-windows.yml`): push a tag `vX.Y.Z` matching `Cargo.toml`, or run the workflow by hand. Locally: Rust stable, Inno Setup 6, then `./tools/installer/build.ps1`.

## Licence

GPL-3.0-or-later, as the original. Anyone who gets a build of this program can get its source from this repository. Third-party assets and their licences: [ATTRIBUTION.md](ATTRIBUTION.md).

---
Maintained by Mohamed Gomaa (<https://github.com/mohamed-elhon>). The original project's README is at <https://github.com/anefzaoui/misterdownloadmanager#readme>; it is kept in this repository as `README.original.md`.
