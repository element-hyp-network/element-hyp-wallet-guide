![Element HYP first sync guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet First Sync: What to Expect

What the wallet downloads on first start and how to read its progress.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


On the first start, Element HYP Wallet downloads and checks the blockchain. This can take hours or days, and the balance stays incomplete until the sync finishes. Leave the wallet open and connected, read the sync icon at the bottom of the window, and compare your block count with the public explorer.

<!-- ARTICLE-BODY-BEGIN -->

## What the first sync does

The wallet must catch up with the chain before it can show your full balance or start staking. Hover over the sync icon at the bottom of the window: it reads "Catching up..." with the time of the last received block while it works, and "Up to date" when the wallet has caught up. A wallet that is behind the chain cannot stake.

## How long the Element HYP chain download takes

Expect hours to days for the first sync. The time depends on the age of the chain, your internet connection, your disk speed and the number of peers you reach. Open the release page to <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">start with the current Element HYP release</a>, because a recent version is the right base for a long sync. Avoid restarting the wallet every few minutes; each restart costs time.

## Read the sync icon and block count

Leave the wallet running and check the block count in the Debug console with `getblockcount`. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md">check the Element HYP block height</a> explains how to compare that number with the public explorer.

If the sync icon stays on "Catching up..." for days, work through the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md">fix Element HYP wallet not syncing</a> before you restart anything.

When the wallet has no peers at all, start with the <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md">no connections and peers fix</a> before you change other settings.

## When the balance appears

The balance becomes complete after the sync finds the transactions for your keys. Coins then need 8.8 days in the wallet before they can stake for the first time. If you already hold an older wallet, install the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-update.md">latest Element HYP wallet update</a> and let the chain finish before you judge the balance.

## FAQ

### Why is my balance zero while Element HYP is syncing?

The wallet has not found your transactions yet because it has not reached the blocks that contain them. Coins live on the blockchain, not in wallet.dat, so a zero balance during sync is expected.

### Can I close the wallet during the first sync?

You can close it, and the sync continues from where it stopped the next time you open it. Leave it open for long, uninterrupted periods to finish sooner.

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

- [check the Element HYP block height](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-block-height.md)
- [fix Element HYP wallet not syncing](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-not-syncing.md)
- [no connections and peers fix](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-no-connections.md)
- [latest Element HYP wallet update](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-update.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
