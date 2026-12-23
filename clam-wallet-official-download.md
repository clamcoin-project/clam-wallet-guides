![Clam Coin Wallet official download guide](assets/clam-coin-wallet-download-article-banner.png)

# Which Clam Wallet Download Is Official

One repository publishes the files, and the checksum proves the copy.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


The official files sit on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page of the clamcoin-project account and nowhere else.

The official Clam Coin Wallet download comes from the clam-desktop-wallet repository under the clamcoin-project GitHub account. Each release publishes one file per platform with a SHA-256 value. A file from any other site, message or video is not official, and a copied name proves nothing.

<!-- ARTICLE-BODY-BEGIN -->

## The only sources that count

The clamcoin-project account holds the clam-desktop-wallet repository, and its release page carries the Windows, macOS and Linux files. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download table</a> repeats those three names with their platform and requirements so you can match a file on disk against the list.

The account also holds the clamcoin-old repository. It keeps older material, and it is not the source of current files. The release page of clam-desktop-wallet is the place that publishes a version and a checksum together.

## Match the version and the checksum

1. Open the release page of clam-desktop-wallet.
2. Read the release tag and confirm it reads v2.1.1.
3. Download the file for your platform from that page.
4. Compute the SHA-256 value of the file and compare it with the value in the release table.
5. Run the file only when both strings are identical.

The value is the part a lookalike page cannot copy. A page that offers a file under the same name still fails this check unless the file itself is identical. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md">Clam Coin Wallet build comparison</a> explains how release tags, betas and release candidates differ on that page.

## Names that appear in search results

Search engines still surface retail pages for clam wallet, because the phrase is also a leather coin purse. A second confusion is clamd, the name of an antivirus daemon, which is also the command line name of this client. Neither page has a wallet file for the CLAM coin.

Older posts write clam client, clamclient, clamcoin client, clamcoin client windows, clams wallet download, clamcoin wallet download, clam client download and clam wallet desktop. All of those names describe the same program, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> lists the requests a page should never make. A real page never asks for a private key, a seed phrase or wallet.dat.

A download that will not start usually points at a host rather than at the file. Start again from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> and ignore links from messages, adverts and videos.

## FAQ

### Is clamcoin.io an official source?

The project publishes its files on the GitHub account clamcoin-project. A file from any other site is official only when its SHA-256 value matches the release table.

### How do I know a file is complete?

The SHA-256 value matches the value printed on the release page. A partial download produces a different value.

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
- [Clam Coin Wallet build comparison](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
