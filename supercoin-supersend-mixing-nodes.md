![SuperCoin SuperSend mixing nodes guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin SuperSend Trustless: How the Mixing Nodes Work

Random parts, random addresses, one equal network of nodes.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> to send a private SUPER payment from your own computer.

SuperSend belongs to the CoinJoin family of anonymous send technologies. Your wallet splits a payment into a few random parts and sends them to randomly chosen addresses in a cloud of decentralised mixing nodes. The nodes mix those coins with their own buffer and forward the same amount, in parts, to the destination. SuperSend Trustless is the multisig design where every node is equal.

<!-- ARTICLE-BODY-BEGIN -->

## The route a private payment takes

The wallet breaks the amount into random pieces, then sends each piece to a mixing node address. Those addresses are generated and refreshed at regular intervals, which makes the payment hard to trace. Each node blends the incoming coins with its own buffer and forwards the same amount onward in parts, so the recipient receives the total you sent. SuperSend arrived in version 2.1.2 and the clicks are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">how to send an anonymous SuperCoin payment</a>.

## From hosted nodes to SuperSend Trustless

The first mixing nodes were hosted by the SuperCoin developers. A later design called SuperSend Trustless is based on multisig, so every node is equal and none holds more information than the others. Beta testing of SuperSend Trustless on the main network began on 20 August 2014. The nodes run the same SuperCoin wallet software, configured for mixing.

## What the network sees

Other nodes can see that a mixing node received and forwarded coins. They cannot easily tie the parts back to your address and the recipient together, which is the point of the design. Your own records, the recipient and exchange accounts can still link you to the payment, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">SuperCoin introduction</a> makes clear about the wallet's limits.

## Before your first private send

Turn on Coin Control first, which the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-coin-control.md">Coin Control guide</a> covers, then tick SuperSend in the Send Coins tab.

Send a small test amount first, keep your wallet encrypted and backed up, and run the current version from <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a>.

## FAQ

### What is SuperSend Trustless?

A multisig-based version of SuperSend where every node is equal and none has more information than the others.

### Do the mixing nodes ever hold my coins?

They process the parts of your payment on the way to the recipient. Your wallet and keys stay on your computer.

### How many parts does a payment split into?

The wallet splits each payment into a few random parts before sending.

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
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-coin-control.md">Turn on Coin Control</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-tor-privacy.md">Use Tor with SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">What SuperCoin is</a>
