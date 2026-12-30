![Element HYP wallet update guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Update Element HYP Wallet to v2.0.0.2

Back up wallet.dat, install the new release over the old one and check your balance.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To update Element HYP Wallet, close the old program, copy your wallet.dat file twice, download release v2.0.0.2 from the official account, install it and let the wallet sync. Your keys stay in wallet.dat, so a careful update keeps your coins safe. The current desktop release is v2.0.0.2.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you update Element HYP

Close the wallet completely and wait for the process to end. Copy wallet.dat to two places, with one copy on a different drive. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> shows the menu method and the manual copy. Keep the original wallet.dat untouched until you confirm the new version shows your coins.

## Install version 2.0.0.2 over your current wallet

Open the release page and <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">pick the Element HYP wallet download file</a> for your platform. Run the new installer the same way you installed the first copy. Windows shows the setup steps, macOS uses the dmg and Linux uses the zip. Do not delete your old data folder during this step.

When the new version is installed, open the official release page again to <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">confirm the current Element HYP release</a> and the file names you used. The release name is "Element (HYP) Wallet v2.0.0.2" and it contains one file for each desktop platform.

## Check balance and sync after updating

Start the wallet and let it finish syncing. The balance can look low or zero until the sync catches up. Hover over the sync icon and wait for "Up to date", then compare your addresses and balance with what the old wallet showed. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">finish the Element HYP first sync</a> explains the icon messages. If transactions are missing after the sync, start the wallet once with the `-rescan` option.

## Coming from HyperStake 1.1.x

HyperStake kept its files in a folder named HyperStake; Element HYP uses a folder named Element. A fresh install can therefore open a new, empty wallet. Follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md">upgrade from HyperStake to Element HYP</a> to place a copy of your old wallet.dat in the Element folder. Keep the old HyperStake folder and your backups in place.

## FAQ

### What is new in Element HYP wallet v2.0.0.2?

Release v2.0.0.2 is the current official desktop release. It provides the Windows exe, macOS dmg and Linux zip under the release name "Element (HYP) Wallet v2.0.0.2", published on the element-hyp-network account.

### Do I need to remove the old wallet before installing v2.0.0.2?

No. Close the old wallet, keep its folder and your backups, and install the new release. Removing the old folder or wallet.dat is never needed for the update.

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

- [back up Element HYP Wallet with Backup Wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md)
- [pick the Element HYP wallet download file](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md)
- [finish the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [upgrade from HyperStake to Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
