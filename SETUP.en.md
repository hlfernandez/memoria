# MemorIA — Installation and infrastructure

[Galego](SETUP.md) · [Philosophy and structure](README.en.md)

This guide describes a reference infrastructure for MemorIA. It is not mandatory: the minimum system is a folder with Markdown files and an editor. Add infrastructure when you need sync, history or backups.

## 1. Reference topology

```text
Laptop / desktop ── Syncthing ── Always-on server ── Syncthing ── Mobile
        │                              │
        └────────── Tailscale ─────────┘
                                       ├── Git (optional)
                                       └── Backup
```

Roles:

| Device | Role |
|---|---|
| Laptop / desktop | Main editing, usual Git and change control. |
| Server | Permanent sync node, optional history and backups. |
| Mobile | Capture, reading and light editing. |

The server allows sync even when the other devices are off. It is not required to start.

## 2. Requirements

- A local folder on each device.
- Syncthing on Linux devices and Syncthing-Fork on Android.
- Tailscale if you want a private network between devices.
- A Markdown editor: Obsidian, Logseq, VS Code, Neovim or any text editor.
- Git if you want change history.
- Restic or Borg if you want independent backups.
- Optional: ImageMagick and Python for image optimization.

## 3. Minimum viable setup without a server

1. Create a local folder, for example `~/memoria`.
2. Copy the MemorIA structure.
3. Open the folder with your editor.
4. Start capturing in `00-Inbox`.

No sync, Git or backups are required to test the method. Add layers when the system proves useful.

## 4. Prepare directories

Example paths:

| Device | Directory |
|---|---|
| Laptop | `~/memoria/` |
| Server | `/srv/memoria/` |
| Mobile | `/storage/emulated/0/Documents/memoria/` |

Recommendations:

- Use lowercase names for paths.
- Avoid spaces and special characters.
- Keep the same structure on every device.
- Do not create two synced folders with the same content.

## 5. Tailscale

Tailscale creates a private network between devices. It is optional but very useful for mobile access and for reaching the server outside the home.

### Installation

On Linux:

```bash
sudo apt update
sudo apt install tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

On Android, install Tailscale from the app store and authenticate with the same account.

### Addresses

Get the server's Tailscale IP:

```bash
tailscale ip -4
```

Use that IP in Syncthing, for example:

```text
tcp://100.x.x.x:22000
```

### Optional: restrict Syncthing to the private network

In Syncthing, under `Settings → Connections`:

| Setting | Value |
|---|---|
| Global Discovery | Disabled |
| Local Discovery | Disabled |
| Enable Relaying | Disabled |
| NAT Traversal | Disabled |
| Sync Protocol Listen Addresses | `tcp://0.0.0.0:22000` |

Then restrict access with the firewall or Tailscale ACLs. Do not expose the Syncthing UI to the Internet.

## 6. Syncthing

### Install on Linux

```bash
sudo apt update
sudo apt install syncthing
systemctl --user enable --now syncthing.service
```

On the server, allow the service to keep running without an open session:

```bash
sudo loginctl enable-linger "$USER"
```

The local web UI is at:

```text
http://localhost:8384
```

### Android

Install:

- Syncthing-Fork (F-Droid).
- Tailscale.
- Obsidian or another Markdown editor.

Allow autostart, background execution, storage access and mobile data. Disable battery optimization for Syncthing-Fork and Tailscale.

### Link devices

1. Open Syncthing on the server.
2. Under `Actions → Show ID`, copy the identifier.
3. On the laptop, choose `Add Remote Device`.
4. Enter the server identifier.
5. Accept the request on the server.
6. Repeat with the mobile device.

Recommended remote device settings:

| Setting | Value |
|---|---|
| Device Name | Server / Laptop / Mobile |
| Addresses | `tcp://TAILSCALE_IP:22000` |
| Introducer | No |
| Auto Accept | No |

### Share the folder

On the device that already has the folder:

| Setting | Value |
|---|---|
| Folder Label | MemorIA |
| Folder ID | memoria |
| Folder Path | Local path |
| Folder Type | Send & Receive |
| Watch for Changes | Enabled |
| Full Rescan Interval | 3600 seconds |

On the other devices, accept the shared folder and use the same `Folder ID`.

### Versioning on the server

On the server, enable folder versioning:

| Setting | Value |
|---|---|
| File Versioning | Staggered File Versioning |
| Maximum Age | 365 days |
| Watch for Changes | Enabled |

Syncthing versioning helps recover replaced changes; it does not replace a backup.

### Exclusions

Copy `.stignore.example` to `.stignore` on every device:

```text
/.git
/.obsidian
/.stfolder
/.stversions
*.sync-conflict-*
```

Notes:

- `.stignore` is local to each device and is not synced.
- `.git` must not travel between devices.
- `.obsidian` contains local editor configuration.
- `.stversions` is Syncthing's version history.
- Conflict files must be reviewed, not ignored automatically.

## 7. Editor

### Obsidian

1. Open Obsidian.
2. Choose `Open folder as vault`.
3. Select the local folder.
4. Do not sync `.obsidian` between devices.

Obsidian works directly with the files. Syncthing handles synchronization independently.

### Alternatives

- Logseq.
- VS Code with Markdown extensions.
- Neovim.
- Any text editor.
- Scripts and CLI tools.

The editor is a replaceable layer. Avoid plugin-only syntax if you want the files to remain portable.

## 8. Optional Git on the usual work device

Git is not part of the MemorIA core. It is an optional layer for change history.

Recommendation: **keep the repository on your usual work device**, normally the laptop. This way changes happen where you edit, and history follows the real workflow.

