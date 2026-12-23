![Clam Coin Wallet bootstrap.dat guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Use bootstrap.dat in Clam Wallet

The file needs its exact name and the folder that holds wallet.dat.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Use the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and place the file beside your wallet.dat.

To use bootstrap.dat in Clam Coin Wallet, close the client, copy the file into the wallet data directory under that exact name and start the client again. The client loads the blocks from disk and then asks peers for the rest of the chain. A file with any other name is ignored without an error message.

<!-- ARTICLE-BODY-BEGIN -->

## The file name has to be exact

The client loads only a file called bootstrap.dat. A partial download saved as bootstrap.dat.part, or a file the browser renamed with a number at the end, is ignored silently. Check the name in the folder before you start the client.

A bootstrap split into pieces has to be joined first. Use the chunks in the order they were produced, or assemble them into one file with the name bootstrap.dat. The client reads one file and nothing else.

## Find the data directory and close the client

The bootstrap file belongs in the folder that holds wallet.dat, clam.conf and the block data. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> shows how to locate that folder from wallet.dat on Windows, macOS and Linux.

Close Clam Coin Wallet completely before you copy the file. A running client may hold the folder open, and a file copied mid-read is one the client rejects. Copy the file in, confirm the name, then start the client and watch the block count.

## What happens after the client reads the file

The import is not instant. The client checks every block in the file against what it already holds, which takes time on a slow disk. On Windows the client also renames the file to .old once it has consumed it, which is normal and means the file was used. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md">Clam Coin Wallet slow sync fixes</a> cover the stage after that point.

The file takes the wallet most of the way and no further. From the last block in the file the client needs peers, and a client with no peers sits at the same height. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> adds a host through clam.conf when the count stays at zero.

When the height stops advancing after the file is consumed, treat it as a stall rather than a bad file. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> run peers, clock and folder permissions in that order.

If the stall happens right after you copy a wallet file back in, check the build first. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release</a> names the three files of the current release and their checksums.

## FAQ

### Why is bootstrap.dat ignored?

The name is not exactly bootstrap.dat, or a copy was placed while the client was running. Fix the name and restart the client.

### Does the client keep bootstrap.dat after use?

On Windows the client renames it to .old after it has read the file. That rename shows the file was consumed.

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
- [Clam Coin Wallet slow sync fixes](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md)
- [Clam Coin Wallet not syncing checks](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
