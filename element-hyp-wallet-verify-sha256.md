![Element HYP download checksum guide](assets/element-hyp-wallet-guide-article-banner.png)

# How to Verify the Element HYP Wallet SHA-256 Checksum

Compare the hash of your download with the value on the official release.

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


Every Element HYP Wallet release file has a published SHA-256 value. Open the release page, copy the value for your file, compute the hash of the file you downloaded with a local command, and compare the two strings. A match confirms that the file is the exact file the project published.

<!-- ARTICLE-BODY-BEGIN -->

## Why the SHA-256 check matters

A file name on its own proves nothing: any copy can carry the same name. The SHA-256 value is a fingerprint of the file content. If the hash of your download differs from the release value, the file is not the published file. This is the main defense against altered installers from look-alike pages or messages.

## Find the official checksum for your file

Open the release page and <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest">open the current Element HYP release</a> on the official account. The release lists `element-HYP-wallet-v2.0.0.2-windows.exe`, `element-HYP-wallet-v2.0.0.2-macos.dmg` and `element-HYP-wallet-v2.0.0.2-linux.zip`, each with its SHA-256 value. Copy the value that matches the file you saved.

Use the instructions on the <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md">Element HYP wallet download page</a> to get the correct file for your platform.

## Compare the hash on Windows, macOS or Linux

On Windows, run `certutil -hashfile element-HYP-wallet-v2.0.0.2-windows.exe SHA256` in Command Prompt from the folder that holds the file. On macOS, run `shasum -a 256 element-HYP-wallet-v2.0.0.2-macos.dmg` in Terminal. On Linux, run `sha256sum element-HYP-wallet-v2.0.0.2-linux.zip`. Ignore letter case and spaces, then compare every character with the value on the release page.

## When the values do not match

Do not run the file. Delete it and download again from the release page. If you got the file from another page or a message, that source may host a modified installer; the guide to <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md">spot Element HYP wallet scams</a> lists the common fake download tricks.

Security software can also warn about a legitimate new release, which the article on <a href="https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-antivirus-flag.md">Element HYP wallet antivirus flags</a> explains.

## FAQ

### Why do the SHA-256 values matter for my download?

Because the value is tied to the file content. Anyone can rename a file, but changing its content changes the SHA-256 value. A match with the official release value shows that your download is the published file.

### Where do I find the SHA-256 value again?

The value sits on the release page next to each installer file. The download table at the top of this page also lists the same three values for release v2.0.0.2.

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
- [spot Element HYP wallet scams](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-scams.md)
- [Element HYP wallet antivirus flags](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-antivirus-flag.md)
- [download the latest Element HYP release](https://github.com/element-hyp-network/Element-HYP/releases/latest)
