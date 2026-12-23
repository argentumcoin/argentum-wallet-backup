![Argentum Wallet backup guides](assets/argentum-wallet-guides-how-to-hub-banner.png)

# Argentum Wallet backup and restore guides

Ten guides for wallet.dat, the data folder, passphrases and moving a wallet to a new computer.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


> Copy wallet.dat before you fund an address, and never type a phrase or key into a website.

## What these backup guides solve

Keys live in wallet.dat inside the data folder on your computer. That single file is the difference between a wallet you can restore and a wallet you cannot, because the client has no account recovery and no server-side copy. This hub holds one guide per job around that file: taking a backup, restoring it, finding the data folder on each desktop, moving to a new computer, encrypting the file with a passphrase and telling an old wallet from a new one.

The guides also cover the parts people get wrong. Seeds created before the 2016 BIP32 change use a format that later builds cannot restore from a phrase, so an old phrase is not a backup. A restore can show a zero balance while the node is still syncing, and a file with the wrong name is ignored. Each page gives the exact paths, the order of steps and the checks after them.

Every guide also states what no helper ever needs: a recovery phrase, a private key or a passphrase. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">safety rules</a> page collects those rules in one place.

The advice in this hub assumes self-custody: the keys are yours, so the copies and the passphrase are yours to keep. A wallet that is never backed up cannot be recovered from a server, an exchange or a support desk, and a backup that is copied again after every new address stays current. The guides tell you when a new copy is due and how to check that a restore actually worked on the current release.

## Every backup guide, grouped by task

### Backup and restore

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">wallet.dat backup guide</a> shows how to copy the file safely and where to keep the copies. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">restore guide</a> puts a backup back into service step by step. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-zero-balance-restore.md">zero balance after restore checklist</a> covers the checks when the restored wallet looks empty.

### Files, folders and encryption

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">wallet.dat explainer</a> covers what the file holds and where it lives. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">data folder guide</a> lists the path on Windows, macOS and Linux. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md">passphrase guide</a> explains wallet encryption and how to store the passphrase apart from the file.

### Moving and older wallets

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-new-computer.md">new computer migration guide</a> moves the wallet to a new machine in order. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md">seed phrase explanation</a> says why a pre-2016 phrase cannot restore in later builds. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md">old wallet file page</a> covers opening a file from an older build. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">safety rules</a> list the secrets no helper ever needs.

## Common problems and quick fixes

| Symptom | Fix |
| --- | --- |
| Restored wallet shows a zero balance | Let the node reach the chain tip and confirm the file name is exactly wallet.dat. |
| The client ignores the copied file | Check that the file sits in the data folder itself and that the old client is closed. |
| A seed phrase will not restore an old wallet | Use wallet.dat from the old machine, because pre-2016 seeds use an older format. |
| The passphrase is lost | The encrypted file cannot be opened without it, so keep the passphrase apart from every copy. |
| Not sure the backup is current | Copy the file again after you create a new address or receive ARG. |

## Questions people ask

### What exactly should I back up?

Copy wallet.dat from the data folder, and keep the passphrase somewhere separate if the wallet is encrypted. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">backup guide</a> covers the timing.

### Where is wallet.dat on Windows?

In %appdata%\Argentum. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">data folder guide</a> gives the macOS and Linux paths as well.

### Does the wallet have a recovery phrase for every account?

No. Seed phrases in the current format restore wallets created since the 2016 BIP32 change, and wallet.dat is the backup that works for every wallet. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md">seed phrase explanation</a> has the detail.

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


## About and license

These guides cover backups, restore and key safety for Argentum Wallet, the official desktop client for the Argentum (ARG) proof-of-work chain. Release packages come from the argentumcoin release page, and every download has a published SHA-256 checksum to compare. The guides and the client are released under the MIT license.
