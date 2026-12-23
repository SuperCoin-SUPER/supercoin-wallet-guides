![SuperCoin buy exchange guide](assets/supercoin-wallet-article-banner.png)

# Where to Buy SuperCoin and Move It to Your Wallet

Check the venue, buy SUPER, withdraw it to your own address.

## Downloads - v2.01.12

<p align="center"><a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`supercoin-wallet-v2.01.12-windows.exe`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`supercoin-wallet-v2.01.12-macos.dmg`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`supercoin-wallet-v2.01.12-linux.zip`](https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest/download/supercoin-wallet-v2.01.12-linux.zip) |


Set up <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the official SuperCoin wallet release</a> first, so the withdrawal address is ready.

SuperCoin (SUPER) has traded on exchanges since the public launch in June 2014, and listings change over time. Before you buy, check on the venue's own market list that SUPER is listed, that deposits and withdrawals are open, and what the trading and withdrawal fees are. Then withdraw the coins to an address from your own wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Check a venue in four questions

1. Does it list SUPER today? Only the venue's own market list counts.
2. Are deposits and withdrawals open? A coin can stay listed while transfers are paused.
3. What does it charge to trade and to withdraw? Read both fee pages before you buy.
4. Is it the real site? Type the address yourself rather than following a link from a message.

If a venue cannot answer all four, do not buy there. The site does not list or recommend particular exchanges, because a list goes out of date quickly.

## Move SUPER into your own wallet

Coins on an exchange are controlled by that exchange. To hold SUPER yourself, copy an address from the Receive tab of SuperCoin-Qt, withdraw a small test amount first, wait for it to arrive, then withdraw the rest. The address steps are in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-wallet-receive.md">how to receive SuperCoin</a>.

Only from your own wallet can you stake, as the <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-exchange-or-wallet.md">exchange or wallet comparison</a> explains.

## Why the venue matters after the purchase

An exchange can freeze an account, pause withdrawals or close a market. The coins you left there are not in your control, and staking does not run for you on an exchange balance. Keep only what you plan to trade on a venue, and keep the rest in your wallet where the keys are yours.

## Records for later

Save the date, amount, price and fees of each purchase and withdrawal, and keep the exchange confirmation email with your transaction IDs. The records that may matter for tax are listed in <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-tax.md">SuperCoin tax and the records to keep</a>.

Get the wallet from <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet/releases/latest">the latest SuperCoin-Qt release</a> and check the address before every withdrawal.

## FAQ

### Where can I buy SuperCoin?

On an exchange that lists SUPER on the day you trade, with deposits and withdrawals open. The project does not recommend specific venues.

### Can I buy SUPER from the wallet?

The wallet swaps SUPER for BTC or USDT. Buying with a card or a bank transfer happens on an exchange.

### How long does a withdrawal to the wallet take?

Once the exchange broadcasts the transaction, 3 confirmations take about one minute on average.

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
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-exchange-or-wallet.md">Exchange or SuperCoin wallet</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-staking-guides/blob/HEAD/supercoin-staking-guide.md">SuperCoin staking guide</a>
- <a href="https://github.com/SuperCoin-SUPER/supercoin-wallet-guides/blob/HEAD/supercoin-tax.md">SuperCoin tax records</a>
