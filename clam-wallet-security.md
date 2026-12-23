![Clam Coin Wallet security guide](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet Security: Protect wallet.dat

The file is the wallet, so the copy is the whole defence.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Take files only from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page and keep wallet.dat off every network.

Clam Coin Wallet stores its keys in wallet.dat inside the data directory, and that file is the backup. Copy it to an offline medium, never send it to anyone, and treat every request for a key or a wallet file as an attempt to take your coins. The client never sends keys anywhere unless you copy the file yourself.

<!-- ARTICLE-BODY-BEGIN -->

## Where the keys live

wallet.dat sits in the data directory next to clam.conf and the chain data. Imported keys join the same file, so one copy protects every address in the wallet. There is no server copy and no keystore elsewhere, and the client needs no account or sign-in.

Make the copy before any change: before an update, an import or a move to another computer. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> show how to copy the file and where the copy belongs.

## The backup is a file, not a phrase

This client was built in the file-based tradition, so a twelve-word recovery phrase is not part of it. Any page that asks you to write down a phrase for CLAM describes a different wallet, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> page lists what this wallet does instead.

A passphrase is not a backup either. It locks a file you already have and cannot recreate a lost one. Keep a separate offline copy of wallet.dat.

## Requests to refuse every time

1. A request for your private key or wallet.dat, from anyone, for any reason.
2. A remote support session that wants to see a command that prints a key.
3. A repair service that asks you to upload the wallet file.
4. A build from a site that imitates this project.

A long-running digging service took the address and the private key and said on its own support page that users do need to trust it. Emptying the address first lowers what is at risk; it does not make sending a key safe. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md">CLAM claiming without sharing a key</a> page shows the local procedure that replaces it.

Keys that were already public are a second trap. In 2017 two holders imported keys that had been posted publicly and found the coins swept. Label imported addresses and never receive to them again.

## Staking keeps the wallet unlocked

The network selects only unlocked clients, so staking and locking are opposites, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> cover the trade: an unlocked wallet exposes its keys to whatever the machine runs. Stake on a computer you keep clean, or keep the wallet locked.

Verify the file you install from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a>. Those three files with their SHA-256 values are the only builds this project publishes.

## FAQ

### Are my keys ever sent off my computer?

No. The client signs transactions locally and stores keys in wallet.dat on your disk.

### Is a copy in a cloud folder a backup?

It is an extra copy that the provider also holds. Keep at least one copy on an offline medium you control.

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
- [Clam Coin Wallet seed phrase explained](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md)
- [Clam Coin Wallet unlock for staking steps](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
