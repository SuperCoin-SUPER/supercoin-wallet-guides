![SuperCoin network and address checks guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Network and Address Checks Before You Send

One chain, one address type, five checks that prevent loss.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> and keep the checks below next to your screen.

SuperCoin has its own blockchain and its own address format. Send SUPER only to a SuperCoin address, and if an exchange asks you to pick a network for SUPER, choose the SuperCoin network. The checks in this guide take a few seconds and prevent the expensive mistakes: a mistyped address, a paste swap and a send to the wrong chain.

<!-- ARTICLE-BODY-BEGIN -->

## One chain, not a token

SUPER is the coin of the SuperCoin chain. It is not a token on another network, so there is no contract address to add to a third-party wallet and no chain selector with several options. A wallet that offers to hold SUPER on a different network is holding something else. The wallet that creates your addresses is described in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-desktop-wallet.md">the SuperCoin desktop wallet guide</a>.

## The five checks before every transfer

1. Copy the address from the receiving wallet. Do not type it by hand.
2. Compare the first and the last characters with the address you were given.
3. Confirm that the venue or wallet sends SUPER on the SuperCoin network.
4. Send a small test amount first and wait for it to arrive.
5. Send the rest only after the test arrives.

For an incoming payment, the address comes from the Receive tab, and the steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">how to receive SuperCoin</a>.

## What to do when an address looks wrong

Paste the address into a plain text view and check it against the original. Harmful software can swap a clipboard address between copy and paste, which is why the last check is always a visual one. If the address does not match, do not send. The steps after a wrong send are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-send-wrong-address.md">sent SUPER to the wrong address</a>.

## Network settings in the wallet

The wallet talks to peers on port 19390 and takes local commands on port 19391. You never need to open a port to send or receive SUPER. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports guide</a> explains both, and keeping port 19391 local is part of keeping the wallet safe.

Install <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> so your wallet uses the current address handling.

## FAQ

### Which network do I choose for SUPER on an exchange?

The SuperCoin network. SUPER is the native coin of its own chain and is not a token on any other network.

### Can I send SUPER to a Bitcoin or Solana address?

No. A SuperCoin address is a different format, and coins sent to another chain's address cannot be recovered by the receiver.

### How many characters should I check?

Check the first and the last characters, and compare the whole string when the amount is large.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">How to receive SuperCoin</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-send-wrong-address.md">Sent SUPER to the wrong address</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports explained</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-what-is.md">What SuperCoin is</a>
