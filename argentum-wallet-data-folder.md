![Argentum Wallet data folder guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Data Folder on Windows, macOS and Linux

Where wallet.dat, argentum.conf and the chain data live.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release and uses the folders below.

The Argentum Wallet data folder is %appdata%\Argentum on Windows, ~/.argentum/ on Linux and the client's configured data directory on macOS. It holds wallet.dat with your keys, argentum.conf with node settings and the chain data the client validates.

<!-- ARTICLE-BODY-BEGIN -->

## The folder path on each desktop

| Desktop | Data folder |
| --- | --- |
| Windows | %appdata%\Argentum |
| Linux | ~/.argentum/ |
| macOS | configured data directory |

The settings file inside the folder is argentum.conf; the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">Argentum Wallet config file location</a> covers creating and naming it.

## What sits inside the folder

wallet.dat holds the keys and the addresses; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">Argentum Wallet wallet.dat file</a> explains what else it stores.

argentum.conf holds node settings, including addnode lines. The chain data sits beside them, and the client can rebuild it from the network.

## One folder per install

Two installations sharing one data folder fight over the same files. Give each its own folder and run one client at a time, or keep the second as a copy you open deliberately.

## Opening the folder and copying the wallet

Copy wallet.dat out while the client is closed; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> show the sequence.

## Moving the folder to a new machine

Moving the folder is a restore on the second computer; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md">Argentum Wallet new computer migration steps</a> cover both ends.

The current release uses these paths on every desktop, and you can get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### Can I put the data folder on another drive?

The client uses the folder named above by default. Keep the folder on a local drive you control, and copy wallet.dat out to a second location as a backup.

### Does the chain data belong in my backups?

No. The chain data rebuilds from the network, and a copy taken during a write can be the corruption that stops a node. Back up wallet.dat and argentum.conf.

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

- [Argentum Wallet config file location](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md)
- [what the Argentum Wallet wallet.dat file holds](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md)
- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [Argentum Wallet new computer migration steps](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
