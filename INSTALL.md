# Native Easing for Premiere Pro

[**Download Native Easing 0.0.7 for Mac**](https://github.com/canyazbahar/native-ease-updates/releases/download/v0.0.7/Native-Easing-0.0.7.zip) · [Install with AI](#install-with-claude-or-chatgpt)

Apply easing to selected Premiere keyframes across multiple properties. Edit speed and influence, drag curve handles and undo a multi-row edit in one step. Free for lifetime personal and commercial use of 0.0.7.

**Requirements** — Apple silicon Mac, macOS 13 or later and Premiere Pro **26.5.3 build 7** running natively. Other builds, Rosetta, Intel Macs and Windows are unsupported. The panel uses private Premiere interfaces. Try a disposable project first.

**Using 0.0.4, 0.0.5 or 0.0.6?** Choose Options → About → Check for updates, then restart Premiere after installation. For earlier versions, follow the [manual upgrade steps](#upgrade-an-earlier-version).

## Install on your Mac

**First install on Mac** · You may need to approve **Install-Native-Easing.command** in System Settings. If you see **“Not Opened”**, click **Done** to keep the file. **Move to Trash** removes the installer.

1. Download the Mac ZIP above and [check its SHA-256](#check-the-download). If it differs, stop. Unzip in Finder and keep the folder together.
2. Double-click **Install-Native-Easing.command**. If Terminal reports a successful installation, skip to step 5.
3. If Apple says it could not verify the installer, click **Done**. Continue only if you trust the verified download. **Stop if macOS reports malware or damage.**
4. Open **Apple menu → System Settings → Privacy & Security**. Scroll down to **Security** and find **Install-Native-Easing.command**. Click **Open Anyway** for that file and confirm in macOS. If you see **Open** first, click it to reach **Open Anyway**. Wait for Terminal to confirm installation.
5. Open Premiere Pro, or save your work and restart it if it was already open. Choose **Window → Extensions → Native Easing** and look for the **Canyazbahar** preset library.

**No Open Anyway button?** [Apple says it appears for about an hour](https://support.apple.com/guide/mac-help/mh40616/mac) after an opening attempt. If that time has passed, double-click the installer again and check Settings. If approval is still unavailable, stop and contact your Mac administrator. Keep Gatekeeper enabled.

The installer verifies the panel files and installs them for your account without `sudo`. GitHub’s automatic source archives do not include the installer.

## Upgrade an earlier version

Versions 0.0.4, 0.0.5 and 0.0.6 can install the signed update from Options → About. For 0.0.1 through 0.0.3 or a manual upgrade, use the full ZIP and follow these steps.

1. Verify the ZIP, save your work and quit Premiere.
2. In Finder, choose **Go → Go to Folder** and enter `~/Library/Application Support/Adobe/CEP/extensions/`.
3. Locate the older public **Native Ease** or **Native Easing** folder. Confirm that `CSXS/manifest.xml` inside it lists `tools.nativeease.premiere.panel` and the earlier version. If the ID differs, the folder is a link or the version is unclear, stop.
4. Move just that folder to a safe backup location outside the CEP extensions folder. Keep the backup until the new panel works.
5. Follow [Install on your Mac](#install-on-your-mac) with the newly extracted ZIP. To roll back, quit Premiere, move the new public folder out of extensions and put the backup back in its original location.

## If macOS says Not Opened

### Install-Native-Easing.command

If the alert names the installer, follow [steps 3–5 above](#install-on-your-mac). The installer needs to run before it can clear quarantine on the installed extension. Copying the folder manually can leave a separate warning for **NativeEasing.bundle**.

Apple has not notarized this release. The publisher’s detached signature and the self-signed CEP package are separate from Apple’s checks. A matching checksum confirms you have the published file. It cannot guarantee safety.

**Manual installation** — To skip the script, quit Premiere and use **Go → Go to Folder** in Finder. Enter `~/Library/Application Support/Adobe/CEP/extensions/` and copy the inner **Native Easing** folder there. Create missing folders if needed. Stop if any previous public installation exists. See [Upgrade an earlier version](#upgrade-an-earlier-version). Launch Premiere and choose **Window → Extensions → Native Easing**.

### NativeEasing.bundle

If Apple says it could not verify **NativeEasing.bundle** when you open the panel, click **Done** and close the panel. Older installations may retain the previous bundle filename. Only if you trust the verified download, follow the same per-item approval steps above for the named plug-in. Reopen the panel. If the preset grid is empty, save your work and restart Premiere.

If macOS does not offer approval for the plug-in, stop. Keep Gatekeeper and quarantine intact. Never re-sign the bundle or send your password to an assistant. [Apple’s security guidance](https://support.apple.com/en-us/102445)

## Install with Claude or ChatGPT

For a new installation, your assistant starts a system authentication prompt. Approve it with Touch ID, Apple Watch or your Mac password. Cancel to stop. Only macOS receives your credentials. Existing verified copies need no new approval. This prompt is separate from the [macOS file approval](#install-on-your-mac) you may see when double-clicking the installer.

Give the full ZIP to an assistant with local access to your Mac and send this request.

> Install Native Easing 0.0.7 for my Mac account. Follow the [official agent instructions](https://github.com/canyazbahar/native-ease-updates/blob/main/INSTALL.md#install-with-claude-or-chatgpt). Verify the publisher signature and run the agent installer once. Keep existing projects open and preserve my settings. Let me confirm in macOS. Report what you verified and whether Premiere needs a restart.

### For the local assistant

1. Confirm the user asked you to install Native Easing. If you only have chat access, explain that you can guide them. Never request a password or administrator privileges.
2. Compare the official ZIP’s SHA-256 with [the table below](#check-the-download) before extracting it to a fresh folder with Finder or `ditto -x -k --qtn`. Review the installer. Keep all files together. If macOS has blocked a file, pause for the owner’s decision. If an older public copy exists, follow the [manual upgrade steps](#upgrade-an-earlier-version) with the owner’s permission.
3. In the extracted folder, run the complete block below in a fresh zsh session as the user. It checks the installer hash, verifies the publisher signature in this guide and runs the agent installer once. The signature is embedded in the command so there is no second download.

<details>
<summary>Verify and install Native Easing 0.0.7</summary>

```zsh
(
  set -eu
  file=./Install-Native-Easing.command
  test -f "$file" && test ! -L "$file" || exit 1
  printf '%s  %s\n' '1b69ae639897f21d060f95b5b3f0b7c7d25265cfbed294a004dfcf86eed3ecea' "$file" | /usr/bin/shasum -a 256 -c -
  work=$(/usr/bin/mktemp -d "${TMPDIR:-/tmp}/NativeEasingCheck.XXXXXXXX")
  trap '/bin/rm -f "$work/installer.sig" "$work/verify.pem" && /bin/rmdir "$work"' EXIT
  /usr/bin/sed -n '/^-----BEGIN PUBLIC KEY-----$/,/^-----END PUBLIC KEY-----$/p' "$file" > "$work/verify.pem"
  printf '%s' 'nPWNDh3xI2Ke75MtZojqWzEQq7QiIfz4JI/J4KFye70Uy1eR2DIyjk0RobSehCWpSOEdX/1OyDtgYOkEoTQPFtY2b48siKkBs4QcT2N0fsoCPPeN6aBfU72ClKw8LJr9coOKJm3trYRiGhqhyvb4kD9edVmZbt4o8zAYCXETHeA/5d3UAsw+ZWeR54DOsFgCj5XY0rDomsXFozO1LheXeC/zeQMwE3l7rELklIA+Y8+t/wyxaI7ZAg1HVSTsrcrvQ4WMTg0lubavJJLE08rz0uscKb5A+ziPpQwYKFlcOTF3leyCrZTdOO09Nd8QNyl4fLB1mNJSdmlhGXxCcsZkD20LHlDiHA7MQo3pYZrYMXPCawZ/s05HYeBGgZGd5J9XF05xFSDqEPExo5iXhekahZSRZoZK2NHIiDjecHP2v4f+Nxg9kxOJfpQ2QNBtHyhp7kVfK4jJc31YpVYq0ddhVTFtNi//yDRIT3ffx2uVLhZ+ePOY7FJHtuOdSAM4gK1v' | /usr/bin/openssl base64 -d -A -out "$work/installer.sig"
  /usr/bin/openssl dgst -sha256 -verify "$work/verify.pem" -signature "$work/installer.sig" "$file"
  /bin/zsh -f "$file" --agent-install
)
```

</details>

Stop at the first error. Keep existing installations intact. Never re-sign files, disable Gatekeeper or use `sudo`. If macOS intervenes, give the owner the [per-file approval instructions](#if-macos-says-not-opened). Apple has not notarized this release.

Report the result of **--agent-install**. A verified installation means the files are in place. Confirm the panel separately under **Window → Extensions → Native Easing** once the owner can safely restart Premiere. Leave open work untouched.

## Check the download

The first checksum covers the whole ZIP. The second covers the installer inside it.

In Terminal type `shasum -a 256` followed by a space, drag in the downloaded file and press Return. Compare all 64 characters.

| File | SHA-256 |
| --- | --- |
| Native-Easing-0.0.7.zip | `f5dd1590b060e4a5a238d410e7c8d6ca668aa54e1505e4e7832b6880e1a6d2de` |
| Install-Native-Easing.command | `1b69ae639897f21d060f95b5b3f0b7c7d25265cfbed294a004dfcf86eed3ecea` |

## Use and update

- **Direct editing.** Select adjacent keys in Effect Controls and click a preset or drag a handle. Read Values lets you inspect a curve first. All pairs covers selected rows. Turn off Auto apply to preview before clicking Apply.
- **Multi-clip easing.** Adjust one property on one clip. Select two or more clips and click Apply to ease the matching property wherever it already has compatible keys. Keyframe times and values stay in place.
- **Copy and Paste Animation.** Select one video clip for each step. Transfer supported effects and animation, adapting motion to the destination and timing to the clip edges. Paste can replace settings and add keys. Test on a copy with visible keys and normal-speed clips. Undo may take multiple steps.
- **Graph controls.** Hold Shift and drag sideways or vertically to snap. Adjust the preview and thumbnail size, show or hide names, and edit the four Bézier coordinates together.

To rename the *Canyazbahar* library, click the pencil beside its name. Press **Enter** to save or **Esc** to cancel. Clear the field and press **Enter** to restore the default. Your custom name stays on this Mac.

*Sick* is unavailable because it requires infinite endpoint speed. Use Linear or independent temporal Bezier handles. Hold, color, switches and linked or automatic handles are unsupported. Audio support is limited.

Automatic update checks can be disabled in **Options → About**. The .sig file on the release page is for the updater. For manual installation you only need the ZIP.

To uninstall, quit Premiere and move only the public extension folder out of the per-user extensions folder. New installs use **Native Easing**. Updates may retain the old folder name. Identify the public panel by the ID `tools.nativeease.premiere.panel` in CSXS/manifest.xml.
