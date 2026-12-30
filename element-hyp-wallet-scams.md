![Element HYP wallet scam guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Scams: Fake Downloads and Recovery Services

How fake wallet files, fake support and recovery offers try to take your coins.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Scams around Element HYP follow a small number of patterns: a fake download page with an altered installer, a "recovery service" that asks for your wallet.dat or a fee, a fake support message, or a fake upgrade prompt that asks for secrets. The defense is simple: download only from the official release, never send wallet.dat, and treat every unsolicited offer of help as hostile.

<!-- ARTICLE-BODY-BEGIN -->

## Fake Element HYP download pages and altered installers

A fake page copies the name and look of the official wallet and serves a modified file. The file name can match the real release exactly, so check the content, not the name. Get your file from the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">open the current Element HYP release</a> on the element-hyp-network account.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md">verify the Element HYP download checksum</a> shows how to compare the SHA-256 value before you run anything.

The <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> lists the exact file names for release v2.0.0.2.

## Recovery services that ask for your wallet file

Any person or service that asks you to send wallet.dat, its passphrase or private keys is trying to take your coins. The file holds the private keys for your addresses; whoever has it can spend the coins. Nobody can recover a lost wallet.dat or a forgotten passphrase, including the project. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md">Element HYP wallet.dat recovery steps</a> explains what you can try safely on your own computer.

A warning from security software after you download a file is covered in the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-antivirus-flag.md">Element HYP wallet antivirus flag guide</a>.

## Fake support and fake upgrade messages

Real support never starts the conversation. Ignore messages that offer to fix your wallet, ask you to connect your wallet to a page, or ask you to enter a passphrase or key. There is no separate web login for Element HYP Wallet and no upgrade that needs your secrets. The steps to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md">encrypt your Element HYP wallet</a> happen inside the desktop program from the official release.

## What Element HYP will never ask you to do

The project will never ask for wallet.dat, your passphrase, private keys or remote access to your computer. It will never ask for a fee to unlock or recover coins. It will never send you a first message offering help. If a message asks for any of these things, stop and do not reply.

## FAQ

### What if I sent my wallet.dat or passphrase to someone?

Stop and do not send more files or money. Move any remaining coins to a new wallet on a clean computer, and keep copies of the messages, addresses and dates for a report to your local fraud service. Do not pay anyone who offers to get the coins back.

### Can Element HYP support recover a lost wallet?

No. The project cannot access your wallet and cannot restore a lost wallet.dat or a forgotten passphrase. Anyone who claims to do so is offering a scam.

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
- [verify the Element HYP download checksum](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md)
- [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md)
- [encrypt your Element HYP wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-encrypt-passphrase.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
