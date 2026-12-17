# 📅 2026-12-17: systemd & adding users to groups

## 1. What I learned

### systemd
- **systemd** is the first process the kernel starts (**PID 1**). It starts and stops services, and also manages mounts, timers and the boot.
- Everything it manages is a **unit**: `.service`, `.timer`, `.socket`, `.mount`, `.target`.
- Unit files live in two places:
  - `/usr/lib/systemd/system/`: defaults from packages (don't edit these)
  - `/etc/systemd/system/`: admin changes (**these win**)
- **Targets** replaced the old runlevels: `multi-user.target` = server mode (no GUI), `graphical.target` = desktop.
- Two separate ideas:
  - **active / inactive / failed** = is it running *now*?
  - **enabled / disabled** = will it start *at boot*?

### Groups
- Every user has **one primary group** (usually same name as the user) and can have **many secondary groups**.
- Groups give access: `wheel` (RHEL) or `sudo` (Ubuntu) = can use sudo; `docker` = can run docker; `systemd-journal` = can read all logs.
- Group info lives in `/etc/group`.
- **A new group only works after the user logs out and back in.**

---

## 2. Commands I ran

### systemd
| Command | What it does |
|---|---|
| `systemctl status sshd` | State, PID, boot setting and the latest log lines |
| `sudo systemctl start` · `stop` · `restart sshd` | Start · stop · stop + start |
| `sudo systemctl reload nginx` | Re-read config without stopping (if the service supports it) |
| `sudo systemctl enable --now nginx` | Start now AND at every boot |
| `sudo systemctl disable nginx` | Don't start at boot |
| `systemctl is-active sshd` · `is-enabled sshd` | One-word answer, good for scripts |
| `systemctl list-units --type=service --state=failed` | All failed services |
| `sudo systemctl daemon-reload` | Reload unit files after editing one |
| `sudo systemctl mask` · `unmask nginx` | Block a service completely, even by hand · unblock |
| `journalctl -u sshd -f` | Live logs of one service |
| `journalctl -u sshd --since "1 hour ago"` | Logs from the last hour |
| `systemctl get-default` | Boot target |
| `systemd-analyze blame` | Which services slowed down the boot |

**Reading `systemctl status sshd`:**
```
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-17 09:12:04 +03; 3h ago
   Main PID: 1123 (sshd)
```
- `Loaded ... enabled` → starts at boot
- `Active: active (running)` → running now (bad states: `failed`, `inactive (dead)`)
- `Main PID` → process ID, the same one you see in `ps aux`
- Log lines at the bottom → the first place to look when it says `failed`

**Lab: my own service** (`/etc/systemd/system/hello.service`)
```ini
[Unit]
Description=Hello test service

[Service]
ExecStart=/bin/bash -c 'while true; do echo "hello $(date)"; sleep 30; done'
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hello
journalctl -u hello -f      # see "hello <date>" every 30 seconds
sudo systemctl disable --now hello   # clean up
```

### Adding users to groups
| Command | What it does |
|---|---|
| `sudo groupadd infra` | Create a group |
| `sudo usermod -aG infra dcops` | Add `dcops` to `infra` (**`-a` = append**) |
| `sudo usermod -aG infra,docker dcops` | Add to several groups at once |
| `sudo gpasswd -a dcops infra` | Another way to add |
| `sudo gpasswd -d dcops infra` | Remove from a group |
| `id dcops` | UID, primary group and all groups |
| `groups dcops` | Group names only |
| `getent group infra` | All members of a group |
| `newgrp infra` | Use the new group in this shell without logging out |

**Output of `id dcops`:**
```
uid=1001(dcops) gid=1001(dcops) groups=1001(dcops),1002(infra)
```
`gid` = primary group · `groups` = all groups, including secondary ones

### systemd + groups together
```bash
sudo usermod -aG systemd-journal dcops   # dcops can now read ALL logs
# log out and back in, then:
journalctl -u sshd                        # works without sudo
```

---

## 3. Common mistake and fix

**Mistake:** `sudo usermod -G docker dcops`, without `-a`.
Without `-a`, `-G` **replaces** all secondary groups. The user drops out of `wheel` / `sudo` and **loses sudo access**.

**Fix (as root or another sudo user):**
```bash
sudo usermod -aG wheel,docker dcops   # RHEL (use "sudo" in place of "wheel" on Ubuntu)
id dcops                               # check
```
**Rule:** always use `-aG`, never `-G` alone.

---

## ✅ Practice
1. Create group `infra` and add user `dcops` to it. Check with `id` and `getent`.
2. Make the `hello` service, enable it, read its logs, then disable it.
3. Add `dcops` to `systemd-journal` and read logs without sudo.
4. Find any failed service with `systemctl list-units --state=failed`.
