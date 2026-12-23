![Clam Coin Wallet orphan block stall fix](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet Orphan Block Stall in the Debug Log

A full orphan pool stops the count, and restarting is the known fix.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Run the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and read the debug log before you change anything else.

The orphan block stall is the known sync fault of this client. Blocks arrive out of order, the client holds a limited set of orphaned blocks, and once that set is full the height stops while the debug log fills with orphan entries. The workaround that users reported is to restart the client repeatedly and connect to only one or two nodes so blocks arrive closer to order.

<!-- ARTICLE-BODY-BEGIN -->

## Recognise the stall in the log

Open the debug log in the data directory and search for orphan entries. A client with a healthy peer count, a frozen block height and a log full of orphan messages matches this fault. A client with zero peers is a different problem, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> handles that one.

Do not confuse it with a slow sync. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md">Clam Coin Wallet slow sync fixes</a> make a moving height move faster. This page is about a height that does not move at all.

## Run the restart routine

1. Note the current block height.
2. Close Clam Coin Wallet completely.
3. Open clam.conf and keep only one or two addnode hosts.
4. Start the client and watch the height for a few minutes.
5. When it stalls again, repeat from step two.

Limiting the peers looks backwards, and it worked for the users who reported it. With fewer sources the blocks arrive closer to order and the orphan set does not fill as fast. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> list the clock and folder checks that belong beside this routine.

## When the count moves again

A height that climbs after a restart is working. Leave the settings alone and let the chain catch up, because changing two things at once hides which one helped. A bootstrap.dat file can shorten the remaining download.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">Clam Coin Wallet bootstrap.dat guide</a> covers the exact file name and the folder the client reads.

Check the build when the stall returns every time. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release</a> is the version to report against, and the three platform files on that page include their checksums.

## FAQ

### Is restarting the client dangerous?

No. The wallet keeps its state on disk and resumes from the last block it stored.

### Why do orphans fill the pool?

Blocks that arrive out of order wait for their parent. The pool holds a limited number of them.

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

- [Clam Coin Wallet not syncing checks](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md)
- [Clam Coin Wallet zero connections fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md)
- [Clam Coin Wallet slow sync fixes](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
