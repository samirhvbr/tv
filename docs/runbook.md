# Runbook — tv

> **Status:** `ACTIVE` · From a clean machine to a running environment, and the
> checklists that gate a release.

<!-- Sections 1–4 are yours to fill in. Sections 5–7 are inherited from the
     fleet standard and are already correct — keep them. -->

## 1. Requirements

Node.js 22.9+ runs the local gateway. `npm ci --ignore-scripts` installs the
pinned Playwright development dependency for browser checks. Chromium for the
checks is installed with `npx playwright install chromium`.

## 2. From a clean machine to running

```bash
git clone git@github.com:samirhvbr/tv.git
cd tv
git config core.hooksPath tools/git-hooks   # once per clone — see §5
npm start
```

Open `http://127.0.0.1:4317`. The gateway listens only on loopback. With no
Plex configuration it serves the labeled demo; all catalog acceptance in that
mode is synthetic. Use `npm test` and `npm run test:browser` for validation.

## 3. Configuration

Use the local connection dialog or copy `.env.example` to `.env` and set
`PLEX_SERVER_URL`, `PLEX_TOKEN`, and optionally `PORT`. The server URL refers to
the Plex Media Server, not Plex Web. Tokens are never committed or logged.
Restarting clears a connection entered in the dialog; startup `.env` values
are read again. See [browser-prototype.md](browser-prototype.md).

Native TV libraries and Other Videos libraries using the Personal Media agent
are supported. Other Videos grouping is local to the gateway, uses existing
folder names, and does not edit files or Plex settings. Ordinary movie libraries
are not part of this series catalog. When playback stalls, use **Retomar
reprodução** to replace the media session while keeping the current position.
An offline server or failed transcoder can still prevent recovery.

## 4. Deploy

