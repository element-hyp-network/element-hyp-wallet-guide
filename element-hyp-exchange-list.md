![Element HYP exchange safety guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Exchange List: Past Venues and Safety

Which venues the project named in the past and how to keep your coins safe.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


The project names several past trade venues for HYP: Xeggex, SouthXchange, FreiXLite, Garlix, CRATEX and AltMarkets. Public reports say Xeggex was hacked in February 2025 and announced closure and bankruptcy in June 2025, and SouthXchange announced a wind-down for 15 January 2024. This project does not name an active market and does not recommend an exchange.

<!-- ARTICLE-BODY-BEGIN -->

## Exchanges named by the project in the past

The old trade page listed Xeggex as the most active venue, with pairs against Bitcoin and Dogecoin. SouthXchange also traded HYP. FreiXLite and Garlix were announced in 2022, AltMarkets in 2021, and CRATEX appeared on the old page. These were small exchanges, and small exchanges can fail, freeze withdrawals or close. A past listing is not a promise that a venue works today.

## Xeggex and SouthXchange status

Public reports say Xeggex was hacked in February 2025 and then announced its closure and bankruptcy in June 2025. A later attempt to reappear in 2026 has been treated with suspicion. SouthXchange announced a wind-down for 15 January 2024. Do not send coins to either venue. When you move coins yourself, use the steps to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-move-coins-from-exchange.md">move HYP from an exchange to your wallet</a> only after you have opened the market and checked the withdrawal rules.

## Why price and data sites disagree

Price and data sites can fill in popular exchange names automatically and describe places that do not trade HYP. Some show different circulating supplies, a wrong consensus type or an old yield figure. When a tracker and an exchange page disagree, trust the exchange's own market page, and when neither shows a market, treat the coin as not tradable there. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-still-active.md">check if Element HYP is still active</a> shows the checks you can run yourself.

## Keep coins in your own Element HYP wallet

The strongest protection is to keep coins out of exchanges. A desktop wallet that you control, with a backup of wallet.dat on another drive, cannot be frozen by a venue. Install the official wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP release</a> on the element-hyp-network account.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> covers fake support messages that target people after a venue closes.

## FAQ

### Can I trust exchange listings and price sites for HYP?

Open the exchange market page yourself and check that HYP can be traded there today. If the exchange shows no market, treat the coin as not tradable there, whatever another site says.

### Does Element HYP recommend an exchange?

No. This project does not recommend a venue, show prices, promise listings or give trading advice. Keep coins you are not trading in your own wallet.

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

- [move HYP from an exchange to your wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-move-coins-from-exchange.md)
- [check if Element HYP is still active](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-still-active.md)
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
