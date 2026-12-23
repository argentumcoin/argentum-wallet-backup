![Argentum Wallet restore guide](assets/argentum-wallet-guide-article-banner.png)

# How to Restore Argentum Wallet from a wallet.dat Backup

Put a saved wallet file back into a synced client in the right order.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release to restore into.

Restore Argentum Wallet by installing the current release, letting the node reach the network tip, closing the client, replacing the data folder's wallet.dat with your backup copy, and reopening the client. Keep the original file as a renamed copy until the expected addresses and balance appear.

<!-- ARTICLE-BODY-BEGIN -->

## Sync the new install first

Install v4.14.6 on the machine, let it validate the chain to the network tip, then close it. A wallet opened against a partial chain shows a balance for a chain it has not caught up with.

Get the installer for your desktop from the official <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and let the first sync finish.

## Place the backup as wallet.dat

The data folder is %appdata%\Argentum on Windows, ~/.argentum/ on Linux and the configured data directory on macOS; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">Argentum Wallet data folder guide</a> shows how to open it.

1. Close the client fully.
2. Open the data folder and rename the existing wallet.dat to wallet.dat.old.
3. Copy your backup into the folder and name it exactly wallet.dat.
4. Start the client and check the address list and balance.

## Keep the original until the restore is proven

Rename rather than delete, so the original remains if the restore goes wrong. A rename costs nothing; a deletion is final. Keep the original until the new install shows the expected addresses.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> explain how the copy was taken and why the name matters.

## Restoring onto the same computer

The same steps work on the machine that made the backup: close the client, rename the current wallet.dat, place the copy back and reopen.

## Moving to another machine

Moving is a restore on the second computer; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md">Argentum Wallet new computer migration steps</a> cover both machines.

If the restored wallet shows nothing, the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-zero-balance-restore.md">zero balance after Argentum Wallet restore checks</a> come before you touch the file again.

## FAQ

### What if the restored wallet shows a different address list?

Check that the node is at the tip and that the file is named exactly wallet.dat. If other addresses are missing, the backup predates them; copy the current file again.

### Can I restore an encrypted wallet.dat?

Yes, when you have its passphrase. The client asks for the passphrase to open the encrypted file, and nothing recovers a forgotten one.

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

- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [Argentum Wallet data folder guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md)
- [zero balance after Argentum Wallet restore](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-zero-balance-restore.md)
- [Argentum Wallet new computer migration steps](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
