# Lumiq Wallet — Beta Releases

Public release files for the **Lumiq Wallet beta** (Android). The source
code lives in a separate private repository; this repository only hosts
beta APKs, their checksums, and the signed update manifest.

> **Beta, testnet only.** This wallet connects to the Lumiq testnet
> (`lumiq-testnet-1`). The testnet coin is **tLMQ: it has no value,
> cannot be exchanged for mainnet LMQ, and holding it gives no claim.
> Mainnet LMQ does not exist yet.** Never use real funds with a beta
> build, and never send your recovery phrase, password, or private keys
> to anyone.

## Status

**Beta 0.1.0-beta.7 is published** under
[Releases](https://github.com/Zhu-tech1011/Lumiq-releases/releases/tag/v0.1.0-beta.7),
and the signed `update-manifest.json` on `main` points at it
(manifest expires 2027-03-21). Beta.7 brings the professional UI/UX
redesign and an auto-lock grace period (default 5 minutes, adjustable
in Settings → Security). Like beta.5, it carries no install-packages
permission, so no Play Protect harmful-app warning is expected.

Proven so far: on 21 Dec 2026 a beta.4 install checked for update,
downloaded beta.5, verified its SHA-256 and signing certificate
in-app, and installed it in place on a physical phone with both
accounts intact and the balance light-verified. Honest limit: the
beta.5 → beta.7 update (verified APK saved to Downloads, then tapped
to install over the existing app) is **not yet proven on a physical
phone**; until that passes on a real device, treat that flow as
unproven.

## How updates are verified

An update is only offered after all of these checks pass inside the app:

1. The update manifest (`update-manifest.json`) carries a valid
   **Ed25519 signature** from the Lumiq release key. A modified or
   unsigned manifest is refused.
2. The manifest is for the **beta channel**, is not expired, and its
   version code is strictly newer than the installed build (no
   downgrades, no replay of an older manifest).
3. The downloaded APK's **SHA-256 checksum** matches the manifest.
4. The APK's **signing certificate** matches the pinned beta
   certificate below, so updates install in place over the existing app
   without uninstalling and without losing the wallet.

Beta signing certificate SHA-256 fingerprint:

```
630598705cc25f85547ffe7a0a35780d605bff60e7357644d2d9f584fee6ce76
```

Package name: `org.lumiq.wallet`

## Verifying a download yourself

Each release includes `lumiq-wallet-beta.apk` and
`lumiq-wallet-beta.apk.sha256`. Check the checksum before installing:

```bash
sha256sum -c lumiq-wallet-beta.apk.sha256
```

If the checksum does not match, do not install the file.

## Installing an update

Install the newer APK **over** the existing app — do not uninstall
first, or the wallet stored on the device is deleted. Keep your
recovery phrase backed up offline before updating, as with any wallet.
