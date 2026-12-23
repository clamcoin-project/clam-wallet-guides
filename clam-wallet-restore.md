![Clam Coin Wallet restore guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Restore Clam Coin Wallet From a Backup

Put wallet.dat back, start the client and let it read the chain.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Install the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> on the machine that will hold the restored wallet.

Restore Clam Coin Wallet by installing the current release, closing the client, copying your wallet.dat backup into the data directory and starting the client again. The keys and addresses return at once, and balances appear once the chain has caught up. A restore needs the wallet file, so a seed phrase cannot replace it.

<!-- ARTICLE-BODY-BEGIN -->

## Put the backup in place

1. Install the current release and start it once so it creates the data directory.
2. Close the client completely.
3. Copy your saved wallet.dat into the data directory and replace the file that is there.
4. Start the client and enter your passphrase if the file is encrypted.

The data directory path differs on every system. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> shows where that folder sits on each platform.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> cover how a good copy is named and kept before you ever need it.

## Let the chain and the addresses arrive

The client reads wallet.dat immediately and lists the addresses it holds. Balances need the chain, so a fresh machine starts the first sync and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> explains how long that takes and how progress looks.

If the restored file contains imported addresses, the client rescans history for them. An address with years of transactions appears after the scan finishes.

## When you restore onto a new computer

A new computer needs nothing from the old one except the wallet.dat copy and any bootstrap file you had. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-move-to-new-computer.md">Clam Coin Wallet computer move steps</a> combine the copy, the restore and the sync into one sequence.

Keep the old computer offline until the restored wallet shows the balance you expect. Then decide whether to keep the old machine or wipe it, because an old copy of wallet.dat is as valuable as the new one.

Check which build you install before the restore. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> prints the file name for each platform and its SHA-256 value.

## FAQ

### Can I restore with a seed phrase?

No. This wallet has no seed phrase. The backup is the wallet.dat file.

### I lost wallet.dat. Can anyone recover the coins?

No. Without the file or a copy there is no key, and no service can recreate it.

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

- [Clam Coin Wallet data directory guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md)
- [Clam Coin Wallet backup steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md)
- [Clam Coin Wallet move to a new computer steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-move-to-new-computer.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
