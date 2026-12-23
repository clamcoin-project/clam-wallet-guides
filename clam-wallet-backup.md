![Clam Coin Wallet backup guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Back Up Clam Coin Wallet

Copy wallet.dat, keep it offline and date the copy.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Back up the file that comes with the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a>, because that file holds the keys.

Back up Clam Coin Wallet by closing the client, copying wallet.dat from the data directory to an offline medium and naming the copy with the date. That file is the wallet: restore it and every address and balance returns once the chain is current. A backup taken before any change also makes an import or an update safe to repeat.

<!-- ARTICLE-BODY-BEGIN -->

## Find the file and close the client

wallet.dat lives in the data directory next to clam.conf and the block data. On Windows that folder sits inside your user profile, and on macOS and Linux it is a hidden folder in your home directory. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> shows how to locate it from wallet.dat itself when the path is unknown.

Close Clam Coin Wallet before you copy. A client that is running keeps the file open, and a copy taken mid-write can be incomplete.

## Make the copy in three steps

1. Close the client completely.
2. Copy wallet.dat to a drive or medium that is not this computer.
3. Add the date to the copy's name, for example wallet-2026-12-23.dat.

Keep at least one copy on a medium that is offline when you are not using it, and keep it somewhere you would still reach if the computer were lost. A copy on the same disk is not a backup.

## Where copies must never live

Do not paste wallet.dat into a chat, an email draft, a note app or a support ticket. Those are the places where copies leak, and a leaked copy is a lost wallet. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> lists the requests to refuse, including any offer to repair or recover the file.

A copy in a synced cloud folder is a copy the provider also holds. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md">Clam Coin Wallet restore steps</a> show how to use a backup on a fresh machine, and the move guide covers carrying the wallet to a new computer.

Take a fresh copy after every import. Imported keys join wallet.dat, so an older copy will not contain them. Start the current build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when you verify the version the copy came from.

## FAQ

### Is a passphrase a backup?

No. A passphrase locks the file you have. It cannot recreate a lost wallet.dat.

### How often should I copy wallet.dat?

After every import, update or big change, and at least once when the wallet first holds coins.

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
- [Clam Coin Wallet restore steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
