![Clam Coin Wallet Linux install guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Run the Clam Coin Wallet Linux Package

Unpack the archive, start the program inside and let the chain sync.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Linux build of Clam Coin Wallet</a> arrives as a .zip archive, so the steps are unpack, then launch.

Run Clam Coin Wallet on Linux by downloading clam-coin-wallet-v2.1.1-linux.zip and extracting it into a folder in your home directory. The archive holds the client; start it from the extracted folder. The client then creates its hidden data folder in your home directory and begins the first sync of the chain.

<!-- ARTICLE-BODY-BEGIN -->

## Extract the archive and launch the client

1. Right-click the .zip file and choose Extract Here.
2. Move the extracted folder into your home directory so it stays in place.
3. Mark the program inside as executable in the file properties.
4. Start it by double-clicking, or run its name from a terminal in that folder.

Keep the extracted folder. A copy of the application on a USB stick or in the Temp folder disappears after a restart, and the wallet file then looks lost when it is still in the data directory.

## Where the wallet file lives on Linux

The data directory is a hidden folder in your home directory, and wallet.dat, clam.conf and the chain data live inside it. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> tells you how to find the folder from wallet.dat itself.

Copy wallet.dat out of this folder after the first launch. Give the copy a name with the date in it and keep it on a medium that stays offline. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">dump file error fix</a> helps when the wallet runs from a read-only folder and cannot write beside wallet.dat.

## Open the network and watch the block count

A fresh Linux install shows zero peers when the firewall blocks the client port. On a home network the client can open outgoing connections without any router setup. On a work or campus network the port can be closed, and a different network settles the question. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> walks through firewall rules and clam.conf addnode lines.

Watch the block height rather than a progress bar. A label gives a number you can compare with the network height, and a number that moves, even slowly, proves the client works.

Validate the archive before you run anything. The release page lists the SHA-256 value for the Linux file, and the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet Linux release</a> prints the file name beside it. Compare the value with the command in the release table and only then extract the archive.

## FAQ

### Does Clam Coin Wallet have a Linux installer package?

The Linux build is a .zip archive rather than a .deb or .rpm package. You extract it and start the program inside.

### Which folder should hold the extracted Linux build?

A folder in your home directory. That location survives restarts and stays readable by your user account.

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
- [Clam Coin Wallet data directory guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md)
- [Clam Coin Wallet zero connections fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md)
- [Download the current Linux release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
