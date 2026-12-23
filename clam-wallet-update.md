![Clam Coin Wallet update guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Update Clam Coin Wallet to the Current Release

Copy wallet.dat, install v2.1.1 and reopen your data.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Move to the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and carry your wallet.dat copy into its data directory.

Update Clam Coin Wallet by closing the client, copying wallet.dat to a safe place, installing the current release and putting the copy into the data directory of the new version. The wallet file holds the keys, so the balance and the addresses come back as soon as the client reads it and the chain is current.

<!-- ARTICLE-BODY-BEGIN -->

## Back up the wallet before you touch the install

A wallet update replaces program files, not your keys, and the keys live in one file. Close Clam Coin Wallet completely, find wallet.dat in the data directory and copy it to a drive you control. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> show the copy command and where to keep the file. A copy taken before the update is what makes the rest of this page safe to follow.

## Install the current release over the old version

1. Close the running client and confirm it has exited.
2. Download the installer for your platform from the release page.
3. Compare the SHA-256 value with the value printed on the page.
4. Run the setup and start the new version.
5. Check that the block height and the balance match what you saw before.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md">Clam Coin Wallet build comparison</a> explains the old 1.4.17 and 2.1.0 tags that still appear in forum posts, and why the current release replaces both for every task.

## Put your wallet file back in place

When the new install creates its own data directory, copy the saved wallet.dat into that folder while the client is closed. Start the client and let it read the file. With the chain already on disk the balance appears after a short check. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md">Clam Coin Wallet restore steps</a> cover the case where the copy has to go into a fresh machine instead.

If the block count stalls after the update, the old chain data and the new client are usually not the problem. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> run through peers, the system clock and the data directory in the order that finds the cause fastest.

Keep the version and the file name together. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> lists one file per platform with its checksum, so you can confirm the build you now run.

## FAQ

### Do I lose coins when I update?

No. The keys are in wallet.dat, and the update leaves that file untouched. Copy it before you start and the update can always be repeated.

### Do I have to re-sync the chain after an update?

Not from block zero. A data directory that already holds the chain lets the client catch up from the last block it stored.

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
- [Clam Coin Wallet build comparison](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md)
- [Clam Coin Wallet restore steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
