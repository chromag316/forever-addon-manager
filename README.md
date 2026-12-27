# Forged Forever AddOn Manager

A small, fast addon manager for **WoW Forever** for macOS, Windows and Linux,
built on the official CurseForge API. About 6 MB instead of the 643 MB CurseForge app.

<img alt="Forged Forever AddOn Manager showing installed CurseForge and Git addons, with one update available" src="docs/images/screenshot-dark.png" width="900">

## Features
- **Finds your addons**: fingerprints each folder in `Interface/AddOns` the same way CurseForge
  does, so addons installed with the CurseForge app are recognised.
- **Get Addons** from three sources:
  - **CurseForge**: popular and recently updated WoW Forever addons, filter as you type, or enter
    a Project ID.
  - **Git**: paste a URL (`https://github.com/user/addon` or `user/addon`). Installs the latest
    GitHub release if there is one, otherwise the default branch; add `/tree/<branch>` to follow
    a branch. Needs `git` installed.
  - **From file**: install a downloaded zip, or copy a local addon folder (or a folder of addons)
    into AddOns. Zips CurseForge recognises are tracked as CurseForge addons with update checks.
- **Automatic updates** on start and every 4 hours (can be turned off), with a release / beta /
  alpha channel and per-addon "Turn Updates Off".
- **Tells you when a new version of the app is out**, with a link to the download (can be turned
  off).
- **Required dependencies** are installed too.
- **Website-only addons** are marked "CurseForge only". Their **Download** button opens the right
  file on CurseForge; drop the zip on the window (or install it on the **From file** tab) and
  it's then tracked for updates. See [the FAQ](#why-cant-some-addons-be-installed-directly).
- Folders the app didn't install and can't identify are listed but never touched.

<img alt="The Get Addons tab: popular WoW Forever addons from CurseForge with Install and Download buttons" src="docs/images/screenshot-get-addons-dark.png" width="900">

