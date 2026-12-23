![Clam Coin Wallet seed phrase guide](assets/clam-coin-wallet-download-article-banner.png)

# Does Clam Wallet Use a Seed Phrase?

No. The key store is the wallet.dat file, and the copy is the backup.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Start with the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page and treat wallet.dat as the thing to protect.

Clam Coin Wallet does not use a seed phrase. It was built in the file-based tradition, where the keys live in wallet.dat inside the data directory. A twelve-word phrase belongs to a different wallet, so write nothing down for this one and make an offline copy of the file instead.

<!-- ARTICLE-BODY-BEGIN -->

## Why there is no phrase to write down

A seed phrase wallet derives every key from a list of words. This client stores its keys as a file, and the file predates the phrase convention. Imported keys join that same file, which means one copy protects every address you hold.

That single fact explains the whole backup routine. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> show how to close the client, copy wallet.dat and date the copy.

Where that copy may live matters just as much. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> explains the places a wallet file must never go.

## What this wallet does instead of a phrase

| Need | What Clam Coin Wallet uses |
| --- | --- |
| Holding keys | wallet.dat in the data directory |
| Backup | An offline copy of wallet.dat |
| Restore | Copy wallet.dat back into the data directory |
| Lock | A passphrase on the file |

The restore step is a file copy. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md">Clam Coin Wallet restore steps</a> cover the order of operations, from installing the current release to letting the chain sync before you trust a balance.

## What this wallet does not do

It has no hosted web wallet, so no account holds a balance for you. It has no light mode, so a balance needs the chain on disk. It has no mobile app, no hardware wallet support and no Lightning Network. It has no pools, miners or masternodes, because consensus is proof of stake with running, unlocked clients.

Those are properties of the coin and the client, not gaps. When a page promises a Clam seed phrase recovery, it describes software other than this one, and the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> is the only place that publishes the real builds with their checksums.

## FAQ

### Someone asked for my 12 words for CLAM. What do I do?

Stop. This wallet has no seed phrase, so the request is either a mistake or an attempt to take coins.

### What locks the wallet?

A passphrase on wallet.dat. It is not a backup, and a separate offline copy of the file is still needed.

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
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Clam Coin Wallet restore steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
