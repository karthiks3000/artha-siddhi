<p align="center">
  <img src="logo.png" width="128" height="128" alt="Artha Siddhi logo, a tree with gold coins for leaves">
</p>

# Artha Siddhi

*Attaining material wellbeing.* Artha means wealth and purpose. Siddhi means accomplishment.

Artha Siddhi is a free desktop app for Mac and Windows. You drop in the files your bank lets you download, and it shows where your money goes. It runs on your computer and keeps your data in a file there.

## What it does

- Reads the CSV files from your bank and card accounts, from any bank. If it cannot tell how to read a file, it asks you a plain question with an example from your own file.
- Shows money in and money out, where it went by category, who spent it, and what the household has and owes.
- Lets you sort transactions into categories yourself, with rules for later files.
- Sorts new transactions it recognises into categories on your computer, marks them, and lets you undo it or turn it off.
- Can connect to Claude Desktop, if you want an AI assistant to help sort transactions and answer questions. This is optional. You choose which accounts the assistant can see.

It costs nothing and has no paid version.

## Download

| System | Download |
|---|---|
| Mac, Apple silicon and Intel (macOS 12 or newer) | [ArthaSiddhi-mac.dmg](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/ArthaSiddhi-mac.dmg) |
| Windows 10 or newer, 64-bit | [ArthaSiddhi-win-x64.exe](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/ArthaSiddhi-win-x64.exe) |
| Checksums for both files | [SHA256SUMS.txt](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/SHA256SUMS.txt) |

The installers are not signed yet, so your computer warns you the first time you open the app. The steps below show each click. The same warning comes back with each new version until the installers are signed.

## Install on Windows

1. Download [ArthaSiddhi-win-x64.exe](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/ArthaSiddhi-win-x64.exe) from the latest release, and open it from your Downloads folder.
2. Windows shows "Windows protected your PC". Click **More info**, then click **Run anyway**.
3. Let it install. Artha Siddhi installs for your own account only, so you do not need an administrator password, and it opens when it is done.

Why Windows shows the warning: the installer is not signed yet, so Windows has no record of it and treats it as an app it does not recognize. The window names the publisher as "Unknown publisher". Nothing is wrong with the file, and you can check it before you run it. Open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\ArthaSiddhi-win-x64.exe -Algorithm SHA256
```

The long value it prints must match the line for `ArthaSiddhi-win-x64.exe` in [SHA256SUMS.txt](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/SHA256SUMS.txt). It matches whether the letters are upper or lower case.

To remove the app, use Apps in Windows Settings. Removing it leaves your data in place.

## Install on a Mac

1. Download [ArthaSiddhi-mac.dmg](https://github.com/karthiks3000/artha-siddhi/releases/latest/download/ArthaSiddhi-mac.dmg) from the latest release, open it, and drag Artha Siddhi onto the Applications folder.
2. Open Artha Siddhi from Applications. Your Mac says Apple could not verify the app. Click **Done**.
3. Open the Apple menu, then System Settings, then **Privacy & Security**. Scroll down to Security. Next to "Artha Siddhi was blocked", click **Open Anyway**, and enter your password.
4. In the last window, click **Open**. From then on the app opens like any other.

On macOS 14 or older, right-click Artha Siddhi in Applications, choose Open, then click Open in the window that appears.

Why your Mac shows the warning: the app is not notarized by Apple, which costs the maker a yearly fee.

To check the download first, open Terminal and run:

```sh
shasum -a 256 ~/Downloads/ArthaSiddhi-mac.dmg
```

The value it prints must match the line for `ArthaSiddhi-mac.dmg` in SHA256SUMS.txt.

## Updates

The app tells you when a newer version exists. You see it under Settings, then About, and as a notice on Home. The check sends only the app's version number, and the switch in Settings turns it off. The app never downloads or installs anything by itself.

To update on Windows, download the new installer from the latest release and run it. It installs over the old version and keeps your data. On a Mac, download the new disk image and drag Artha Siddhi onto Applications, replacing the old one, then approve it again as in the steps above. Your data stays in place.

Your data lives outside the app, in this folder:

- Windows: `%APPDATA%\Artha Siddhi`
- Mac: `~/Library/Application Support/Artha Siddhi`

You repeat the warning steps at each update until the installers are signed.

## Your data and the network

Your data stays on your computer. The app has no accounts, no analytics, no crash reporting and no advertising.

The app makes two kinds of network request, and no others:

1. A version check. It asks the GitHub API for the latest release of this repository and sends nothing but a generic user agent that names the app and its version number. You can turn it off in Settings. The app only tells you that a newer version exists and links to this page. It never downloads or installs anything by itself.
2. A request for public exchange rates, to the Bank of Canada and, for older dates, to Frankfurter. A request names a currency pair and a range of dates.

If you connect an AI assistant, the assistant's company receives whatever the assistant reads.

Read [PRIVACY.md](PRIVACY.md) for the full statement and [SECURITY.md](SECURITY.md) for how to report a security problem.

## Report a problem

Open an issue from [the issue page](https://github.com/karthiks3000/artha-siddhi/issues/new/choose). There are two forms: one for a bug, and one for a bank file the app does not read.

Before you attach or paste anything from a bank file, remove names, account numbers and amounts. Each row only needs its shape, such as `31/10/2026, SOME SHOP, 12.34`.

Do not report a security problem in a public issue. Use the Security tab, as [SECURITY.md](SECURITY.md) explains.

This is a one-person project. Replies can take a few days.

## License

Free to use for your own personal use. All rights reserved. See [LICENSE](LICENSE). This repository holds the downloads, the issue forms and these notes. The source code is private.
