![Clam Coin Wallet Windows install guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Install Clam Coin Wallet on Windows

Run the .exe, finish the wizard and start the first sync.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Windows build of Clam Coin Wallet</a> installs from one .exe file and needs no extra runtime.

Install Clam Coin Wallet on Windows by running clam-coin-wallet-v2.1.1-windows.exe and finishing the setup steps. If Windows SmartScreen shows a warning for the downloaded file, choose More info and then Run anyway. After the window opens, leave the client running so it can sync the chain and create wallet.dat in your profile.

<!-- ARTICLE-BODY-BEGIN -->

## Before the wizard opens

Check the file name and the checksum first. The release page lists the SHA-256 value for the Windows file and a short command that computes the same value on your machine. When the two strings match, the download is complete and untouched.

Save the file in your Downloads folder and keep it there until the wallet runs. A partial download looks like a normal .exe and fails at the end of the wizard, which wastes more time than the checksum takes.

## Install and start the client

1. Double-click clam-coin-wallet-v2.1.1-windows.exe.
2. Choose More info and then Run anyway if SmartScreen appears.
3. Follow the setup steps and keep the default folder.
4. Start Clam Coin Wallet from the Start menu.
5. Let the client open and watch the block height in the status area.

The install itself takes seconds. The long job starts after it, because the client downloads and checks the chain from the first block in 2014. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">first Clam Coin Wallet sync guide</a> explains what counts as normal progress.

## Where Windows keeps your wallet file

On Windows the data directory sits inside your user profile. The client creates wallet.dat there after the first start, next to clam.conf and the block data. Close the client, open the folder and make a copy of wallet.dat on a drive you control. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet wallet.dat backup steps</a> show the full copy procedure, and the copy comes before any import or transfer.

Windows adds one more detail to remember. If you later place a bootstrap file in the data directory, the client renames it to .old once it has read the file. That rename is normal and means the file was used.

## Health checks after the install

Open the release page again whenever you want to compare your build with the current one. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet Windows release</a> is the only place that names the version and the file together.

If the window opens but the block count stays at zero, the network side needs a look. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> covers that case.

Your Windows version and hardware decide how fast the chain checks. A 64-bit Windows 10 build 1909 or later is the supported baseline, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-system-requirements.md">Clam Coin Wallet system requirements</a> list what each platform needs.

## FAQ

### Can I install Clam Coin Wallet on 32-bit Windows?

No. The current Windows build is 64-bit only, so a 32-bit system cannot run this installer.

### Does the installer need my private key?

Never. Setup asks for nothing but a folder. Clam Coin Wallet never asks for a private key, a seed phrase or wallet.dat.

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

- [Full Clam Coin Wallet download table](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md)
- [Clam Coin Wallet system requirements](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-system-requirements.md)
- [First Clam Coin Wallet sync guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md)
- [Download the current Windows release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
