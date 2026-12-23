![Clam Coin Wallet guides and how-tos](assets/clam-coin-wallet-guides-hub-banner.png)

# Clam Coin Wallet Guides: Setup, Sync, Backup and Security

How-to guides for the desktop wallet that keeps keys in wallet.dat.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


> Every guide here assumes the current release from the download table above and a copy of wallet.dat before any change.

## What this guide set solves

Clam Coin Wallet runs on Windows, macOS and Linux and holds your CLAM keys in wallet.dat inside its data directory. This hub answers the problems that arrive before the wallet works: a download that will not run, a first sync that takes days, a block count that freezes, a connection count at zero, an import that ends with a file error and a password prompt that says the passphrase is wrong. Each page gives the short answer first, then the steps that get the client working, then the next check. The guides cover the desktop client only, because the desktop client is the whole wallet: no hosted account, no web wallet and no mobile build exist. Features are described as the current release ships them, and every fix starts with the installer from the release page of clam-desktop-wallet.

## Guides by need

### Download, install and update

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-download.md">Clam Coin Wallet download for every platform</a> - the three installers, the checksum column and the platform table in one place.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-windows-install.md">Clam Coin Wallet Windows installer</a> - run the .exe wizard, clear SmartScreen and start the client.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-macos-install.md">Clam Coin Wallet macOS install steps</a> - mount the disk image, copy the app to Applications and open it from there.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-linux-install.md">Clam Coin Wallet Linux package steps</a> - unpack the zip archive and start the program inside it.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-which-build.md">Clam Coin Wallet build comparison</a> - the current release beside the older 1.4.17 and 2.1.0 tags that forum posts still name.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-update.md">Clam Coin Wallet update steps</a> - copy wallet.dat, install the new release and put the copy back.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">Official Clam Coin Wallet download check</a> - match the version and the SHA-256 value against the release page.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-system-requirements.md">Clam Coin Wallet system requirements</a> - platform versions, 64-bit baseline and the disk space the chain needs.

### The first sync

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> - why the client replays every block since 2014 and what normal progress looks like.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md">Clam Coin Wallet slow sync fixes</a> - a bootstrap file, peers in clam.conf and the block height as the measure.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">Clam Coin Wallet bootstrap.dat guide</a> - the exact file name, the folder and the Windows rename to .old.

### Sync and peer faults

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> - peers first, then the clock, then the data directory.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> - firewall rules, one addnode host at a time and what zero peers does not mean.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md">Clam Coin Wallet orphan block stall fix</a> - the debug log pattern and the restart routine with one or two nodes.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing-after-import.md">Clam Coin Wallet post-import sync fix</a> - the rescan after an import and the stall that follows a conflicted spend.

### File and password errors

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> - read-only folder, full disk or security software, and what the error does not mean.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-passphrase-incorrect.md">Clam Coin Wallet passphrase fix after import</a> - the encrypted wallet report and the steps back to a known state.

### The wallet file, backups and moves

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> - the file is the wallet, and the four requests to refuse.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> - close the client, copy wallet.dat, date the copy.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-restore.md">Clam Coin Wallet restore steps</a> - install, close, copy the file back and let the chain arrive.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> - where wallet.dat, clam.conf and the chain live on each system.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-move-to-new-computer.md">Clam Coin Wallet computer move steps</a> - copy, install on the new machine, restore and sync.

### Questions about the client itself

- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> - why there is no twelve-word phrase and what this wallet uses instead.
- <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-mobile-app.md">Is there a Clam Coin Wallet mobile app</a> - the three desktop builds and why no phone version exists.

## Common problems and quick fixes

The block count does not move after launch. Watch the connection count first, because a client with zero peers cannot download anything, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> adds a host.

The height freezes with peers connected and the debug log fills with orphan entries. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md">Clam Coin Wallet orphan block stall fix</a> covers the restart routine that users reported as the workaround.

An import ends with a message about a wallet dump file. Fix the folder, the disk or the security software, then repeat the import with the original wallet.dat untouched.

A restored wallet opens with the wrong balance. Let the chain finish syncing, then run the address checks in the restore page before you conclude the copy is bad.

## Questions people ask

### Do I need this guide set if the wallet already runs?

Use it when something changes: a new computer, an update, a backup you have not made yet. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> are the page to read before any change.

### Which guide do I follow for a stuck sync?

Start with the not syncing checks, then move to the zero connections page when the peer count reads zero. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> run peers, clock and folder permissions in that order.

### Where are the checksums for other pages?

Every page in this hub uses the download table above and links to the release page of clam-desktop-wallet for the full SHA-256 table. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">official Clam Coin Wallet download check</a> explains the comparison.

### Can these guides fix a lost wallet file?

No. Without wallet.dat or a copy there is no key, and no service can recreate one. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> are how holders avoid that position.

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


## About and license

These guides describe Clam Coin Wallet, the desktop client published under the clamcoin-project account on GitHub. Download files come only from the release page of clam-desktop-wallet. The guides are documentation for the application and are provided under the MIT license.
