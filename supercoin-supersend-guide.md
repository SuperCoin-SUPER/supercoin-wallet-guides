![SuperCoin SuperSend anonymous payment guide](assets/supercoin-wallet-article-banner.png)

# How to Send an Anonymous SuperCoin Payment With SuperSend

Five clicks between a public send and a private one.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Use <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a>, which carries SuperSend.

SuperSend is the anonymous transaction feature in SuperCoin-Qt, added in version 2.1.2. It routes a payment through decentralised mixing nodes so the link between your address and the recipient is hard to trace. Turn on Coin Control, tick SuperSend in the Send Coins tab, check the address and confirm. Your own records still matter.

<!-- ARTICLE-BODY-BEGIN -->

## What SuperSend changes about a payment

A normal SuperCoin transaction is public: anyone can see which address sent coins to which. SuperSend splits the amount into a few random parts and sends them through randomly chosen addresses in a cloud of mixing nodes. The nodes blend the incoming coins with their own buffer and forward the same amount, in parts, to the destination. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-mixing-nodes.md">SuperSend Trustless and mixing node guide</a> explains how the nodes work.

## Send with SuperSend, step by step

1. Update to the current release and let the wallet finish syncing.
2. Open Settings, then Options, then the Display tab and tick Display Coin Control Features. The walkthrough is in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-coin-control.md">turn on Coin Control in SuperCoin-Qt</a>.
3. In the Send Coins tab, tick the SuperSend (anonymous send) box in the Coin Control area.
4. Paste the recipient address and check the first and last characters.
5. Review the amount and confirm the payment.

## What SuperSend does not hide

SuperSend makes a payment harder to trace on the blockchain. It does not hide your computer from the internet, and it does not change the tax rules or your own record keeping. Your notes, the recipient's records and exchange accounts can still link you to a payment. For network privacy, add the Tor connection described in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-tor-privacy.md">how to use Tor with SuperCoin wallet</a>.

## When a normal payment is better

Businesses often need a public record to match a payment to an invoice. A standard transaction gives them that, and SuperSend is optional per payment. Send a small test amount first, keep the wallet encrypted and backed up, and install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> before your first private send.

## FAQ

### What is SuperSend?

SuperSend is SuperCoin's CoinJoin-style anonymous send, added in version 2.1.2.

### Is SuperSend on by default?

No. You tick SuperSend (anonymous send) in the Coin Control area for each payment you want private.

### Do I still pay tax on a SuperSend payment?

Yes. An anonymous transaction is still a payment, so record it like any other.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-coin-control.md">Turn on Coin Control</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-mixing-nodes.md">SuperSend mixing nodes</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-tor-privacy.md">Use Tor with SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
