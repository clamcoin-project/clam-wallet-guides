![Clam Coin Wallet macOS install guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Install Clam Coin Wallet on macOS

Mount the disk image, copy the app and launch it from Applications.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Take the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">macOS build of Clam Coin Wallet</a> and run it from your Applications folder, never from the mounted disk image.

Install Clam Coin Wallet on macOS by opening clam-coin-wallet-v2.1.1-macos.dmg, dragging the app to Applications and opening it from there. On the first launch, right-click the app and choose Open. The client then creates its data folder in your home directory and begins the first sync.

<!-- ARTICLE-BODY-BEGIN -->

## Open the disk image and copy the app

1. Double-click clam-coin-wallet-v2.1.1-macos.dmg to mount it.
2. Drag the app onto the Applications folder in the same window.
3. Open Applications and right-click Clam Coin Wallet, then choose Open.
4. Confirm the dialog that asks whether to open the app.

Run the copy in Applications every time. A wallet started from a mounted disk image writes into a read-only volume, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> covers the error that this causes during an import.

## First launch and the data folder

The first launch creates the data directory as a hidden folder in your home directory. wallet.dat, clam.conf and the chain data live there. The client starts downloading the chain right away, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">first Clam Coin Wallet sync guide</a> describes the waiting time and the progress to expect.

Make a copy of wallet.dat after the first launch. On macOS the Finder hides that folder, so use Go to Folder from the Finder menu and paste the data directory path. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> lists where a copy should live and where it must never go.

## Keep macOS from blocking the first run

A downloaded app carries a quarantine flag, and macOS checks it before the first launch. The right-click and Open step clears the flag for that app. If a security message names the app, read it and open the app from Applications rather than from the Downloads folder.

Check the file before you mount it. The release page prints the SHA-256 value for the macOS disk image, and the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet macOS release</a> is the only place that publishes both the file name and the value together. Compare the two strings with the command from the release table.

A disk image on the wrong platform fails in a confusing way. A .dmg file belongs on macOS; Windows and Linux take their own files from the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download table</a>.

## FAQ

### The app will not open after the download. What now?

Open Applications, right-click Clam Coin Wallet and choose Open. The dialog then offers the option to start the app.

### Where does the wallet keep its files on macOS?

In a hidden data folder inside your home directory. wallet.dat and clam.conf sit next to the chain data.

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

- [Clam Coin Wallet download table](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md)
- [Clam Coin Wallet dump file error fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current macOS release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
