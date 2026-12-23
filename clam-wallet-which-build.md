![Clam Coin Wallet build choice guide](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet 1.4.17 or the Current Release: Which Build to Install

The current release v2.1.1 is the build to run for every task.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Install the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">current Clam Coin Wallet release</a> unless you have a specific reason to study an older tag.

Use the current Clam Coin Wallet release v2.1.1 for claiming, holding, staking and importing keys. Older posts describe two historical builds: 1.4.17 from 2015 and a 2.1.0 beta from 2019. The import path that the forum described belongs to the old 1.4 console, and the current release carries the full client, so one build covers every task here.

<!-- ARTICLE-BODY-BEGIN -->

## What the old tags are and why they still appear

The 1.4.17 tag was published on 23 September 2015 and was the last stable tag of the old repository. The 2.1.0 tag was published on 20 December 2019 as a beta, and the project did not mark it finished. Readers still meet both names because forum posts link to them.

A third set of files appears in old threads: the 2.0.0 release candidates from 2017 and 2018. Users described those candidates crashing on the first download, forking away from the main chain and failing block validation. Recognise the name and leave the file alone.

## Pick the current release for every task

1. Open the release page of the clam-desktop-wallet repository.
2. Download the file that matches your operating system.
3. Check the SHA-256 value against the one printed on the page.
4. Install it and let the wallet finish its sync.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-update.md">Clam Coin Wallet update steps</a> cover the move from an older tag to the current release. Copy wallet.dat into the new data directory first, and the history in the wallet carries over untouched.

## Where the import screen lives

Readers who followed a 2021 thread often ask about a missing import screen. That thread reported that the beta branch had no option to import a wallet, and that the stable client was the path for importing. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> shows the console commands in the current release, where importprivkey and importwalletdump sit.

One more check keeps you out of trouble. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">official Clam Coin Wallet download check</a> explains how a release candidate and a beta differ from the release tag on the release page.

The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> links its three files from one place, and the checksum row beside each file is the value to compare.

The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming procedure</a> assumes the current release and a synced chain, which is the second reason to start from v2.1.1.

## FAQ

### Should I run the 2.1.0 beta for claiming?

No. The claim procedure belongs to the stable line. Use the current release for a claim.

### What were the 2.0.0 release candidates?

Test builds from 2017 and 2018. Reports from that period describe crashes and chain forks, so do not put coins into one.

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

- [Clam Coin Wallet update steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-update.md)
- [Clam Coin Wallet private key import guide](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md)
- [Official Clam Coin Wallet download check](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
