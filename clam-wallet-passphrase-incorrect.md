![Clam Coin Wallet passphrase fix](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet Says the Passphrase Is Incorrect After Import

Rule out the file error, then the encrypted wallet case.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Use the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and keep your wallet.dat copy beside you.

When Clam Coin Wallet calls a correct passphrase incorrect right after an import, two causes cover the reports. One is an encrypted wallet on this client, where users with two encrypted wallets or a passphrase containing spaces saw the message after an import. The other is an import that failed at the file level and left the wallet locked in an odd state. Both are handled by keeping the pre-import copy.

<!-- ARTICLE-BODY-BEGIN -->

## First rule out the file level failure

A failed dump file write stops an import and can leave the wallet in a state where the next prompt behaves oddly. Check the message history for the dump file error, because it points at a folder the client cannot write. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> covers read-only folders, a full disk and security software holding the file.

When you see that error, close the client, fix the write problem and restore your pre-import copy before you try the import again. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> shows the console commands and the order to run them in.

## The encrypted wallet report

Two users in 2014 reported the client calling a correct passphrase incorrect immediately after an import. One had two encrypted wallets, the other a passphrase containing spaces. The second report is still open as an issue in the old tracker. Both reports share one habit that makes the situation recoverable: they kept the wallet file from before the import.

A passphrase is not a backup. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> explains why wallet.dat on an offline medium is the copy that restores access, while a passphrase only locks the file you already have.

## Get back to a known state

1. Close Clam Coin Wallet.
2. Put your pre-import wallet.dat back into the data directory.
3. Start the client and unlock it with the passphrase you have used before.
4. When it opens, run the import again one key at a time and wait for each rescan.

The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> carries the current build for your platform, and the checksum beside each file confirms the download is complete.

## FAQ

### Can I recover the wallet without the passphrase?

No. Without the passphrase the encrypted file stays locked, and no support conversation changes that.

### Should I remove the key after a failed import?

Only when you mean it. Removing a key is not reversible, so keep the copy and retry first.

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

- [Clam Coin Wallet dump file error fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md)
- [Clam Coin Wallet private key import guide](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
