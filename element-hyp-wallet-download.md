![Element HYP wallet download guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Download for Windows, macOS and Linux

Get the official Element HYP desktop wallet release and check your file.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


The official Element HYP Wallet is release v2.0.0.2 on the element-hyp-network GitHub repository. It contains one file for Windows, one for macOS and one for Linux. Download the file for your system, check its SHA-256 value, then install it. The wallet is free, open source and keeps your keys on your own computer.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the right file from release v2.0.0.2

Release v2.0.0.2 has three installer files: `element-HYP-wallet-v2.0.0.2-windows.exe` for Windows, `element-HYP-wallet-v2.0.0.2-macos.dmg` for macOS and `element-HYP-wallet-v2.0.0.2-linux.zip` for Linux. Open the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">download the current Element HYP release</a> that matches your computer. There is no separate web login and no account to create.

## Download only from the official release

The release page on the element-hyp-network account is the only download source used by these guides. Messages, advertisements, videos and copied pages can point to altered files with the same name. Do not use a link that a stranger sends you. For step-by-step setup, follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-windows.md">install Element HYP on Windows</a> after your download completes.

## Check the file before you install

Each release file has a published SHA-256 value. Compare that value with the hash of the file you downloaded before you open it. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md">verify the Element HYP download checksum</a> gives the commands for Windows, macOS and Linux. A matching value confirms that your file is the exact file from the release.

## What to do after the download

On macOS, open the dmg file and follow the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-macos.md">install Element HYP on macOS</a> to drag the app to Applications. The app then opens from your Applications folder.

On Linux, the release is a zip archive; the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-linux.md">install Element HYP on Linux</a> covers unpacking it and starting the wallet. After installation, leave the wallet open while it downloads the chain.

## FAQ

### Is the Element HYP wallet free?

Yes. Element HYP Wallet is open-source software. You should never pay to download it, and nobody from the project will ask you for a fee to unlock your coins.

### What is the official Element HYP website?

The official home for the wallet files is the GitHub release page of the element-hyp-network account. The source code, README and release notes live in the same account.

### Is Element HYP official?

Yes. Element HYP is the official desktop wallet for Element (HYP), formerly HyperStake, and the release v2.0.0.2 is published on the official element-hyp-network account.

### Does Element HYP have an Android or mobile wallet?

The v2.0.0.2 release covers desktop computers only: Windows, macOS and Linux. This release has no Android or iOS file. Use the desktop wallet for full control of your wallet.dat file.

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

- [install Element HYP on Windows](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-windows.md)
- [install Element HYP on macOS](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-macos.md)
- [install Element HYP on Linux](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-install-linux.md)
- [verify the Element HYP download checksum](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