### Initialize

```bash
cd ~/memoria
git init
git add -A
git commit -m "Initialize MemorIA"
```

### Exclusions

Use a `.gitignore` like this:

```gitignore
.obsidian/
.stversions/
.stfolder/
.stignore
*.sync-conflict-*
.DS_Store
Thumbs.db
```

### Bare repository on the server

As a copy of the history, you can create a bare repository outside the synced folder:

```bash
mkdir -p ~/git
git init --bare ~/git/memorIA.git
```

On the laptop:

```bash
git remote add origin user@server:git/memorIA.git
git push -u origin HEAD
```

### Optional automatic snapshot

Example script on the laptop:

```bash
#!/bin/sh
cd "$HOME/memoria" || exit 1
git add -A
if ! git diff --cached --quiet; then
    git commit -m "Snapshot $(date +%F)"
    if git remote get-url origin >/dev/null 2>&1; then
        git push
    fi
fi
```

Run it manually, with cron or with a systemd timer. If you use Git on the laptop, backups must include `.git` or the bare remote.

### Alternative: Git on the server

If the laptop is not on often, you can keep the Git repository on the server. In that case:

- Initialize Git after the initial content exists.
- Exclude `.git` from Syncthing.
- Take snapshots during a quiet window.
- Include `.git` in backups.

Do not keep two active Git repositories over the same working folder.

## 9. Backups

Sync is not backup. A deletion or corruption propagates through Syncthing.

Recommendation: Restic or Borg to an independent destination.

### Restic: example

```bash
export RESTIC_REPOSITORY=/mnt/backup/memoria
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/memoria.pass"

restic init
restic backup "$HOME/memoria" --exclude .obsidian --exclude .stversions
restic check
restic snapshots
```

Restore test:

```bash
restic restore latest --target /tmp/restore-memoria
```

### Criteria

- 3-2-1: three copies, two media, one off-site.
- Include Git history if it lives on the laptop.
- Include the bare repository if you use one.
- Exclude `.obsidian`, `.stversions` and temporary files.
- Encrypt backups.
- Test restores periodically.
- Do not rely on Syncthing versioning as the only backup.

## 10. Conflicts

Syncthing replicates files but does not merge content. If you edit the same Markdown file on two devices without syncing, you may get:

```text
Note.sync-conflict-20261204-110000-ABC1234.md
```

Find conflicts:

```bash
find . -type f -name '*.sync-conflict-*'
```

Review both versions, merge the changes manually and delete the conflict copy once resolved. Do not delete a conflict without reading it.

## 11. Validation checklist

- [ ] Create a note on the laptop and see it on the server and mobile.
- [ ] Edit on mobile and see it on the laptop.
- [ ] Add an image and check synchronization.
- [ ] Turn off the laptop and edit on mobile.
- [ ] Restart the server and check autostart.
- [ ] Verify that `.git` and `.obsidian` are not synced.
- [ ] Recover a previous version.
- [ ] Restore a backup to a temporary directory.
- [ ] Check that conflicts are detected and resolved.

## 12. Security and privacy

- Use Tailscale ACLs or a firewall to restrict access.
- Do not expose the Syncthing UI to the Internet.
- Use SSH keys.
- Encrypt backups.
- Do not store passwords, keys or tokens in the folder.
- Keep sensitive material in a private domain.
- Do not publish personal repositories.
- Review Git history before sharing: it may contain deleted information.
- If you use cloud AI, do not send private data without explicit permission.

## 13. Troubleshooting

### Syncthing does not start

```bash
systemctl --user status syncthing.service
```

On the server, check that the user has lingering enabled:

```bash
sudo loginctl enable-linger "$USER"
```

### Syncthing does not sync

- Check that devices are connected.
- Check the `Folder ID`.
- Check the Tailscale addresses.
- Check the firewall.
- Verify that the folder is `Send & Receive`.
- Review `.stignore`.

### Android does not sync in the background

- Allow autostart.
- Disable battery optimization.
- Allow background data.
- Check storage access.

### Git is locked

If `.git/index.lock` exists, make sure no other Git process is running and remove it carefully.

### Permissions

Files must belong to the user running Syncthing and Git. Avoid mixing `sudo` with the data folder.

## 14. References

### Method

- David Allen, *Getting Things Done: The Art of Stress-Free Productivity* (2001; revised edition 2015). <https://gettingthingsdone.com/>
- Sönke Ahrens, *How to Take Smart Notes: One Simple Technique to Boost Writing, Learning and Thinking* (2017; second edition 2022).
- Niklas Luhmann, “Kommunikation mit Zettelkästen. Ein Erfahrungsbericht” (1981); English translation: “Communicating with Slip Boxes”. <https://luhmann.surrey.ac.uk/thinking/communicating-with-slip-boxes>

### Tools

- Syncthing: <https://docs.syncthing.net/>
- Syncthing autostart: <https://docs.syncthing.net/users/autostart.html>
- Syncthing ignoring: <https://docs.syncthing.net/users/ignoring.html>
- Syncthing versioning: <https://docs.syncthing.net/users/versioning.html>
- Obsidian: <https://obsidian.md/help/>
- Tailscale: <https://tailscale.com/kb/>
- Git: <https://git-scm.com/doc>
- Restic: <https://restic.readthedocs.io/>
- BorgBackup: <https://borgbackup.readthedocs.io/>
- Creative Commons BY-SA 4.0: <https://creativecommons.org/licenses/by-sa/4.0/>

---

**Applications are replaceable. Knowledge is the asset.**
