![Element HYP exchange withdrawal guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Move HYP from an Exchange to Your Element HYP Wallet

Get your wallet ready, test with a small amount and confirm the coins arrived.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To move HYP from an exchange to your own wallet, install release v2.0.0.2, let it sync, copy a receiving address from the wallet, open the exchange market yourself and check that HYP can be withdrawn, then send a small test amount first. Wait for the wallet to show the test coins before you send the rest.

<!-- ARTICLE-BODY-BEGIN -->

## Prepare your Element HYP wallet first

Install the official wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> and let it finish syncing. Copy a receiving address from the Receive tab and check it twice. Do not send coins to a wallet that is still syncing.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">complete the Element HYP first sync</a> explains how to read the sync icon.

## Send a test withdrawal first

On the exchange, open the HYP market page and confirm that deposits and withdrawals work. Read the withdrawal rules and any fee before you send. Use the guide to the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md">Element HYP exchange list and safety</a> to review the venue history. Send a small amount to your wallet address, then wait for it to arrive before you move the rest.

## Confirm the coins arrived

When the test amount shows in your wallet, send the remaining coins. The balance can take time to appear, and new coins need 8.8 days before they can stake for the first time. If the coins do not show after the exchange marks the withdrawal complete, check your address and the transaction on the public explorer.

## Keep the backup current

After the coins arrive, make a fresh copy of wallet.dat with Backup Wallet... and store it on a second drive. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> covers the menu steps.

You can also find the default data folder on your system in the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">locate the Element HYP wallet.dat file</a>.

## Keep exchange balances small

Leave only the coins you plan to trade on an exchange, and keep the rest in your own wallet. Use a strong, unique password and two-factor authentication on any exchange account. Nobody from this project will message you first to recommend an exchange or ask for your wallet file.

## FAQ

### How do I keep coins safe on an exchange?

Keep the balance low and short-lived, use two-factor authentication, check the deposit address and network before sending, and test with a small amount. Move the rest to your own wallet.

### What does the exchange withdrawal fee cover?

The venue sets its own withdrawal fee. Read the fee and the minimum withdrawal amount on the exchange page before you send, because the wallet receives the amount after the exchange fee.

<!-- ARTICLE-BODY-END -->

## How to install Element HYP

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe">element-HYP-wallet-v2.0.0.2-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d327cc9fc378d3ef8cef497423d4752b0e103c8e65d7b2c824d67aa9d2007a76`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg">element-HYP-wallet-v2.0.0.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `51e92be1e9a87597ebcc5c157a03ce4d17537d4e42d9f19720b0351429141554`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install:
1. Download <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip">element-HYP-wallet-v2.0.0.2-linux.zip</a>.
2. Extract the archive.
3. Open the extracted folder and start the Element HYP Wallet program inside it.

Check the download: run the command below and compare the result with `ae59e2c8e46dc47d9952cfcd93683e1220c8c7830df65fd2bba10a0c99e72b1a`.

```bash
sha256sum element-HYP-wallet-v2.0.0.2-linux.zip
```


## Related guides

- [complete the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [Element HYP exchange list and safety](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md)
- [back up Element HYP Wallet with Backup Wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md)
- [locate the Element HYP wallet.dat file](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
