![SuperCoin wallet download Windows guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Wallet Download for Windows: Setup Steps

Install SuperCoin-Qt on Windows, encrypt it, and let it sync.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the Windows installer on the SuperCoin release page</a> and run the checklist below.

The Windows version of SuperCoin Wallet is one installer file, supercoin-wallet-v2.01.12-windows.exe, published on the official release page. Install it, let the wallet download the blockchain, then encrypt the wallet and back up the wallet file before you receive any SUPER.

<!-- ARTICLE-BODY-BEGIN -->

## What the Windows installer contains

The installer sets up SuperCoin-Qt on a 64-bit Windows computer. When the app opens for the first time it creates a wallet file in your user profile and starts downloading the SuperCoin blockchain. That download has to finish before balances, sending and staking behave correctly. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing fixes</a> cover the case where the block count stops moving.

## Setup checklist for Windows

1. Open the release page and download supercoin-wallet-v2.01.12-windows.exe.
2. Compare the SHA-256 of the saved file with the value on the release page, using the steps in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">how to verify a SuperCoin download</a>.
3. Run the installer and finish the setup steps. If Windows shows a SmartScreen prompt, choose More info and then Run anyway.
4. Open SuperCoin-Qt and wait until the synchronisation bar reaches the top.
5. Open Encrypt Wallet, set a long passphrase, then open Backup Wallet and copy the backup to a USB drive kept offline.

## The first session after setup

Keep the wallet open until the chain is fully synced before you share an address from the Receive tab. A payment that arrives during the first sync will show up once the wallet catches up to the block that contains it. When the next version is published, the steps in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-install-update.md">how to update SuperCoin Wallet</a> take you from the old version to the new one without losing the wallet file.

## If Windows will not open the wallet

Most first-run problems come from a wallet that was closed during the initial sync or from security software blocking the app. Reopen the wallet, leave it connected, and if it still stops at a block, use <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> instead of an older installer you kept on disk.

## FAQ

### Which file do I download for Windows?

The Windows installer, supercoin-wallet-v2.01.12-windows.exe. It is listed on the release page with its SHA-256 value.

### Do I need to uninstall an old version first?

No. Close the old wallet, keep a backup of the wallet file, then install the new release over it.

### Does the Windows wallet stake?

Yes, while the app is open, unlocked for staking and synced with the network.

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
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-install-update.md">Update SuperCoin Wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">Encrypt the SuperCoin wallet</a>
