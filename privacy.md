# Stash — Privacy Policy

_Last updated: 4 December 2026_

Stash is a clipboard history app for macOS. It is built so that your data
never reaches us — there is no Stash server, no account, no analytics and no
tracking.

## What Stash stores

- **Clipboard history.** When you copy text or images, Stash saves a copy so
  you can find and re-use it later. History is kept for up to 90 days and then
  pruned automatically; clips you mark "keep" are kept until you delete them.
- **Your settings** (keyboard shortcut, paste mode, launch-at-login choice).

Everything is stored **on your Mac**, in the app's own container.

## Encryption

Copied text is encrypted on your Mac with AES-256-GCM before it is stored.
The encryption key is generated on your Mac and kept in your keychain. Copies
that look like passwords (content marked concealed or transient by the app
you copied from — password managers do this) are **never stored at all**.

## Sync is your private iCloud, nothing else

If you use more than one Mac, Stash can sync through **your own iCloud
account**:

- clipboard data syncs through a private CloudKit database that only your
  Apple account can access;
- the encryption key syncs through iCloud Keychain, so your other Macs can
  read the same history.

The data is encrypted with your key before it leaves your Mac. We cannot see,
read or access any of it. If you turn iCloud off, Stash keeps working locally
on each Mac.

## What we collect

**Nothing.** Stash contains no analytics, no advertising, no tracking
technology and no third-party SDKs. We receive no data about you or your
usage.

## Your control

- Delete any clip, or all of them, at any time from inside the app.
- Turn off sync by signing out of iCloud or disabling iCloud for Stash;
  local history stays on your Mac.
- Uninstalling the app removes its local data. Synced data can be removed
  from iCloud in macOS Settings → your Apple account → iCloud.

## Contact

Questions about this policy: [open an issue](https://github.com/hesher/stash-support/issues) on the Stash support page.
