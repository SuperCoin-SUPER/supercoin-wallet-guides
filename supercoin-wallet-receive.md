![SuperCoin wallet receive guide](assets/supercoin-wallet-article-banner.png)

# How to Receive SuperCoin to Your Wallet Address

Create an address, share it, and wait for confirmations.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> if you do not have the wallet open yet.

To receive SuperCoin, open the Receive tab in SuperCoin-Qt, copy the address the wallet shows, and give that address to the payer. A new address for each payment keeps your history tidy. Wait for 3 confirmations, about one minute on average, before you treat the payment as final.

<!-- ARTICLE-BODY-BEGIN -->

## The address the payer needs

SuperCoin has its own blockchain, so the address is a SuperCoin address and nothing else. If the payer is sending from an exchange, the network to choose is the SuperCoin network. The checks before you share an address are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-network-address.md">SuperCoin network and address checks</a>, and they catch the common mix-ups before money moves.

## Steps on the Receive tab

1. Open SuperCoin-Qt and wait until the synchronisation bar reaches the top.
2. Open the Receive tab, create a new address and copy it from the wallet, never from a note you typed earlier.
3. Send the address to the payer and ask for a small test amount first when the payment is large.
4. Watch the transaction history for the incoming entry and its confirmations.
5. Back up the wallet file again, because a new address changes what the backup should hold.

The save step is explained in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">how to back up the SuperCoin wallet</a>, and it takes less than a minute.

## Why every payment deserves a fresh address

One address can receive many payments, and the coins still arrive. A fresh address per payer keeps your transaction history easier to read and keeps your records for tax simpler. Keep the address inside the wallet rather than in chat history, where a copied address can be swapped by harmful software.

## When the payment does not show

A payment shows up once the wallet has synced past the block that holds it. If the sender shows a sent transaction and your wallet shows nothing, compare the transaction ID with the sender and use the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">current SuperCoin release</a> while you check.

## FAQ

### Where do I find my SuperCoin address?

In the Receive tab of SuperCoin-Qt. Copy it from the wallet, then paste it to the payer.

### Can I reuse one SuperCoin address?

Yes, an address keeps working. A new address per payment is still the better habit.

### How long does a payment take to arrive?

A transaction needs 3 confirmations, which take about one minute on average.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-network-address.md">SuperCoin network and address checks</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-backup.md">Back up the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-confirmations-time.md">SuperCoin confirmations guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>