The browser prototype runs locally. Do not expose its single-user gateway to
a network or the internet. The physical TV uses the CleanYourTV launcher under
[ADR-001](decisions.md#adr-001--root-the-first-target-tv-then-build-on-cleanyourtv-webos).
The owner performs every installation and system change on the TV.

### webOS launcher

**Physical trial: December 1, 2026.** Compare the exact model, LG software
version, and webOS version in the TV settings before reusing any result. LG
firmware, the webOS SDK, Homebrew Channel, the CleanYourTV service, and the
CleanYourTV launcher each have their own version number.

| TV model | LG software | webOS generation or SDK | Evidence |
|---|---|---|---|
| LG 43UP7500PSF | 03.53.45 | webOS 6 generation. Exact SDK not recorded locally. | Starting firmware. The owner established root and installed Homebrew Channel 0.7.3 on this unit. |
| LG 43UP7500PSF | 03.60.96 | SDK 6.6.0, Node.js 8.12.0 | Existing root survived the LG update and reboot. The owner updated Homebrew Channel to 0.8.0. CleanYourTV stable service 1.6.34 and launcher 1.5.27 ran on this unit. Fresh root on this firmware was not tested. |
| LG 55NANO80TSA | 33.31.75 | webOS 25 / 10.3.2-33 | Owner inventory only. This unit's root and launcher have not been tested. |
| LG 49UM731C0SA | 05.40.97 | webOS 4 / 4.10.2-29 | Owner inventory only. CleanYourTV requires webOS 5 or newer. An app through LG Developer Mode is a separate option to evaluate. |

Check the [CleanYourTV requirements and installation guide](https://lasharor.github.io/cleanyourtv-WebOS/install/)
and the [tested TVs list](https://lasharor.github.io/cleanyourtv-WebOS/tested-tvs/)
for each set. A report on a nearby model or a shared major webOS version leaves
the exact model and firmware combination unverified. [LG Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app)
installs separate apps alongside LG's Home.

#### Prepare an already-rooted TV

1. Open **Homebrew Channel → Settings**, confirm **Root status: ok**, and
   record **webosbrew version**. To update Homebrew Channel, return to its catalog,
   open the **Homebrew Channel** item, and choose **Update**. The version
   number in Settings is informational. The HBC update is separate from an LG
   firmware update. [Homebrew Channel update procedure](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/README.md#updating).
2. Check the firmware update settings independently. Turning off LG's
   automatic updates can still leave a prompt that someone can accept.
   Homebrew Channel 0.8.0 adds a way to block system updates through the
   TV's settings service. **Block system updates** was last observed off on
   this unit, so the trial does not establish that the block works here.
   [LG update prompts](https://www.lg.com/in/support/product-support/troubleshoot/help-library/cs-CT52006776-20154860362085/)
   · [Homebrew Channel 0.8.0 release notes](https://github.com/webosbrew/webos-homebrew-channel/releases/tag/v0.8.0).
3. For SSH recovery, use the **SSH Server** switch, leave **Telnet** and
   **Failsafe mode** off, then select **System reboot** in Homebrew Channel.
   In this trial, the TV was reachable while SSH on port 22 refused
   connections until the owner applied the settings with **System reboot**.
   Reopen Homebrew Channel after the reboot if the service is still starting.
   After the reboot, the owner enrolled a dedicated public key from the Mac
   through an authenticated SSH session. The private key stayed on the Mac.
   Restart again after provisioning the key. Homebrew Channel skips its
   temporary default password when the root account already has authorized
   keys at startup. Verify a key-only login before relying on recovery.
   On this unit, the post-reboot check confirmed root access by key, a locked
   root password, and closed Telnet.
   [Homebrew Channel startup](https://github.com/webosbrew/webos-homebrew-channel/blob/v0.8.0/services/startup.sh#L78-L115).

With authenticated SSH access, run these commands from the Mac. Substitute
the TV's LAN address for `192.0.2.10`. Verify the host identity independently
before accepting the first SSH connection. After enrolling the public key,
use **System reboot** on the TV before the final check. Its expected output
is `0`, the root user's numeric ID.

```sh
ssh-keygen -t ed25519 -f ~/.ssh/tv-recovery
ssh-copy-id -i ~/.ssh/tv-recovery.pub root@192.0.2.10
ssh -i ~/.ssh/tv-recovery -o IdentitiesOnly=yes -o PreferredAuthentications=publickey root@192.0.2.10 id -u
```

#### Install and verify CleanYourTV

1. In Homebrew Channel's **Settings**, add the
   [CleanYourTV repository URL](https://github.com/lasharor/cleanyourtv-WebOS/releases/latest/download/apps.json).
   This feed follows the latest stable release. Record the versions you
   actually install.
   When the on-screen keyboard covers the confirmation, press **Back** once
   to close it, then select **Add repository**. In the catalog, open
   **CleanYourTV**, choose **Install**, then **Launch**. Ordinary Homebrew
   Channel app installs can be launched right away. Use **System reboot** for
   settings that require it or when the app explicitly asks. If an app can
   launch from the catalog but is absent from the CleanYourTV grid, check
   **Customize → Hidden apps**. [Troubleshooting](https://lasharor.github.io/cleanyourtv-WebOS/troubleshooting/).
2. The manager installs separately from the Home replacement. Before replacing
   Home, leave **Debloat** and **Take over the Input key** off for the first
   test. Confirm the recovery method. If setup stops, use **Share log** in the
   manager and open the QR report from a device on the same network. Record
   the model, firmware, SDK, package versions, type of LG Home, and setup
   result. Keep the temporary report URL and raw log private.
   [Manager diagnostics](https://github.com/lasharor/cleanyourtv-WebOS/blob/v1.6.34/docs/manager.md#share-log).
3. On the tested unit, the firmware was absent from the
   [1.6.34 compatibility list](https://github.com/lasharor/cleanyourtv-WebOS/blob/v1.6.34/compat.json)
   and normal setup stopped at the native Home check. The owner chose
   **Set up anyway** in the manager after verifying key-based recovery.
   The installer first tried its stand-in for native Home. When that method
   failed verification, it switched to mounting the launcher over LG's Home
   and completed setup. The original Home appeared briefly during the
   transition. The setup log and steadily increasing uptime placed both
   attempts in the same boot. The installer saved the alternate method for
   subsequent boots. [CleanYourTV boot behavior](https://github.com/lasharor/cleanyourtv-WebOS/blob/v1.6.34/docs/tv-changes.md#at-boot).
4. Check the **Home** button after opening an app, picture and sound on an
   active HDMI input, and wake after standby. The owner confirmed all three
   with the native Plex app and HDMI 1, and reported a faster return from
   standby. A full **System reboot** after launcher setup remains a separate
   test. App launch also leaves Plex playback, resume, and watched-state
   synchronization on the TV unverified. See the
   [browser prototype](browser-prototype.md) for the independent Plex client.

#### Return to LG's Home

In the CleanYourTV manager, turn **CleanYourTV as Home** off, then confirm
the restart. If the manager is unavailable and the previously verified SSH
access works, the owner can run `sh /media/developer/cleanyourtv/undo-home.sh`
on the TV over that connection. A failed launch can trigger the
installer's own rollback. Picture, sound, and wake still need separate
checks even when the launcher opens.
[Restoration options](https://github.com/lasharor/cleanyourtv-WebOS/blob/v1.6.34/docs/managing.md#switching-between-lgs-home-and-the-launcher)
· [Troubleshooting](https://lasharor.github.io/cleanyourtv-WebOS/troubleshooting/).

## 5. The git hooks

Once per clone — yours, and every collaborator's:

```bash
git config core.hooksPath tools/git-hooks
```

Confirm both directions before you rely on them:

```bash
git commit --allow-empty -m "feat: a test"                  # must be REJECTED
git commit --allow-empty -m "0.1.0 - the first commit"      # must be accepted
```

The escape hatch is `TV_NO_HOOK`, named by `HOOK_ESCAPE_VAR` at the top of each hook.
Rules: [versioning.md](versioning.md).

## 6. Pre-flight before making a repository public

A private repository accumulates content that assumed privacy. Before flipping
visibility:

- [ ] `git log -p | grep -iE 'password|secret|token|api[_-]?key'` — scan the
      **history**, not just the working tree. A secret removed from HEAD is
      still in every clone.
- [ ] Any secret ever committed has been **rotated**, not merely deleted.
- [ ] No internal hostname, private IP range or infrastructure path that should
      not be public.
- [ ] `LICENSE` is present and `NOTICE` agrees with it about the license and the
      copyright holder.
- [ ] `SECURITY.md` names a reporting address that is actually monitored.
- [ ] Every prescriptive document declares its status; nothing reads as current
      while describing something abandoned.
- [ ] `.continue/` holds no finished item and no half-page detail.
- [ ] `README.md` is in English and describes what the project **is**, not what
      it was going to be.
- [ ] No placeholder left over from the skeleton:
      `grep -rn '<[A-Z_]\+>' . --exclude-dir=.git`

## 7. Verifying the repository still conforms

```bash
# the twins are identical below the H1
diff <(tail -n +2 CLAUDE.md) <(tail -n +2 AGENTS.md)

# version.md is a bare X.Y.Z
grep -qE '^[0-9]+\.[0-9]+\.[0-9]+$' version.md && echo ok

# settings.json parses
python3 -m json.tool .claude/settings.json > /dev/null && echo ok

# every version in history has a tag and a Release (prints what is missing)
./tools/release.sh --backfill --dry-run
```

If the `diff` on the twins reports anything other than the mirroring comment,
an edit was applied to one file and not the other.
