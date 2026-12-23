![Clam Coin Wallet move to a new computer guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Move Clam Wallet to a New Computer

Copy wallet.dat, install on the new machine and sync.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Install the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> on the new machine before you start the move.

Move Clam Coin Wallet to a new computer by closing the old client, copying wallet.dat to an offline medium, installing the current release on the new machine and putting the copy into its data directory. Your addresses return at once and balances return after the chain syncs.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare the old computer

Close Clam Coin Wallet completely, then find the data directory and copy wallet.dat. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> give the copy routine and the naming habit that keeps several copies apart.

Take any bootstrap.dat file you already use as well. It saves most of the first sync on the new machine, and the new client reads a file with that exact name only.

## Install and restore on the new computer

1. Install the current release on the new machine and start it once.
2. Close it, then copy wallet.dat into the data directory.
3. Copy bootstrap.dat into the same folder when you have one.
4. Start the client and let the chain sync.
5. Confirm the addresses and balances match the old computer.

The copy order matters once the save file is on the new machine. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md">Clam Coin Wallet restore steps</a> cover that order in detail.

The folder path differs on each system, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> shows where it sits on Windows, macOS and Linux.

## Keep the old machine until the numbers match

Leave the old computer untouched and offline until the new wallet shows what you expect. Two working copies of the same wallet are safe, and one of them is a spare. After the check, wipe the old disk or store it as a cold copy, because a file left lying around is as good as a wallet.

A wallet that stalls on the new machine is usually a peer question. The new install starts with an empty peer list, so the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> applies when the count stays at zero.

Run the same build on both machines. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> lists one file per platform with its SHA-256 value, so you can confirm both copies came from the same release.

## FAQ

### Can I run the same wallet on two computers?

Yes, with a copy of wallet.dat, but never use both at once. One live copy avoids conflicts.

### Do I need the old computer to restore?

No. One copy of wallet.dat is enough on the new machine.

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
- [Clam Coin Wallet restore steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md)
- [Clam Coin Wallet data directory guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
