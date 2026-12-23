![SuperCoin support scam guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Support Scams: What Real Support Never Asks

Four requests that always mean someone wants your coins.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Install only <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> from this account.

No legitimate SuperCoin service asks for your passphrase, your private keys or your wallet file, and none asks for a payment to activate, unlock or synchronise a wallet. Real support points you to the guides and the release page. Anyone who contacts you first with an urgent problem, a "verification" step or a recovery offer is running a scam.

<!-- ARTICLE-BODY-BEGIN -->

## The four requests that prove a scam

- A request for your passphrase, private keys or wallet file.
- A request to open a remote session so a "technician" can fix the wallet.
- A payment in SUPER or any coin to unlock, activate or speed up your balance.
- An offer to recover a lost wallet, double your coins or stake on your behalf if you send coins first.

Any one of these is enough to end the conversation, and the details for each are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">how the SuperCoin wallet keeps keys safe</a>.

## Fake sites, fake downloads and copy wallets

Scammers copy the SuperCoin name, build a lookalike site and offer a "new" wallet. The real wallet is SuperCoin-Qt, published on the release page of this account. Check the file name and the SHA-256 value with the steps in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">how to verify a SuperCoin download</a>, and treat any other download site as hostile.

## Recovery offers and lost wallets

A lost wallet cannot be rebuilt from an address. If you kept your backup and your passphrase, the restore is your own job, and the steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-restore.md">restore a SuperCoin wallet from your backup</a>. If you did not keep them, no service can bring the coins back. Nobody who promises otherwise is telling you the truth.

## If you already shared something

Create a new encrypted wallet on a clean computer and move the remaining coins to it at once. Keep every message, address and transaction ID, and report the fraud to your local police. Get back to a safe wallet with <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the current SuperCoin wallet release</a> only.

## FAQ

### Will SuperCoin support ask for my passphrase?

No. Support never asks for your passphrase, private keys or wallet file.

### Someone offered to recover my coins for a fee. Is that real?

No. No service can recover a SuperCoin wallet without your own backup and passphrase.

### How do I report a fake SuperCoin site?

Keep the link and the messages, report the page to the host, and report the fraud to your local police.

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

- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">Verify the SuperCoin download</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-restore.md">Restore a SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/blob/HEAD/supercoin-wallet-safe.md">SuperCoin wallet safety</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-supersend-guide.md">SuperCoin SuperSend guide</a>
