![SuperCoin wallet not syncing fix guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Wallet Not Syncing: Fix Stuck Blockchain Download

Get the block count moving again with a few checks.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Run <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> first, then work through the checks below.

When SuperCoin Wallet stops at a block, the balance on screen is out of date and staking cannot start. Most stalls come from a wallet that was closed during the first sync, a connection that cannot reach peers, or a clock and system that need attention. Reopen the wallet on the current release, give it a stable connection and let it catch up.

<!-- ARTICLE-BODY-BEGIN -->

## First checks that clear most stalls

1. Close and reopen SuperCoin-Qt and watch the block count for a few minutes.
2. Check the connection. The wallet talks to peers on port 19390, so a firewall or a VPN that blocks outbound connections stops the sync. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports guide</a> shows what the wallet needs.
3. Make sure the computer did not go to sleep during the download. Sleep pauses the wallet and the sync with it.
4. Set the system clock to the correct time, then restart the wallet.

## Why the balance looks empty after a restart

A wallet that has not finished syncing shows only the blocks it has checked so far. Wait for the sync to complete, then open <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">how to receive SuperCoin</a> and confirm that the address matches the one you gave the payer. Confirmations arrive only after the wallet has the block that holds the payment.

## What happens to staking during a stall

Staking stops while the wallet is behind the chain, because the app cannot sign a valid block from an old chain view. Once the sync catches up and the wallet is unlocked for staking, the balance goes back to work. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-confirmations-time.md">SuperCoin confirmations guide</a> explains what the wallet is waiting for before a new block counts.

## Still stuck at one block

Stop the wallet, keep your wallet file and backup untouched, install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> over the old version, and start it again. Your coins sit in the wallet file, not in the chain copy, so reinstalling the program never puts them at risk.

## FAQ

### Why is my SuperCoin wallet not syncing?

Most often the app was closed mid-sync, the computer slept, or a firewall blocks port 19390. Reopen the wallet on the current release and check those three.

### Does a slow sync mean my coins are lost?

No. The chain copy is a local record of the network. Your balance returns when the sync finishes.

### Can I send coins while the wallet is syncing?

Wait for the sync to finish. Sending from a wallet that is behind the chain leads to errors and wasted time.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports explained</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">How to receive SuperCoin</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-confirmations-time.md">SuperCoin confirmations guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-install-update.md">Update SuperCoin Wallet</a>
