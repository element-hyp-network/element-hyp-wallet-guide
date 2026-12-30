![Element HYP antivirus flag guide](assets/element-hyp-wallet-guide-article-banner.png)

# Element HYP Wallet Antivirus Flag: What to Check

What a security warning means and how to confirm your file is the real one.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


When security software warns about the Element HYP wallet installer, do not ignore the warning and do not panic. First compare the SHA-256 value of the file with the value on the official release page. A match shows that you have the exact file the project published. A mismatch means the file is not the release file and must be deleted.

<!-- ARTICLE-BODY-BEGIN -->

## Why security software flags the Element HYP wallet

Security tools use reputation lists as well as file scanning. A new or rarely downloaded open-source wallet can sit on a warning list until enough clean downloads exist. A modified installer from a look-alike page can also trigger a warning. The warning alone does not tell you which case you have, so check the file itself.

## Check the SHA-256 value before you trust the file

Open the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">find the current Element HYP release</a> on the official account. Copy the SHA-256 value for your platform. Then compute the hash of your downloaded file and compare every character.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-verify-sha256.md">verify the Element HYP download checksum</a> gives the exact commands for Windows, macOS and Linux.

## What to do when a warning appears

When the hash matches the release, the file is the published release file, and you can choose to keep it. When the hash does not match, delete the file at once and get a fresh copy; the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> lists the three official file names. Never add an antivirus exclusion for an unconfirmed file.

The guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> covers altered installers and fake support offers.

## Protect your computer while you stake

Staking works best on a machine that stays on and connected, so keep that computer clean. Install only software you recognise, keep the operating system updated, and keep your wallet backups unplugged between uses. Encrypt the wallet with a passphrase before you leave it running for long periods.

## FAQ

### Is the Element HYP wallet safe to run after an antivirus warning?

Run it only after the SHA-256 value of your file matches the value on the official release page. A matching hash shows the file is the published release. If the values differ, delete the file and download it again from the release page.

### Can a real release file trigger a warning?

Yes. Reputation warnings can appear for a new file or a small open-source project even when the file matches the release. That is why the hash check comes first.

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
- [Element HYP wallet download page](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md)
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
