![Element HYP name comparison guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP vs Hypra vs Hyperliquid: Which HYP Wallet Is Real

Tell the Element HYP wallet apart from other coins and apps with similar names.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP is a proof-of-stake coin, formerly HyperStake, with its own desktop wallet on Windows, macOS and Linux. Hypra is a different coin that also uses the ticker HYP, Hyperliquid is a different project with ticker HYPE, and "Element Wallet" apps in app stores are different products. The real Element HYP wallet comes only from the element-hyp-network release page.

<!-- ARTICLE-BODY-BEGIN -->

## Three different things called HYP or HYPE

Element HYP uses the ticker HYP and keeps the wallet in a local wallet.dat file. Hypra is a separate coin that also shows HYP on some sites. Hyperliquid is a separate project whose ticker is HYPE. Price and data sites sometimes mix these names, and search ads can point to the wrong product. Check the project name and the official release before you download anything.

## How to confirm you have Element HYP Wallet

Use the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">download the current Element HYP release</a> from the element-hyp-network account. The release contains `element-HYP-wallet-v2.0.0.2-windows.exe`, `element-HYP-wallet-v2.0.0.2-macos.dmg` and `element-HYP-wallet-v2.0.0.2-linux.zip`.

The <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> lists the same three names. Inside the app, the network parameters are X11 proof of stake with 90-second blocks, which is different from the other projects.

## App store Element Wallet apps are different products

Apps named "Element Wallet" in Google Play or the App Store are not this wallet. They use different code and different coins, and some have taken funds from users. Do not follow their recovery steps and do not send them your keys. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> lists fake apps, fake downloads and recovery offers.

## Why the name confusion costs people money

A holder who searches for HYP can find the wrong coin, the wrong exchange or a fake wallet. Exchanges that once listed HYP have closed, and some trackers show wrong supply or consensus data. Read the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md">Element HYP exchange list and safety</a> before you move coins, and keep your coins in the desktop wallet with a backup of wallet.dat.

## FAQ

### Is Element Wallet in the app store this wallet?

No. "Element Wallet" apps in app stores are separate products. The Element HYP wallet is the desktop release published on the element-hyp-network account.

### Is HyperStake the same coin as Element HYP?

Yes. Element HYP is the current name of the project formerly called HyperStake. The project describes it as the same protocol under a new name, not a hard fork or a swap, so an old wallet.dat still holds the way to your coins.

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

- [Element HYP wallet download page](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md)
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [Element HYP exchange list and safety](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
