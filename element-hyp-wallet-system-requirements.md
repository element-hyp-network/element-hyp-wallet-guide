![Element HYP wallet requirements guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet System Requirements

Which desktop systems the official release supports and what the wallet needs.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Element HYP Wallet v2.0.0.2 runs on 64-bit Windows 10 (1909) or later, macOS 12 or later, and Linux x64 on Ubuntu 20.04 or later or an equivalent distribution. You also need enough free disk space for the blockchain and an internet connection. The wallet has no account and keeps your keys in a local file.

<!-- ARTICLE-BODY-BEGIN -->

## Supported operating systems

The release page lists three desktop platforms. Windows needs Windows 10 (1909) or later, 64-bit. macOS needs macOS 12 or later. Linux needs an x64 system on Ubuntu 20.04 or later, or an equivalent distribution. Open the release page to <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">get the current Element HYP release</a> for the system you use. If your computer runs a different version, update the operating system first.

## Disk space and first sync

The wallet downloads and checks the full blockchain on first start. This needs enough free disk space for the chain and a stable internet connection; the first sync can run for hours or days. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md">complete the Element HYP first sync</a> explains what to expect and how to read the progress icons. Choose a desktop computer that can stay on and connected for long periods, because staking needs the wallet online.

## Which installer matches your system

Windows users run the exe from the release; the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-windows.md">install Element HYP on Windows</a> walks through the setup. The Windows file is listed on the release page.

Mac users open the dmg; follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-macos.md">install Element HYP on macOS</a> to move the app to Applications. The Mac build needs macOS 12 or later.

Linux users unpack the zip; follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-linux.md">install Element HYP on Linux</a> from a folder you keep. The Linux release is a zip archive.

The <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> lists all three file names for release v2.0.0.2.

## Systems that are not supported

The v2.0.0.2 release ships desktop files for Windows, macOS and Linux only. It has no file for phones, tablets or single-board computers. Use a supported desktop system for the official wallet. A computer that runs the wallet needs to stay connected for staking.

## FAQ

### Can I run Element HYP wallet on a Raspberry Pi?

The v2.0.0.2 release lists no build for a Raspberry Pi or other ARM board. The supported files are Windows, macOS and Linux desktop packages, so use a supported desktop computer for the official wallet.

### How much free disk space does the first sync need?

Plan for enough space for the full blockchain in addition to your operating system and other files. Exact usage depends on the chain size at the time of sync, so check free space before you start the first sync.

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
- [install Element HYP on Windows](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-windows.md)
- [install Element HYP on macOS](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-macos.md)
- [install Element HYP on Linux](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-linux.md)
- [complete the Element HYP first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md)
