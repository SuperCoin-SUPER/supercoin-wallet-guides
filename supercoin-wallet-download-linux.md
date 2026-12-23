![SuperCoin wallet download Linux guide](assets/supercoin-wallet-article-banner.png)

# SuperCoin Wallet Download for Linux: Run the ZIP Release

Unpack the Linux release, launch SuperCoin-Qt, and let it sync.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Download <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the Linux ZIP package on the SuperCoin release page</a> and follow the steps below.

The Linux version of SuperCoin Wallet is a ZIP package, supercoin-wallet-v2.01.12-linux.zip, for 64-bit Linux systems such as Ubuntu 20.04 or later. Unpack it, run the supercoin-wallet launch file inside the folder, then let the wallet sync, encrypt it and back up the wallet file.

<!-- ARTICLE-BODY-BEGIN -->

## Unpack and launch

The package holds the SuperCoin-Qt program and the files it needs. Extract the archive into a folder you control, open that folder and start the supercoin-wallet file inside it. The wallet creates its data directory in your home folder on first run and starts downloading the SuperCoin blockchain. A wallet that is still downloading blocks cannot show the right balance yet, and the fixes in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a> apply on Linux too.

## Linux setup checklist

1. Download supercoin-wallet-v2.01.12-linux.zip from the release page.
2. Compare the SHA-256 value of the archive as described in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">how to verify a SuperCoin download</a>.
3. Extract the archive and keep the extracted folder in a place you will remember.
4. Start the launch file from inside the extracted folder and wait for the sync to finish.
5. Encrypt the wallet, then use Backup Wallet and copy the backup to offline storage.

## Network ports on Linux

SuperCoin uses port 19390 for peer connections and port 19391 for local RPC commands. Both stay on your machine unless you change them. If a firewall blocks outbound connections or port 19390, the wallet keeps trying without making progress, which the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-ports.md">SuperCoin wallet ports guide</a> explains. Keep port 19391 local at all times.

## Staying on the current release

Wait for the sync to finish before you treat a balance or a stake as current. When a new release is published, back up your wallet file, extract the new archive and start the new launch file. The <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">current SuperCoin release</a> is always the source of the archive and its checksum.

## FAQ

### What is the Linux file called?

The package is supercoin-wallet-v2.01.12-linux.zip, and the program inside it is the supercoin-wallet launch file.

### Do I need root rights to run the wallet?

No. Extract the archive into your home folder and start it as your normal user.

### Will my wallet file work after a reinstall on Linux?

Yes. Your wallet file lives in your home folder, separate from the extracted program folder.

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
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-verify-download.md">Verify the SuperCoin download</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-encrypt.md">Encrypt the SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-not-syncing.md">SuperCoin wallet not syncing</a>
