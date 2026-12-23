![Argentum Wallet safety rules guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Safety Rules: Secrets No Helper Needs

The three requests to refuse and the habits that protect your ARG.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; download it from the official release page only.

Argentum Wallet is self-custody, so nobody can freeze your balance and nobody can recover it for you. No helper, website or download needs a recovery phrase, private key, wallet.dat or its passphrase. Refuse any request for those secrets, remote access or a payment to validate a wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Never send a recovery phrase or private key

A message asking you to enter a recovery phrase or private key on a website, or to send it to a helper, is not part of any wallet process. The keys stay in wallet.dat on your computer.

## Never upload wallet.dat or share its passphrase

An encrypted file protects the keys until someone has both the file and its passphrase. The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md">Argentum Wallet passphrase guide</a> explains keeping the two apart.

## Never grant remote access or pay for validation

Remote access or a payment to an unsolicited helper does not validate a wallet. Validation is local: the client checks every block itself.

## Is Argentum Wallet safe?

Safety here means custody, not a badge: the keys stay in a file you hold, nobody can freeze the balance, and nobody can restore it for you. Use the package from the official release page, keep two copies of wallet.dat and treat every message asking for secrets as a refusal.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">official Argentum Wallet download check</a> covers the file name, the size and the checksum value.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> cover the two-location rule and the exact file name to keep.

The wallet includes an exchange for BTC and USDT that keeps the result in your own wallet file; no site needs your passphrase for it, and the <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md">in-wallet ARG exchange guide</a> covers that route.

Download the client only from the official release page, using the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> link.

## FAQ

### Should I use a website that offers to validate my wallet?

No. Validation runs locally in the client. A website or unsolicited helper that asks for a phrase, key, wallet file, passphrase or remote access is not needed for anything the wallet does.

### How do I check a message is not part of the wallet process?

The wallet never asks for a recovery phrase, private key, wallet.dat, passphrase, remote access or a payment. Treat any message that does as a refusal.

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

- [verify the official Argentum Wallet download](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md)
- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [Argentum Wallet passphrase guide](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-passphrase.md)
- [in-wallet ARG exchange guide](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-exchange-guide.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
