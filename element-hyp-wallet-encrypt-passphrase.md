![Element HYP wallet encryption guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Encrypt Your Element HYP Wallet with a Passphrase

Use Encrypt Wallet to protect your coins with a passphrase you store offline.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


To encrypt your Element HYP wallet, install the current release, open Encrypt Wallet... in the wallet menu and set a passphrase of 10 or more random characters or eight or more words. Write the passphrase on paper and keep it away from the computer. If you lose it, the coins in the wallet are lost for good.

<!-- ARTICLE-BODY-BEGIN -->

## Set a passphrase with Encrypt Wallet

Start from the official release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">install the current Element HYP release</a> before you change wallet settings. In the wallet menu, choose Encrypt Wallet... and enter the passphrase when the wallet asks. The wallet then closes and tells you that earlier backups of the wallet file should be replaced with the new encrypted file. Your wallet.dat is now encrypted.

## Store the passphrase away from the computer

Write the passphrase on paper and keep it somewhere safe, away from the computer and away from the backups. The wallet warns that a lost passphrase means lost coins; nobody can reset it. Never type the passphrase into a web page, a chat, or a program that is not your wallet. A passphrase is for your wallet file, and it is not a seed phrase or a private key.

## Unlock for staking without opening sends

After encryption the wallet starts locked. Use Unlock Wallet For PoS... in the menu to unlock it for staking only, then enter your passphrase. On success the wallet shows "Proof of Stake has started." The guide to <a href="https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md">unlock an Element HYP wallet for staking</a> covers the menu steps in more detail. Your sending keys stay protected while the wallet stakes.

## Replace old backups after encryption

Make a fresh backup right after encryption with Backup Wallet... and store it on a second drive. The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md">back up Element HYP Wallet with Backup Wallet</a> explains how to check each copy. An encrypted wallet backup is encrypted too, so it only works together with the passphrase.

If the passphrase is already lost, the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-forgot-passphrase.md">when the Element HYP passphrase is forgotten</a> tells you the real options.

## FAQ

### What passphrase does the wallet accept?

The wallet asks for "10 or more random characters, or eight or more words". Choose a passphrase you do not use anywhere else.

### Can I remove encryption later?

The wallet menu lets you change a passphrase while you still know it. Make a fresh backup after any change to the passphrase or the encryption state.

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
- [unlock an Element HYP wallet for staking](https://github.com/element-hyp-network/element-hyp-staking-guide/blob/HEAD/element-hyp-wallet-staking-locked.md)
- [what to do when the Element HYP passphrase is forgotten](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-forgot-passphrase.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
