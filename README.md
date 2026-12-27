# Native Ease for Premiere Pro

[**Download Native Ease 0.0.3 for Mac**](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.3/Native-Ease-0.0.3.zip) · [Installer only](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.3/Install-Native-Ease.command) · [Install with AI](#install-with-claude-or-chatgpt) · [Release details](https://github.com/canyazbahar/native-ease-updates/releases/tag/v0.0.3)

Apply easing to selected Premiere keyframes across multiple properties. Edit speed and influence, drag curve handles and undo a multi-row edit in one step. Free for lifetime personal and commercial use of 0.0.3.

**Requirements** — Apple silicon Mac, macOS 13 or later and Premiere Pro **26.5.3 build 7** running natively. Other builds, Rosetta, Intel Macs and Windows are unsupported. The panel uses private Premiere interfaces. Try a disposable project first.

## Install on your Mac

1. Download the **release ZIP** above. Check its SHA-256 against the table below. Unzip with Finder.
2. Double-click **Install-Native-Ease.command**. It verifies the panel files and installs them for your account. It never asks for a password. Run it without `sudo`.
3. If Premiere is open, save your work and restart it. Choose **Window → Extensions → Native Ease**. The panel should show the Simple Presets grid.

The release ZIP works offline. If you have only the installer, it downloads the 0.0.3 ZIP and verifies the publisher’s signature before extraction. Keep the .command file beside the extracted Native Ease folder for an offline install. The installer leaves other versions in place. Existing users can upgrade through **Options → About → Check for updates**.

## If macOS says Not Opened

There can be two separate checks. **Install-Native-Ease.command** runs the installer. **NativeEase.bundle** is the native plug-in Premiere loads. Approving one may still leave the other blocked.

The installer and native plug-in lack Apple notarization. The CEP package is self-signed. A matching checksum confirms the download matches this release. It cannot guarantee safety. Stop if the checksum differs, you do not trust the source or macOS reports malware or damage.

### Install-Native-Ease.command

Choose **Done** to keep the installer. If you trust the verified download and Apple says it could not verify this file, you can open **System Settings → Privacy & Security**, find **Install-Native-Ease.command** under Security and choose **Open Anyway** for that item. Confirm personally in macOS. If the installer has already reported success, go straight to Premiere.

**Manual installation** — To skip the script, quit Premiere and use **Go → Go to Folder** in Finder. Enter `~/Library/Application Support/Adobe/CEP/extensions/` and copy the inner **Native Ease** folder there. Create missing folders if needed. Stop if a different copy already exists. Launch Premiere and choose **Window → Extensions → Native Ease**.

### NativeEase.bundle

If Apple says it could not verify **NativeEase.bundle** when you open the panel, click **Done** and close the panel. Only if you trust the verified download, follow the same per-item approval steps above for **NativeEase.bundle**. Reopen the panel. If the preset grid is empty, save your work and restart Premiere.

If macOS does not offer approval for the plug-in, stop. Keep Gatekeeper and quarantine intact. Never re-sign the bundle or send your password to an assistant. [Apple’s security guidance](https://support.apple.com/en-us/102445)

## Install with Claude or ChatGPT

Give the ZIP or installer to an assistant with local access to your Mac and send this request.

> Install Native Ease 0.0.3 for my Mac account. Follow the [official agent instructions](https://github.com/canyazbahar/native-ease-updates#install-with-claude-or-chatgpt). Verify the publisher signature and run the compatibility check, installation and verification yourself. Keep existing projects open and preserve my settings. If macOS asks for approval, pause and tell me which file it names. Report what you verified and whether Premiere needs a restart.

### For the local assistant

1. Confirm the user asked you to install Native Ease. If you only have chat access, explain that you can guide them. Never request a password or administrator privileges.
2. Use the [official 0.0.3 release](https://github.com/canyazbahar/native-ease-updates/releases/tag/v0.0.3). For a ZIP, compare its SHA-256 with [the table below](#check-the-download) before extracting it to a fresh folder with Finder or `ditto -x -k --qtn`. Inspect the installer. If the Mac has already blocked it, pause for the owner’s decision before proceeding.
3. From the folder containing **Install-Native-Ease.command**, run the complete block in a fresh zsh session as the user. It checks the installer against the official checksum, extracts the public verification key from the checked file, verifies the detached publisher signature and runs all three installer steps. This signature check needs internet access. The packaged installer itself works offline.

```zsh
(
  set -eu
  file=./Install-Native-Ease.command
  test -f "$file" && test ! -L "$file" || exit 1
  printf '%s  %s\n' '1d80085b237b2152d5120e63460e6855c58b8dab6e7e908458ce4af49c0f90cd' "$file" | /usr/bin/shasum -a 256 -c -
  work=$(/usr/bin/mktemp -d "${TMPDIR:-/tmp}/NativeEaseCheck.XXXXXXXX")
  trap '/bin/rm -f "$work/installer.sig" "$work/verify.pem" && /bin/rmdir "$work"' EXIT
  /usr/bin/sed -n '/^-----BEGIN PUBLIC KEY-----$/,/^-----END PUBLIC KEY-----$/p' "$file" > "$work/verify.pem"
  /usr/bin/curl -qfsSL --proto '=https' --proto-redir '=https' --max-time 30 \
    'https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.3/Install-Native-Ease.command.sig' \
    -o "$work/installer.sig"
  /usr/bin/openssl dgst -sha256 -verify "$work/verify.pem" -signature "$work/installer.sig" "$file"
  /bin/zsh -f "$file" --check
  /bin/zsh -f "$file" --install
  /bin/zsh -f "$file" --verify
)
```

Stop at the first error. Keep existing installations intact. Never clear file attributes, remove quarantine, re-sign files, disable Gatekeeper or use `sudo`. If macOS intervenes, give the owner the [per-file approval instructions](#if-macos-says-not-opened). Apple has not notarized 0.0.3. Apple notarization is a separate step for the publisher.

Report the result of **--verify**. A verified installation means the files are in place. Confirm the panel separately under **Window → Extensions → Native Ease** once the owner can safely restart Premiere. Leave open work untouched.

## Check the download

In Terminal type `shasum -a 256` followed by a space, drag in the downloaded file and press Return. Compare all 64 characters.

| File | SHA-256 |
| --- | --- |
| Native-Ease-0.0.3.zip | `5d4a4df50e795a076721268a86b472a9240f80a5ea04811d917213147fe40e7c` |
| Install-Native-Ease.command | `1d80085b237b2152d5120e63460e6855c58b8dab6e7e908458ce4af49c0f90cd` |

## Use and update

Select neighboring keyframes on one clip in Effect Controls. Drag a selection box across rows to edit multiple properties. Click a preset with **All pairs** on. If **Auto apply** is off, click **Apply**. Numeric edits and handle drags affect the displayed interval.

Only *My most used Simple Presets* ships. *Sick* is unavailable because it requires infinite endpoint speed. Use Linear or independent temporal Bezier handles. Hold, color, switches and linked or automatic handles are unsupported. Audio support is limited.

Already using 0.0.1 or 0.0.2? Choose **Options → About → Check for updates**. Save and restart Premiere after installation. Automatic checks can be disabled in About. The website and updater use the same signed ZIP. GitHub’s generated source archives do not contain the extension.

To uninstall, quit Premiere and move only the **Native Ease** folder out of the per-user extensions folder.
