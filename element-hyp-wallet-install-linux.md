![Element HYP Linux install guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Install Element HYP Wallet on Linux

Unpack the official Linux zip, start the wallet and let it sync.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To install Element HYP Wallet on Linux, download `element-HYP-wallet-v2.0.0.2-linux.zip` from the v2.0.0.2 release, check its SHA-256 value, then unpack the archive into a folder and start the wallet program inside it. The install section below gives the exact command for the current release.

<!-- ARTICLE-BODY-BEGIN -->

## Confirm your Linux system meets the release

Release v2.0.0.2 targets Linux x64 on Ubuntu 20.04 or later, or an equivalent distribution. Check the full list on the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-system-requirements.md">Element HYP wallet system requirements</a>. Close any older wallet process before you install. If you have coins, copy your wallet.dat twice and keep one copy on another drive.

## Download and unpack the Linux zip

Open the official release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">get the current Element HYP release</a>. Save the zip file to a folder such as your Downloads folder.

Before you unpack it, use the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md">verify the Element HYP download checksum</a> to compare the SHA-256 value with the value on the release page.

## Start the desktop wallet on Linux

Unpack the archive in a folder you can keep, then start the wallet program from that folder. The section below holds the current command. The first launch downloads the blockchain and can take hours, so leave the wallet open. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">complete the Element HYP first sync</a> shows how to read the sync icon and block count.

## Find the Linux data folder

The wallet keeps its wallet.dat and Element.conf files in `~/.Element` on Linux. After the wallet starts, close it and copy the wallet.dat file to a second drive. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md">find the Element HYP wallet.dat location</a> lists the Windows, macOS and Linux paths side by side.

## FAQ

### What is inside the Linux zip file?

The Linux zip is the desktop wallet package for release v2.0.0.2. The section below unpacks the archive and starts the wallet from it; keep the unpacked folder in a place you can find again.

### Do I need root rights to run the Linux wallet?

No. Unpack the archive in your home folder and start the wallet as your normal user. Root rights are only needed if you choose to install system packages.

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
- [find the Element HYP wallet.dat location](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
