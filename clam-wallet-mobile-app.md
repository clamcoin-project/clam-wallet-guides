![Clam Coin Wallet mobile app guide](assets/clam-coin-wallet-download-article-banner.png)

# Is There a Clam Wallet Mobile App?

No. Clam Coin Wallet is a desktop client for Windows, macOS and Linux.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Take the desktop build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page and run it on a computer.

There is no Clam Coin Wallet mobile app. The project ships desktop builds for Windows, macOS and Linux only, and the wallet keeps its keys in wallet.dat on the computer that runs it. A search for clam wallet app finds retail wallets or unrelated apps, not this client.

<!-- ARTICLE-BODY-BEGIN -->

## What the project actually ships

One desktop program with three installers: an .exe for Windows, a .dmg for macOS and a .zip for Linux. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download table</a> lists the three files with their platform names.

The client has no hosted version either. No account holds a balance for you, and no website asks you to sign in to see coins. Keys live in the wallet.dat file on the machine that runs the client.

## Why the desktop matters for your keys

A desktop client signs transactions on the computer and keeps the file local. A phone app would need the wallet file on a device that is online most of the day and holds many other apps. The current design avoids that, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> explains what the file-based design means for copies and passphrases.

There is no seed phrase to type into another app, so an import into a phone wallet has nothing to import. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> page covers how this wallet differs from phrase-based wallets.

## What the client does not include

There is no hardware wallet support and no Lightning Network support. There is no light mode, so a balance needs the chain on your disk. There are no pools, miners or masternodes, because consensus is proof of stake with running, unlocked clients.

Those limits belong to this coin and this client. A page that offers a Clam mobile wallet or a hosted Clam wallet is offering software this project does not publish. Check any download against the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a>.

## FAQ

### Can I use Clam Coin Wallet on a phone?

No. The builds are desktop programs for Windows, macOS and Linux.

### Does a web wallet exist for CLAM?

No. The desktop client is the only wallet that holds CLAM keys for you.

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
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Clam Coin Wallet seed phrase explained](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
