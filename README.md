# Native Ease for Premiere Pro

[**Download Native Ease 0.0.3 for Mac**](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.3/Native-Ease-0.0.3.zip) · [Installer only](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.3/Install-Native-Ease.command) · [Release details](https://github.com/canyazbahar/native-ease-updates/releases/tag/v0.0.3)

Apply easing to selected Premiere keyframes across multiple properties. Edit speed and influence, drag curve handles and undo a multi-row edit in one step. Free for lifetime personal and commercial use of 0.0.3.

**Requirements** — Apple silicon Mac, macOS 13 or later and Premiere Pro **26.5.3 build 7** running natively. Other builds, Rosetta, Intel Macs and Windows are unsupported. The panel uses private Premiere interfaces. Try a disposable project first.

## Install on your Mac

1. Download the **release ZIP** above. Check its SHA-256 against the table below. Unzip with Finder.
2. Double-click **Install-Native-Ease.command**. It verifies the panel files and installs them for your account. It never asks for a password. Run it without `sudo`.
3. If Premiere is open, save your work and restart it. Choose **Window → Extensions → Native Ease**. The panel should show the Simple Presets grid.

The release ZIP works offline. If you have only the installer, it downloads the 0.0.3 ZIP and verifies the publisher’s signature before extraction. Keep the .command file beside the extracted Native Ease folder for an offline install. The installer leaves other versions in place. Existing users can upgrade through **Options → About → Check for updates**.

## If macOS says “Not Opened”

There can be two separate checks. **Install-Native-Ease.command** runs the installer. **NativeEase.bundle** is the native plug-in Premiere loads. Approving one may still leave the other blocked.

The installer and native plug-in lack Apple notarization. The CEP package is self-signed. A matching checksum confirms the download matches this release. It cannot guarantee safety. Stop if the checksum differs, you do not trust the source or macOS reports malware or damage.

### Install-Native-Ease.command

Choose **Done** to keep the installer. If you trust the verified download and Apple says it could not verify this file, you can open **System Settings → Privacy & Security**, find **Install-Native-Ease.command** under Security and choose **Open Anyway** for that item. Confirm personally in macOS. If the installer has already reported success, go straight to Premiere.

**Manual installation** — To skip the script, quit Premiere and use **Go → Go to Folder** in Finder. Enter `~/Library/Application Support/Adobe/CEP/extensions/` and copy the inner **Native Ease** folder there. Create missing folders if needed. Stop if a different copy already exists. Launch Premiere and choose **Window → Extensions → Native Ease**.

### NativeEase.bundle

If Apple says it could not verify **NativeEase.bundle** when you open the panel, click **Done** and close the panel. Only if you trust the verified download, follow the same per-item approval steps above for **NativeEase.bundle**. Reopen the panel. If the preset grid is empty, save your work and restart Premiere.

If macOS does not offer approval for the plug-in, stop. Keep Gatekeeper and quarantine intact. Never re-sign the bundle or send your password to an assistant. [Apple’s security guidance](https://support.apple.com/en-us/102445)

## Install with Claude or ChatGPT

Give the release ZIP or the installer to an assistant with local access to your Mac. An online chat without local access can walk you through the steps. Copy this request.

> Inspect the installer. Compare my download with the SHA-256 on the official Native Ease GitHub page. If it’s a ZIP, extract it with Finder or ditto preserving quarantine. From the installer folder run `/bin/zsh -f ./Install-Native-Ease.command --check`. If successful, run the same command without --check, then with --verify. Stop on failure and show the error. Keep existing copies, open projects and security settings unchanged. Never use sudo or request my password. I’ll handle macOS approvals personally.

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
