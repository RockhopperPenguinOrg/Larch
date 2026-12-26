# Larch

Larch turns your lecture slides and scripts into an interactive concept graph: see how
everything connects, look up any concept with a summary and links to its exact sources,
and practise with flashcards in Learn mode.

Larch follows a bring-your-own-key approach: you use your own API key or account and
choose from several providers and models. We recommend DeepSeek, because it is tested
the most, or Claude Haiku as an alternative. We advise against more expensive models
such as Claude Opus and GPT Astra because of their high costs.

## Download

The buttons always lead to the newest version.

[<img src="buttons/windows.png" width="280" alt="Download Larch for Windows">](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-Setup.exe)

[<img src="buttons/mac-apple.png" width="280" alt="Download Larch for Mac with Apple chip">](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-mac-arm64.dmg)

[<img src="buttons/mac-intel.png" width="280" alt="Download Larch for Mac with Intel chip">](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-mac-x64.dmg)

[<img src="buttons/linux.png" width="280" alt="Download Larch for Linux">](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-linux-x86_64.AppImage)

Which Mac do you have? Open the Apple menu → **About This Mac**. "Chip: Apple M…" means
Apple, "Processor: Intel" means Intel.

Then follow the steps for your system: [Windows](#windows) · [Mac](#mac) · [Linux](#linux)

## What you need

| System | Version |
|---|---|
| **Windows** | Windows 10 or newer, 64-bit (x64) |
| **Mac** | macOS 13 Ventura or newer |
| **Linux** | a current 64-bit system (x64) |

- An internet connection. You need no terminal and no other software.
- Access to an AI, to create graphs. One of these is enough:
  - an API key of DeepSeek or Anthropic
  - a ChatGPT Plus or Pro account
  - an OpenRouter account with credit

  You enter the key or sign in when you create your first graph. A graph that somebody
  shared with you opens without it.

## Windows

### Install on Windows

1. Download and open `Larch-Setup.exe`.
2. If a blue window appears, click **More info** → **Run anyway**. Windows warns you
   because the app is not signed with a paid certificate.
3. Larch opens by itself. Later you find it in the Start menu.

### Update on Windows

Larch updates itself: it downloads a new version in the background and installs it when you
quit the app, or at once with **Restart now**.

By hand: quit Larch, [download the newest version](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-Setup.exe)
and open it. It replaces the old one.

## Mac

### Install on a Mac

1. Download the file for your Mac and open it.
2. Drag Larch into **Applications**.
3. Open Larch once and close the warning. The Mac warns you because the app is not signed
   with a paid certificate.
4. Go to **System Settings → Privacy & Security** and click **Open Anyway**.

### Update on a Mac

Larch tells you about a new version, but on a Mac you install it yourself:

1. Quit Larch.
2. Download the newest version for [Apple](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-mac-arm64.dmg)
   or [Intel](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-mac-x64.dmg)
   and open it.
3. Drag Larch into **Applications** and choose **Replace**.
4. If the Mac warns you again, open Larch as at the first installation.

If your Mac asks whether Larch may use "Larch Safe Storage", enter the password of your Mac
and choose **Always Allow**. Your saved API keys and sign-ins are in there.

## Linux

### Install on Linux

1. Download `Larch-linux-x86_64.AppImage` and put it in a folder you may write to, for
   example in your home folder. Only there it can update itself.
2. Allow the file to run: right-click → properties → executable.
3. Open it.

Larch keeps API keys and sign-ins in the keyring of your system (Secret Service or KWallet).
Without a keyring you have to enter them again after every start.

On some systems, mainly Ubuntu 24.04 and newer, Larch says at the start that it runs without
a sandbox. This protection separates the app from the rest of your computer. You can click
**Start Anyway**, but then only open PDFs and graphs from sources you trust.

### Update on Linux

Larch updates itself: it downloads a new version in the background and installs it when you
quit the app, or at once with **Restart now**.

By hand: quit Larch, [download the newest version](https://github.com/RockhopperPenguinOrg/Larch/releases/latest/download/Larch-linux-x86_64.AppImage),
replace the old file with it and allow it to run again.

## Good to know about updates

- Your graphs and settings stay with every update.
- Settings → **Global** → **Updates** shows your version and has the button **Check for
  updates**. On Windows and Linux you can turn off **Automatic updates** there; Larch then
  only tells you about a new version.
- While a graph is being created, Larch does not restart. Your work is not interrupted.

## Test phase

Larch is in a test phase. To improve the app, it collects telemetry data, which cannot be
turned off for now. The app shows the details when you start it for the first time.

## Your data

Your graphs and files are in one folder on your computer. Settings → **Global** → **Data**
shows where it is and opens it.

- Windows: `%LOCALAPPDATA%\Larch`
- Mac: `~/Library/Application Support/Larch`
- Linux: `~/.local/share/Larch`

**Back up:** close Larch and copy the whole folder. On another computer you have to enter
your API keys and sign in again. Do not move it into a synchronized
folder such as OneDrive, iCloud or Dropbox: this can damage your data.

**Remove everything:** removing the app keeps your graphs. To delete them as well, close
Larch and delete the folder.

## Problems and questions

Report problems in the app: Settings → **Global** → **Data**. If the app does not
start, write to rockhopperpenguinorg@protonmail.com.

## License

© 2026 Rockhopper Penguin Org. All rights reserved. You may install and use the app for free
during the test phase. Please do not redistribute or modify it. Licenses of the
software it contains come with the app.
