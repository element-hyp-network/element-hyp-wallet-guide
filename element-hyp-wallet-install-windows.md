![Element HYP Windows install guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Install Element HYP Wallet on Windows

Run the official Windows installer and start syncing your HYP wallet.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To install Element HYP Wallet on Windows, download `element-HYP-wallet-v2.0.0.2-windows.exe` from the v2.0.0.2 release, check its SHA-256 value, open the file and finish the setup steps. Then start the wallet and let it download the blockchain. The process takes a few minutes of clicking and hours of syncing.

<!-- ARTICLE-BODY-BEGIN -->

## Before you open the Windows installer

Close any older wallet program and let it shut down fully. Copy your existing wallet.dat twice if you already hold coins. Then open the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">get the current Element HYP release</a> from the official account. Save the exe to a folder you can find again, such as your Downloads folder.

## Run the Element HYP setup on Windows

Double-click the downloaded file. Windows may show a SmartScreen prompt for a new program; choose More info, then Run anyway, and finish the setup steps. Before you run it, you can use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md">verify the Element HYP download checksum</a> so you know the exe matches the release. Do not install from a file that fails that check.

## Finish the first launch

Open Element HYP Wallet from the Start menu. The first start downloads and checks the blockchain, which can take a long time, so leave the window open. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">complete the Element HYP first sync</a> explains what the icons and progress mean.

Your supported Windows version and disk needs are listed in the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-system-requirements.md">Element HYP wallet system requirements</a> for release v2.0.0.2.

## Keep the release current

When a newer release appears on the official account, close the wallet, copy your wallet.dat, and install the new exe the same way. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-update.md">update Element HYP Wallet safely</a> covers the backup and check steps. Your keys stay in your local wallet.dat file during the update.

## FAQ

### Why do I see a SmartScreen warning when I open the Windows installer?

Windows SmartScreen shows this prompt for new, unsigned or rarely downloaded programs. The check that matters is the SHA-256 value: compare it with the value on the release page before you choose Run anyway.

### Will the installer remove my old wallet?

No. The setup installs the program and leaves your wallet.dat file in its folder. Close the wallet before you start, and keep your backups on a second drive.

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

- [verify the Element HYP download checksum](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md)
- [complete the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
- [Element HYP wallet system requirements](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-system-requirements.md)
- [update Element HYP Wallet safely](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-update.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
