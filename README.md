# Native Easing for Premiere Pro

[**Download Native Easing 0.0.4 for Mac**](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.4/Native-Easing-0.0.4.zip) · [Installer only](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.4/Install-Native-Easing.command) · [Install with AI](#install-with-claude-or-chatgpt) · [Release details](https://github.com/canyazbahar/native-ease-updates/releases/tag/v0.0.4)

Apply easing to selected Premiere keyframes across multiple properties. Edit speed and influence, drag curve handles and undo a multi-row edit in one step. Free for lifetime personal and commercial use of 0.0.4.

**Requirements** — Apple silicon Mac, macOS 13 or later and Premiere Pro **26.5.3 build 7** running natively. Other builds, Rosetta, Intel Macs and Windows are unsupported. The panel uses private Premiere interfaces. Try a disposable project first.

**Upgrading from 0.0.1–0.0.3?** Use **Options → About → Check for updates** in your existing panel. The name changes to Native Easing. Keep your existing installation folder.

## Install on your Mac

1. Download the **release ZIP** above. Check its SHA-256 against the table below. Unzip with Finder.
2. Double-click **Install-Native-Easing.command**. It verifies the panel files and installs them for your account. It never asks for a password. Run it without `sudo`.
3. If Premiere is open, save your work and restart it. Choose **Window → Extensions → Native Easing**. The panel should show the Simple Presets grid.

The release ZIP works offline. If you have only the installer, it downloads the 0.0.4 ZIP and verifies the publisher’s signature before extraction. Keep the .command file beside the extracted Native Easing folder for an offline install. The installer leaves other versions in place. Existing users can upgrade through **Options → About → Check for updates**.

## If macOS says Not Opened

There can be two separate checks. **Install-Native-Easing.command** runs the installer. **NativeEasing.bundle** is the native plug-in Premiere loads. Approving one may still leave the other blocked.

The installer has a detached publisher signature. The installer and native plug-in lack Apple notarization. The CEP package is self-signed. A matching checksum confirms the download matches this release. It cannot guarantee safety. Stop if the checksum differs, you do not trust the source or macOS reports malware or damage.

### Install-Native-Easing.command

Choose **Done** to keep the installer. If you trust the verified download and Apple says it could not verify this file, you can open **System Settings → Privacy & Security**, find **Install-Native-Easing.command** under Security and choose **Open Anyway** for that item. Confirm personally in macOS. If the installer has already reported success, go straight to Premiere.

**Manual installation** — To skip the script, quit Premiere and use **Go → Go to Folder** in Finder. Enter `~/Library/Application Support/Adobe/CEP/extensions/` and copy the inner **Native Easing** folder there. Create missing folders if needed. Stop if any previous public installation exists. Use its update button instead. Launch Premiere and choose **Window → Extensions → Native Easing**.

### NativeEasing.bundle

If Apple says it could not verify **NativeEasing.bundle** when you open the panel, click **Done** and close the panel. Older installations may retain the previous bundle filename. Only if you trust the verified download, follow the same per-item approval steps above for the named plug-in. Reopen the panel. If the preset grid is empty, save your work and restart Premiere.

If macOS does not offer approval for the plug-in, stop. Keep Gatekeeper and quarantine intact. Never re-sign the bundle or send your password to an assistant. [Apple’s security guidance](https://support.apple.com/en-us/102445)

## Install with Claude or ChatGPT

Give the ZIP or installer to an assistant with local access to your Mac and send this request.

> Install Native Easing 0.0.4 for my Mac account. Follow the [official agent instructions](https://github.com/canyazbahar/native-ease-updates#install-with-claude-or-chatgpt). Verify the publisher signature and run the compatibility check, installation and verification yourself. Keep existing projects open and preserve my settings. If macOS asks for approval, pause and tell me which file it names. Report what you verified and whether Premiere needs a restart.

### For the local assistant

1. Confirm the user asked you to install Native Easing. If you only have chat access, explain that you can guide them. Never request a password or administrator privileges.
2. Use the [official 0.0.4 release](https://github.com/canyazbahar/native-ease-updates/releases/tag/v0.0.4). For a ZIP, compare its SHA-256 with [the table below](#check-the-download) before extracting it to a fresh folder with Finder or `ditto -x -k --qtn`. Inspect the installer. If the Mac has already blocked it, pause for the owner’s decision before proceeding.
3. From the folder containing **Install-Native-Easing.command**, run the complete block in a fresh zsh session as the user. It checks the installer against the official checksum, extracts the public verification key from the checked file, verifies the detached publisher signature and runs all three installer steps. This signature check needs internet access. The packaged installer itself works offline.

```zsh
(
  set -eu
  file=./Install-Native-Easing.command
  test -f "$file" && test ! -L "$file" || exit 1
  printf '%s  %s\n' '4b4b079fa84478b73763443ba1c98d02c180fa12581f9d98a34bd50ee27f6754' "$file" | /usr/bin/shasum -a 256 -c -
  work=$(/usr/bin/mktemp -d "${TMPDIR:-/tmp}/NativeEasingCheck.XXXXXXXX")
  trap '/bin/rm -f "$work/installer.sig" "$work/verify.pem" && /bin/rmdir "$work"' EXIT
  /usr/bin/sed -n '/^-----BEGIN PUBLIC KEY-----$/,/^-----END PUBLIC KEY-----$/p' "$file" > "$work/verify.pem"
  /usr/bin/curl -qfsSL --proto '=https' --proto-redir '=https' --max-time 30 \
    'https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.4/Install-Native-Easing.command.sig' \
    -o "$work/installer.sig"
  /usr/bin/openssl dgst -sha256 -verify "$work/verify.pem" -signature "$work/installer.sig" "$file"
  /bin/zsh -f "$file" --check
  /bin/zsh -f "$file" --install
  /bin/zsh -f "$file" --verify
)
```

Stop at the first error. Keep existing installations intact. Never clear file attributes, remove quarantine, re-sign files, disable Gatekeeper or use `sudo`. If macOS intervenes, give the owner the [per-file approval instructions](#if-macos-says-not-opened). Apple has not notarized 0.0.4. Apple notarization is a separate step for the publisher.

Report the result of **--verify**. A verified installation means the files are in place. Confirm the panel separately under **Window → Extensions → Native Easing** once the owner can safely restart Premiere. Leave open work untouched.

## Check the download

These checksums apply to 0.0.4. For earlier downloads, use the checksums on the corresponding [release page](https://github.com/canyazbahar/native-ease-updates/releases).

In Terminal type `shasum -a 256` followed by a space, drag in the downloaded file and press Return. Compare all 64 characters.

| File | SHA-256 |
| --- | --- |
| Native-Easing-0.0.4.zip | `b215b3373a4012d464ab638292b8b6e11500663bd50c72d9a7254e4068462b6a` |
| Install-Native-Easing.command | `4b4b079fa84478b73763443ba1c98d02c180fa12581f9d98a34bd50ee27f6754` |

## Use and update

Select neighboring keyframes on one clip in Effect Controls. Drag a selection box across rows to edit multiple properties. Click a preset with **All pairs** on. If **Auto apply** is off, click **Apply**. Numeric edits and handle drags affect the displayed interval.

Only *My most used Simple Presets* ships. *Sick* is unavailable because it requires infinite endpoint speed. Use Linear or independent temporal Bezier handles. Hold, color, switches and linked or automatic handles are unsupported. Audio support is limited.

Save and restart Premiere after updating. Automatic checks can be disabled in About. For new installs use **Native-Easing-0.0.4.zip**. Older panels use a separately signed compatibility archive with the previous filename. Both display Native Easing. GitHub’s generated source archives do not contain the extension.

To uninstall, quit Premiere and move only the public extension folder out of the per-user extensions folder. New installs use **Native Easing**. Updates may retain the old folder name. Identify the public panel by the ID `tools.nativeease.premiere.panel` in CSXS/manifest.xml.
