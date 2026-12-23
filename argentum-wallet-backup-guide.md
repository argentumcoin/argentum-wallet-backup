![Argentum Wallet backup guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Backup: How to Copy wallet.dat Safely

Where the keys live, how often to copy them and how to store them.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; its data folder path is the one described here.

Back up Argentum Wallet by closing the client and copying wallet.dat from the data folder to two separate locations, ideally on different media. Copy it again after every new address and before every upgrade. The wallet file is the backup; a seed phrase created before the 2016 format change cannot restore it.

<!-- ARTICLE-BODY-BEGIN -->

## Close the client before the copy

A file copied while the wallet is writing can be inconsistent. Close the client fully, including any daemon, then open the data folder.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">Argentum Wallet wallet.dat file</a> holds keys, addresses and transaction metadata; it is the file to copy.

## Copy wallet.dat under its own name

1. Close Argentum Wallet.
2. Open the data folder: %appdata%\Argentum on Windows, ~/.argentum/ on Linux, or the configured data directory on macOS.
3. Copy wallet.dat to the first location.
4. Copy it to a second location on different media.
5. Note the date on each copy.

Keep the name wallet.dat. Do not rename it, wrap it in an archive you cannot open later, or convert it in any way.

## How often to back up

Copy after every new address and before every upgrade. Addresses created after your last copy are not in it, so a copy only loses value by being older than your last change.

If the file is encrypted, the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md">Argentum Wallet passphrase guide</a> explains keeping the passphrase apart from the copy.

## Two locations, different media

A copy on the same disk as the wallet is not a backup: a disk failure or a bad shutdown takes both at once. Two separate locations on different media protect against that.

Do not sync a live data folder to cloud storage. Sync clients copy files mid-write and can resurrect an old version over a newer one. Copy wallet.dat out first, then store the copy.

A phrase written before the 2016 BIP32 change cannot restore; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md">Argentum Wallet seed phrase limit</a> explains why the file is the backup.

## Putting a copy back into service

Restoring means syncing a client, closing it and placing the copy back as wallet.dat; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">Argentum Wallet restore steps</a> show the order.

Use the current client so the data folder path and the file format are current, and get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### Should I back up the blockchain data?

No. Blocks and the index rebuild from the network. Backing them up saves sync time and nothing else, and a copy taken during a write can be the corruption that stops a node.

### What if my disk fails?

Two copies on different media cover a disk failure. Every copy must be taken while the client is closed so the file is consistent.

<!-- ARTICLE-BODY-END -->

## How to install Argentum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe">argentum-wallet-v4.14.6-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d9102148316e881b74f51bffc10fc3a6be7825185a17a62660403f7123acdf3a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg">argentum-wallet-v4.14.6-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `e35d25a1eec5e599436e41afa9bff2479179ce994f6ddb28e3b937606770a67a`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip && unzip -o app.zip && chmod +x Argentum-Qt && ./Argentum-Qt
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip">argentum-wallet-v4.14.6-linux.zip</a>.
2. Extract the archive.
3. Run `Argentum-Qt`.

Check the download: run the command below and compare the result with `844c307a507f38ce7495ca4d00ac888294a07997d86a7ce6de19088e0c03a60f`.

```bash
sha256sum app.zip
```


## Related guides

- [restore Argentum Wallet from a backup](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md)
- [what the Argentum Wallet wallet.dat file holds](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md)
- [Argentum Wallet passphrase guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md)
- [Argentum Wallet seed phrase limit](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
