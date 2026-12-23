![Clam Coin Wallet download guide](assets/clam-coin-wallet-download-article-banner.png)

# Clam Coin Wallet Download for Windows macOS and Linux

Pick the file that matches your computer and check it before you run it.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Start from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page and take the single file built for your system.

Clam Coin Wallet is a desktop wallet for the CLAM network. The current release is v2.1.1 and it ships three installers: an .exe for Windows, a .dmg for macOS and a .zip for Linux. There is no account to create and no web wallet to open. Your keys stay in the local wallet.dat file on your computer.

<!-- ARTICLE-BODY-BEGIN -->

## Take the file built for your operating system

Every build comes from one place, and the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page lists one file per platform with its checksum. Take one file only: the one whose name matches your system and the one the table above prints.

On Windows the file is a single .exe that runs a setup wizard. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-windows-install.md">Clam Coin Wallet Windows installer</a> shows how to get past SmartScreen and where the wallet file lands in your profile.

On Apple computers the file is a disk image that you mount and copy into Applications. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-macos-install.md">Clam Coin Wallet macOS install steps</a> cover the first launch warning that macOS shows for a downloaded app.

On Linux the release is a .zip archive, so you unpack it and start the program inside. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-linux-install.md">Clam Coin Wallet Linux package steps</a> show the folder layout and the launch file.

## Run the setup and open the wallet

1. Open the file you downloaded.
2. Finish the setup steps of the wizard or copy the app to your applications folder.
3. Start Clam Coin Wallet from the menu or the desktop shortcut.
4. Leave the first sync running and watch the block count climb.

A new client replays every block since 2014, so the first run is the longest part. The download did its job when the window opens and the block count starts to move.

## Confirm the build and its checksum

Take files only from the release page of the clam-desktop-wallet repository, never from a link in a message or a video advert. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">official Clam Coin Wallet download check</a> explains how to compare the SHA-256 value of the file with the value printed in the release table.

Two names on the web cause most of the confusion. A web wallet is a hosted account that holds coins for you, and this project has none: keys live in wallet.dat on your disk. Older posts also write clamclient for the same desktop program, so the name on a forum page and the name in the repository describe one client, not two products. The search term clam walet and the spelling clam walllet land on the same software.

## FAQ

### Is there a CLAM web wallet?

No. Clam Coin Wallet is a desktop client that keeps its keys in wallet.dat on your own computer. No account holds a balance for you and no sign-in exists.

### What is clamclient?

clamclient is the old community name for this desktop client. The program is clam-qt with a window and clamd on the command line.

### Why do search results show leather wallets for clam wallet?

"Clam wallet" is also a style of leather coin purse. The CLAM wallet is a desktop program for the CLAM coin, and the download table above lists its three files.

<!-- ARTICLE-BODY-END -->

## How to install Clam Coin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe">clam-coin-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `4acaafae24f9490b501520422654b6e42acef343416e2f4d6ebf5912ab0674bf`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg">clam-coin-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `c49b90f8ee70c4cb60fdb4bb78451dd8ef9d13ec16b79042c32626ac16bacc9b`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x clam-coin-wallet && ./clam-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip">clam-coin-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `clam-coin-wallet`.

Check the download: run the command below and compare the result with `a8ece8fba87df128f37b4bc8078588ecfcff84de5338d06826838318f547497a`.

```bash
sha256sum app.zip
```


## Related guides

- [Clam Coin Wallet Windows installer](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-windows-install.md)
- [Clam Coin Wallet macOS install steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-macos-install.md)
- [Clam Coin Wallet Linux package steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-linux-install.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
