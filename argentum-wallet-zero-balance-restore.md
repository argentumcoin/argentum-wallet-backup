![Argentum Wallet zero balance after restore guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Zero Balance After Restore: What to Check

Check height, file name and chain before you assume the worst.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; check it before you change files.

A zero balance after a restore usually means the node is not at the network tip, the file is not named wallet.dat, or the client is on the wrong chain. Check the height, confirm the exact file name and the data folder path before you touch the file again.

<!-- ARTICLE-BODY-BEGIN -->

## Check the height before the file

A restored wallet only shows coins on the chain the node has validated. If the status bar height is below the network tip, the balance is for a chain the client has not caught up with yet.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the height and peer count shown in the status bar.

## Confirm the file name and folder

The restored file must be named exactly wallet.dat; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">Argentum Wallet wallet.dat file</a> explains what the client reads.

Confirm the file sits in the data folder the client uses: %appdata%\Argentum on Windows, ~/.argentum/ on Linux, or the configured data directory on macOS. A copy in Downloads or on the desktop is not read.

## Check the client version and chain

A client older than the version 4 fork boundary syncs to the old chain and shows balances only for it. The current release is the first fix.

Start from the current client: get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and let it reach the tip.

Older files generally open unchanged; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md">old Argentum Wallet file checks</a> cover compatibility limits.

## Follow the restore order again

If the checks pass and the balance is still empty, repeat the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">Argentum Wallet restore steps</a> from a synced client.

## FAQ

### The restored Argentum Wallet shows zero. Is the file ruined?

Rarely. In most cases the node has not reached the tip, or the client reads a different folder. Work through the height and file-name checks before touching the file again.

### How long should the balance take to appear after the restore?

The balance appears once the node finishes validating the blocks that contain the address history. On a new install that means the first sync, which takes hours.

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
- [Argentum Wallet block height guide](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md)
- [what the Argentum Wallet wallet.dat file holds](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md)
- [open an old Argentum Wallet file](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
