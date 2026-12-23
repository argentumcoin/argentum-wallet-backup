![Argentum Wallet passphrase guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Passphrase: Encrypt wallet.dat and Store It Safely

What the passphrase protects, what it does not, and where to keep it.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release with wallet encryption.

Argentum Wallet can encrypt wallet.dat with a passphrase that protects the keys from anyone who copies the file. The passphrase cannot be recovered if lost: an encrypted wallet.dat without it is unreadable. Store the passphrase separately from every copy of the file.

<!-- ARTICLE-BODY-BEGIN -->

## What the passphrase protects

An encrypted wallet.dat is unreadable without its passphrase. That protects the file from someone who copies it from your disk or a backup, because they get only ciphertext.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">Argentum Wallet wallet.dat file</a> holds the keys and addresses that the passphrase protects on disk.

## What encryption does not protect

Encryption does not protect against a forgotten passphrase. An encrypted wallet file without it is unreadable, and no support path recovers it. That is the trade: the file is protected from anyone who copies it, including from you.

## Store the passphrase apart from the file

Keep the passphrase somewhere separate from every copy of wallet.dat. An unencrypted copy on a shared drive is one anyone can spend from, and a passphrase stored beside the encrypted file defeats the encryption.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> cover copying the encrypted file to two locations.

## Restoring an encrypted wallet

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md">Argentum Wallet restore steps</a> work the same for an encrypted file; the client asks for the passphrase when it opens.

## What no helper ever needs

No helper, website or download needs the passphrase, a recovery phrase or wallet.dat; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md">Argentum Wallet safety rules</a> list the requests to refuse.

The current release encrypts wallet.dat on the same folder layout; get it from the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page.

## FAQ

### Is an unencrypted wallet.dat safe to keep?

Only on a machine and storage you control. Anyone who copies the unencrypted file can spend from its addresses, so encryption protects copies that leave your hands.

### Can I change the passphrase later?

Encrypt the wallet file again with a new passphrase and update the stored passphrase in the same step. Keep a fresh copy of wallet.dat in your backup locations after the change.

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
- [restore Argentum Wallet from a backup](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-restore-guide.md)
- [Argentum Wallet safety rules](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-safety-rules.md)
- [what the Argentum Wallet wallet.dat file holds](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
