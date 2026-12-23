![Clam Coin Wallet zero connections fix](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet 0 Connections: How to Add Working Peers

Give the client one reachable peer and the block count starts again.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Check the build on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page before you change any network setting.

A Clam Coin Wallet 0 connections reading means the client has no peer to talk to, so no blocks arrive. The usual causes are a firewall or router blocking the port, a peer list that no longer resolves and a clam.conf without usable addnode lines. Your coins and keys are unaffected while the count stays at zero.

<!-- ARTICLE-BODY-BEGIN -->

## What zero peers actually means

The client has keys and a balance in wallet.dat no matter how the network looks. With no peers it simply cannot see the chain, so the block height does not move. That is a network problem rather than a wallet problem, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> start from the same count for that reason.

Check the machine first. A VPN, a proxy or a captive portal blocks the client while a browser still appears to work. Then check security software: if it blocked or quarantined the client, leave protections on and read that vendor's guidance before you continue.

## Let the client through the firewall

On Windows, allow Clam Coin Wallet through the firewall when the system asks, and inspect the rules if it was blocked the first time. On a home router the client connects out without any port forwarding, and forwarding only helps when you want to accept incoming peers.

On a work or campus network the port can be closed. That is not something to work around, and a different network settles the question in minutes.

## Add one host on purpose

1. Close the client completely.
2. Open clam.conf in the data directory with a text editor.
3. Add one line with the addnode option and the host you trust.
4. Save the file, start the client and watch the connection count for a minute or two.
5. If the count stays at zero, try one other host from a source you trust.

One host at a time keeps the result readable. A list of twenty hosts from unknown sources cannot tell you which one worked, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md">Clam Coin Wallet slow sync fixes</a> pick up from the moment the count rises.

Peer addresses posted on a forum are snapshots rather than services. The ones in this project's history aged badly: one list went stale when an explorer site died, a seeder restarted in 2017, and a list posted in March 2025 has not been verified since. Treat any list as a starting point and confirm the count afterwards.

When peers return, the client starts downloading and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">Clam Coin Wallet bootstrap.dat guide</a> can cut the waiting time.

If the count returns and the height still freezes, the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md">Clam Coin Wallet orphan block stall fix</a> covers that case.

Confirm your version on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> before you change more settings.

## FAQ

### Do I need port forwarding to connect?

No. Outgoing connections work without forwarding. Forwarding only helps accept incoming peers.

### Does zero connections mean my coins are gone?

No. The keys and balance sit in wallet.dat on your disk. The client only lacks a view of the chain.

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
- [Clam Coin Wallet slow sync fixes](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md)
- [Clam Coin Wallet bootstrap.dat guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