## Download (v1.3.0)
| System | Download |
|---|---|
| macOS 11+ (Intel and Apple Silicon) | [Forged-Forever-AddOn-Manager-1.3.0-macOS.dmg](https://github.com/chromag316/forever-addon-manager/releases/download/v1.3.0/Forged-Forever-AddOn-Manager-1.3.0-macOS.dmg) |
| Windows 10/11 | [Forged-Forever-AddOn-Manager-1.3.0-Windows-x64-setup.exe](https://github.com/chromag316/forever-addon-manager/releases/download/v1.3.0/Forged-Forever-AddOn-Manager-1.3.0-Windows-x64-setup.exe) |
| Debian / Ubuntu | [Forged-Forever-AddOn-Manager-1.3.0-Linux-amd64.deb](https://github.com/chromag316/forever-addon-manager/releases/download/v1.3.0/Forged-Forever-AddOn-Manager-1.3.0-Linux-amd64.deb) |
| Fedora / openSUSE | [Forged-Forever-AddOn-Manager-1.3.0-Linux-x86_64.rpm](https://github.com/chromag316/forever-addon-manager/releases/download/v1.3.0/Forged-Forever-AddOn-Manager-1.3.0-Linux-x86_64.rpm) |
| Arch Linux | Build the package from [packaging/aur](packaging/aur) (see below) |

Release notes and all files: [v1.3.0](https://github.com/chromag316/forever-addon-manager/releases/tag/v1.3.0).
Newer versions, if any, are on the [latest release](https://github.com/chromag316/forever-addon-manager/releases/latest) page.

**What's new**
- **1.3.0:** the app now sends your API key when it downloads addons from CurseForge, which
  CurseForge requires since July 2026. The key only goes to CurseForge's own servers.
- **1.2.0:** the app has a new name. Forever AddOn Manager is now **Forged Forever AddOn Manager**,
  to match the Forged Forever addons. Your settings, API key and tracked addons carry over. On
  Windows and macOS the new app installs next to the old one, so remove the old one afterwards.
- **1.1.3:** the loading spinner in the CurseForge search field no longer starts over each time a
  batch of addons has loaded.
- **1.1.2:** searching CurseForge shows that addons are still being loaded:
  - a spinner in the search field while addons load or a Project ID is looked up (the clear ×
    button is gone to make room for it);
  - "Loading…" below the list;
  - newly found matches appear at the top of the list.

  Also fixed: typing a new Project ID while an earlier one was still being looked up could show the
  earlier addon.

### First start
- **macOS:** open the .dmg and drag the app to Applications. It isn't notarized by Apple, so the
  first time right-click it and choose **Open**.
- **Windows:** run the installer. If SmartScreen shows "Windows protected your PC" (it can for
  new releases until enough people have downloaded them), choose **More info → Run anyway**.
- **Debian / Ubuntu:** `sudo apt install ./Forged-Forever-AddOn-Manager-1.3.0-Linux-amd64.deb`
- **Fedora / openSUSE:** `sudo dnf install ./Forged-Forever-AddOn-Manager-1.3.0-Linux-x86_64.rpm`
  (openSUSE: `sudo zypper install …`)
- **Arch Linux:** the package isn't on the AUR yet. Build and install it from this repository:
  ```bash
  git clone https://github.com/chromag316/forever-addon-manager.git
  cd forever-addon-manager/packaging/aur
  makepkg -si
  ```
  This downloads the release's .deb, checks its checksum, and installs the app with pacman,
  including its dependency `webkit2gtk-4.1`.

Then open **Settings**, paste your free CurseForge API key from
[console.curseforge.com](https://console.curseforge.com) and click **Save Key**. Check that the
AddOns folder points at your WoW Forever installation; your addons are found automatically.

## FAQ

### Why can't some addons be installed directly?

On CurseForge, each addon's author decides whether other apps may download their files through
the CurseForge API. When an author turns this off, CurseForge gives apps no download link, so
Forged Forever AddOn Manager can't install or update that addon for you. Popular examples include
Details!, DBM, Auctionator and Bagnon. The CurseForge website itself still offers the download.

These addons show a **CurseForge only** label and a **Download** button. Click it, let the zip
download in your browser, then drag the zip onto the app window or install it on the
**Get Addons → From file** tab.
The app recognises the addon and lets you know when a new version is out.

### Why does a Git addon's update say "new commit"?

Addons installed from a Git repository without GitHub releases are updated by commit. The app
shows the new `## Version` from the addon's `.toc` file when it can read it, and the short
commit ID when the version number hasn't changed.

## Where things are stored
App data (`state.json` and the API key file, readable only by you):
- macOS: `~/Library/Application Support/ForeverAddons`
- Windows: `%APPDATA%\ForeverAddons`
- Linux: `~/.local/share/ForeverAddons`

## Code signing policy
Releases up to and including 1.3.0 aren't signed yet, so Windows may show a SmartScreen warning.
Signing is prepared in the release workflow, and this policy applies once it's switched on.

Free code signing for the Windows installer is provided by [SignPath.io](https://about.signpath.io),
certificate by [SignPath Foundation](https://signpath.org).

- Committers and reviewers: [chromag316](https://github.com/chromag316)
- Approvers: [chromag316](https://github.com/chromag316)

Only installers built by this repository's [GitHub Actions workflow](.github/workflows/build.yml)
from a release tag are signed.

**Privacy:** this program doesn't send any information to other networked systems unless you ask
it to. It contacts the CurseForge API (with your own API key) and GitHub or the Git host you
enter, to search for, install and update addons, including the automatic update check, which you
can turn off in Settings. It also checks this app's GitHub releases page for a newer version of
Forged Forever AddOn Manager (nothing is sent except a standard web request); you can turn that off in
Settings too.

Building from source or contributing: see [docs/development.md](docs/development.md).

Licensed under the [MIT License](LICENSE).

Not affiliated with Blizzard Entertainment or CurseForge/Overwolf.
The Git logo is by [Jason Long](https://git-scm.com/downloads/logos), licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
