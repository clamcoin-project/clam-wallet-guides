![Clam Coin Wallet system requirements guide](assets/clam-coin-wallet-download-article-banner.png)

# Clam Coin Wallet System Requirements

What your computer needs before the first launch.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Check the requirements against the files on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page.

Clam Coin Wallet runs on 64-bit Windows 10 build 1909 or later, macOS 12 or later, and 64-bit Linux such as Ubuntu 20.04 or an equivalent. Each platform has one file in the current release. Leave room for the chain data, because the client replays every block since 2014 on the first run.

<!-- ARTICLE-BODY-BEGIN -->

## Platform baseline

| Platform | Requirement | File |
| --- | --- | --- |
| Windows | Windows 10 (1909) or later, 64-bit | .exe installer |
| macOS | macOS 12 or later | .dmg disk image |
| Linux | x64, Ubuntu 20.04 or later, or equivalent | .zip package |

Take the file for the platform you actually run. A macOS disk image on Windows, or a 64-bit build on a 32-bit system, fails in a way that looks like corruption rather than a wrong download.

## Disk space and time for the chain

The chain is the largest part of a wallet. A fresh client downloads and checks every block, so the data directory grows well past the size of the installer and keeps growing while the sync runs. Set the data directory on a disk with free space, and keep it writable, because a full disk produces the error that the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> covers.

Time is the other resource. The first sync depends on how many peers the client reaches and how fast the link is. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> explains the expected range and how the block count shows real progress.

## Install steps per platform

Windows users run the .exe wizard and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-windows-install.md">Clam Coin Wallet Windows installer</a> steps cover SmartScreen. Apple users mount the disk image and copy the app, and the macOS install guide covers the first launch dialog.

Linux users extract the .zip archive and start the program inside. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-linux-install.md">Clam Coin Wallet Linux package steps</a> show where to unpack the archive so it survives a restart.

Whichever platform you run, the installer stays small and the chain does the waiting. Start from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when you compare files, and check the SHA-256 value before the first launch.

## FAQ

### Does Clam Coin Wallet run on 32-bit systems?

No. The current release is 64-bit on Windows and Linux, and 64-bit Apple hardware on macOS.

### Does the wallet need a separate runtime?

No. Download the one file for your platform and run it. There is nothing else to install first.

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
- [Clam Coin Wallet Linux package steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-linux-install.md)
- [Clam Coin Wallet dump file error fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
