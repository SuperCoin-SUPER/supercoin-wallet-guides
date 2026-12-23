![SuperCoin Tor privacy guide](assets/supercoin-wallet-article-banner.png)

# How to Use Tor With SuperCoin Wallet

Hide your IP address from other nodes while the wallet syncs and stakes.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Get <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a>, which includes the Tor connection option.

SuperCoin-Qt includes an option to connect through the Tor network. Tor hides your computer's IP address from the other nodes the wallet talks to. SuperSend protects the payment on the blockchain; Tor protects the network connection. Use both for a private payment, and use Tor alone when you only want your connection hidden.

<!-- ARTICLE-BODY-BEGIN -->

## What Tor adds to SuperSend

SuperSend breaks the on-chain link between sender and recipient. Tor sits under the wallet and hides where the connection comes from. Together they cover two different views: the blockchain view and the network view. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a> shows where the anonymous send tick sits.

## Turn on the Tor connection

Open the settings in SuperCoin-Qt and enable the Tor connection option, then restart the wallet so it opens its peer connections through Tor. Sync takes longer over Tor, because Tor routes traffic through several relays. Keep the wallet connected until the block count catches up, and if the connection stalls, the checks in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports explained</a> still apply.

## What Tor does not do

Tor does not hide your balance, your addresses or your records from you, and it does not make a payment legal where it would not be. Your own notes, the recipient and exchange accounts can still link you to a payment. The key and backup rules stay the same, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety guide</a> sets out.

## Privacy on your own machine

Keep the computer updated, use the wallet from a clean system, and never paste your wallet file or passphrase into a website or chat that offers extra privacy. Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and turn on Tor before your first private payment.

## FAQ

### Can I use Tor with SuperCoin?

Yes. The SuperCoin client includes an option to connect through the Tor network.

### Does Tor hide my payment on the blockchain?

No. Tor hides your IP address from other nodes. SuperSend hides the on-chain link.

### Will Tor slow the wallet down?

Yes, sync and peer connections take longer through Tor relays.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports explained</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-coin-control.md">Turn on Coin Control</a>
