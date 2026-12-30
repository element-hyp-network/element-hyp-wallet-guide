![Element HYP project status guide](assets/element-hyp-wallet-guide-article-banner.png)

# Is Element HYP Still Active? How to Check the Project

Use the chain, the release and your own wallet to answer the question.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP is an active proof-of-stake network with a maintained desktop wallet. You can check it yourself in a few minutes: read your wallet's block count, compare it with the public explorer, look at the official release page and the repository, and check where HYP trades. This guide shows each check and what the result means.

<!-- ARTICLE-BODY-BEGIN -->

## Check the chain with your own wallet

Open Element HYP Wallet from the <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">current Element HYP desktop release</a> and let it sync. Open Debug in the menu and type `getblockcount`, then compare the answer with the block height on the public cryptoID explorer.

Blocks arrive about every 90 seconds, which is roughly 960 blocks a day. A block count that keeps rising means the chain is producing blocks. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md">check Element HYP block height and peers</a> gives the full method for both checks.

## Look at the release and the repository

The official release v2.0.0.2 is published on the element-hyp-network account, together with the source code and README. The repository README gives the network parameters: X11 proof of stake, 90-second blocks, 1 MB block size, 8.8 to 30 days stake maturity and a maximum stake reward of 1,000 HYP per block. The code in the repository was last changed on 6 September 2024. A code date is not a release; use the files on the release page for your wallet.

## Check markets and community channels

Old trade venues named by the project include Xeggex, SouthXchange, FreiXLite, Garlix, CRATEX and AltMarkets. Public reports say Xeggex was hacked in February 2025 and announced closure and bankruptcy in June 2025, and SouthXchange announced a wind-down for 15 January 2024. The guide to the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md">Element HYP exchange list and safety</a> explains what that means for holders. No active market is promised by this project.

## Check names that look like Element HYP

Element HYP is not Hypra, not Hyperliquid and not the "Element Wallet" apps in app stores. Hypra is a different coin that also uses the ticker HYP; Hyperliquid uses HYPE; those app-store wallets are different products. The comparison of <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-vs-hypra-hyperliquid.md">Element HYP, Hypra and Hyperliquid</a> shows how to tell them apart.

## Use the official download page

When a friend or forum post links to a wallet file, compare it with the file names on the release page. The <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> lists the three v2.0.0.2 files. A file from any other page is not part of the official release.

## FAQ

### Who runs Element HYP?

Element HYP is published under the element-hyp-network GitHub account, with the wallet code, README and release notes open to read. Project announcements and files come from the same account.

### Is Element HYP a scam?

Element HYP is an open-source proof-of-stake project with a public codebase and release. Judge it on what you can see: the block count, the release files you can verify, and the code in the repository.

### Is Element HYP legit?

Check three things for yourself: the chain produces blocks, the release files match their SHA-256 values, and your wallet keys stay on your own computer. Those facts are stronger than any opinion in a forum thread.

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

- [check Element HYP block height and peers](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md)
- [Element HYP exchange list and safety](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-exchange-list.md)
- [Element HYP, Hypra and Hyperliquid](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-vs-hypra-hyperliquid.md)
- [Element HYP wallet download page](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
