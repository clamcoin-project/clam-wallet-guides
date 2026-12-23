![Clam Coin Wallet slow sync fix](assets/clam-coin-wallet-download-article-banner.png)

# How to Speed Up a Slow Clam Wallet Sync

Load history from disk, add peers and measure the block height.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Get the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> first, then remove the two things that slow a sync: distance to old blocks and a short peer list.

Speed up a slow Clam Coin Wallet sync with a bootstrap.dat file in the data directory and reachable peers in clam.conf. The client then loads most of the history from disk and closes the gap to the current block over the network. Measure the block height before and after each change so you know which one helped.

<!-- ARTICLE-BODY-BEGIN -->

## Give the client a bootstrap file

A file named exactly bootstrap.dat in the wallet data directory lets the client read old blocks from disk instead of the network. Close the client, copy the file next to wallet.dat and start the client again. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">Clam Coin Wallet bootstrap.dat guide</a> covers the exact name, the split-file case and the Windows rename to .old that happens once the file is consumed.

The file does not finish the job alone. It gets most of the way and then stops being useful, and the client still needs peers for the rest of the chain.

## Add peers one host at a time

Open clam.conf in the data directory while the client is closed and add one addnode line for a host you have a reason to trust. Start the client and watch the connection count for a minute. When the count rises, stop changing things and let the chain catch up. When it stays at zero, the host may be unreachable, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> checks the firewall and the network next.

Do not paste twenty hosts at once. You then cannot tell which one worked, and some of the addresses from old forum posts no longer answer.

## Measure before you change anything

Write down the block height, wait ten minutes and read it again. A height that moves, even slowly, means the client is working. A height that has not moved in an hour with peers present points at the orphan block stall rather than at slowness, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md">Clam Coin Wallet orphan block stall fix</a> covers that case.

Three quick checks rule out the rest. Confirm the system clock is correct, confirm the data directory is writable, and confirm the client is the current build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> before you change settings.

## FAQ

### Will a reinstall make the sync faster?

No. A new install starts from block one and loses the bootstrap file you already have.

### How long should a sync take?

It depends on peers and bandwidth. Reports range from a few days to longer with one peer.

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

- [Clam Coin Wallet bootstrap.dat guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md)
- [Clam Coin Wallet zero connections fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md)
- [Clam Coin Wallet orphan block stall fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
