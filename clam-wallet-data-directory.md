![Clam Coin Wallet data directory guide](assets/clam-coin-wallet-download-article-banner.png)

# Where the Clam Wallet Data Directory and wallet.dat Live

One folder holds the wallet, the settings and the chain.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Install the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and the client creates the folder on its first start.

The Clam Coin Wallet data directory is the folder that holds wallet.dat, clam.conf and the block data. On Windows it sits inside your user profile, and on macOS and Linux it is a hidden folder in your home directory. When you cannot find the path, locate wallet.dat and use the folder around it.

<!-- ARTICLE-BODY-BEGIN -->

## What lives in the data directory

| File | What it does |
| --- | --- |
| wallet.dat | Holds your keys and imported addresses. This file is the wallet. |
| clam.conf | Holds optional settings, including addnode peer lines. |
| Chain data | Blocks and state that the client checks on every start. |
| bootstrap.dat | Taken from the same folder when you place one there by that exact name. |

Every file the client needs sits together, which is why the paths that mention one of them all point to this folder.

## Find the folder on each system

On Windows the folder sits inside your user profile and opens from the file manager once the client has run. On macOS and Linux it is a hidden folder in your home directory, and Go to Folder in the Finder or a terminal listing reveals it.

The sure method works everywhere. Copy wallet.dat from the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> and use the directory that contains it, because the two always live together.

## What each task does in this folder

Copying wallet.dat out is the backup, and the client reads a bootstrap file named exactly bootstrap.dat from here, as the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">Clam Coin Wallet bootstrap.dat guide</a> shows.

Peer lines in clam.conf belong here too, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> shows the addnode format for that file.

The console also reports on the files in this folder. It lists addresses held in the wallet, reports the staking state and runs checkwallet and repairwallet, which the console section of the staking guide describes. None of those commands needs a key to be typed in, and no page should ever ask for one.

A folder the client cannot write to stops an import with the message that the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> covers, so keep the folder on a writable disk with free space.

Check the build when a path on disk looks unfamiliar to you. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> names the one file per platform and its checksum.

## FAQ

### Where is wallet.dat?

In the data directory, next to clam.conf and the chain data. It appears after the client starts once.

### Can I move the data directory?

Yes, with copies of every file inside it and the client closed. The client reads nothing from the old path afterwards.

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

- [Clam Coin Wallet backup steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md)
- [Clam Coin Wallet bootstrap.dat guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md)
- [Clam Coin Wallet zero connections fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
