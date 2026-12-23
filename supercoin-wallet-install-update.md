![SuperCoin wallet update guide](assets/supercoin-wallet-article-banner.png)

# How to Update SuperCoin Wallet and Keep Your Coins

Back up the wallet file, install the new release, check the balance.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Get <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> before you change anything on your computer.

To update SuperCoin Wallet, back up the wallet file first, close the old wallet, install the new release over it, and open it. Your existing wallet file loads with the new version and keeps your balance, addresses and staking status. Version 2.01.12 is the release to install on Windows, macOS and Linux.

<!-- ARTICLE-BODY-BEGIN -->

## Why version 2.1.2 still matters

Version 2.1.2, released in August 2014, is the release that added anonymous SuperSend transactions and moved the network to pure Proof-of-Stake. Every later version, including the current v2.01.12, builds on that wallet. If you are on a build from before 2.1.2, an update gives you SuperSend, staking on the pure PoS chain and the swap from SUPER to BTC or USDT.

## Update checklist

1. Open Backup Wallet and save a fresh copy of the wallet file. The steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">how to back up the SuperCoin wallet</a>.
2. Close SuperCoin-Qt completely, including the tray icon, so the wallet file is not in use.
3. Download the new release from the release page and check its SHA-256 value.
4. Install the new version over the old one and open it.
5. Wait for the wallet to synchronise, then confirm that your balance and any stake are visible.

If you already replaced the wallet or moved to a new computer, the steps in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-restore.md">how to restore a SuperCoin wallet</a> load your backup into the new installation instead.

## After the update starts

The first launch after an update can take a while, because the wallet rechecks its chain copy. If the block count sits still, the procedure in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing fixes</a> covers the usual causes. Keep the backup you made in step 1 until the wallet shows your full balance and your staking status is normal again.

## Rollback and old installers

Only install a release you downloaded from the official release page, never an installer kept in a downloads folder or sent in a message. Older wallet files open in the current version, so you rarely need to go back. When in doubt, use <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and keep your backup safe.

## FAQ

### Will an update delete my coins?

No. Your keys stay in the wallet file, and the new version opens that same file.

### Do I need to remove the old version?

No. Install the new release over the old one after you close it and back up.

### What changed in version 2.1.2?

Version 2.1.2 added anonymous SuperSend transactions and moved the network to pure Proof-of-Stake.

<!-- ARTICLE-BODY-END -->

## How to install SuperCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe">supercoin-wallet-v2.01.12-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `99c2a3e050cdaedec00e7782bb59eb442e5edd89fa7c348e1aae76988a896c15`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg">supercoin-wallet-v2.01.12-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `3435a5f44e96419b9dc03d85269b4ab6dfa04ae6da007498fa0a37079acd5d31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip && unzip -o app.zip && chmod +x supercoin-wallet && ./supercoin-wallet
```

Manual install:
1. Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip">supercoin-wallet-v2.01.12-linux.zip</a>.
2. Extract the archive.
3. Run `supercoin-wallet`.

Check the download: run the command below and compare the result with `ecf6d8bb8cc666110f1c34ed128225b21ef6cd1766907901442a368265fbf585`.

```bash
sha256sum app.zip
```


## Related guides

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">Back up the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-restore.md">Restore a SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a>
