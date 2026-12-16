# Linux Commands: Basic to Advanced 🐧

My Linux study notes, in order from beginner to advanced.
Practise on a **lab VM** (Ubuntu or RHEL/Rocky), never on a production server.

> ⚠️ = can delete data or stop a system. Double-check before you press Enter.

---

## Level 1: Basics

### 1. Navigation & help
| Command | What it does |
|---|---|
| `pwd` | Shows the folder you are in now |
| `ls` / `ls -la` | Lists files; `-l` = details, `-a` = hidden files too |
| `cd /etc` · `cd ..` · `cd ~` · `cd -` | Go to a folder · one level up · home · previous folder |
| `whoami` | Shows your username |
| `man ls` | Full manual for a command (`q` to quit) |
| `ls --help` | Short help |
| `history` | Commands you ran before |
| `clear` | Clears the screen |

### 2. Files & folders
| Command | What it does |
|---|---|
| `mkdir notes` · `mkdir -p a/b/c` | Make a folder · make nested folders in one go |
| `touch file.txt` | Create an empty file |
| `cp a.txt b.txt` · `cp -r dir1 dir2` | Copy a file · copy a folder |
| `mv a.txt /tmp/` · `mv old new` | Move · rename |
| `rm file.txt` · `rm -r dir` ⚠️ | Delete a file · delete a folder (no recycle bin!) |
| `rmdir dir` | Delete an empty folder |
| `cat file` | Print the whole file |
| `less file` | Read a long file page by page (`q` to quit) |
| `head -n 20 file` · `tail -n 20 file` | First / last 20 lines |
| `tail -f /var/log/messages` | Follow a log live (Ctrl+C to stop) |
| `wc -l file` | Count lines |
| `echo "hi" > f.txt` · `echo "hi" >> f.txt` | Overwrite file · append to file |

### 3. Text editors
**vim:** `vim file` → `i` insert mode → `Esc` → `:wq` save & quit · `:q!` quit without saving · `/word` search · `dd` delete line · `yy` copy line · `p` paste · `u` undo
**nano (easier):** `nano file` → type → `Ctrl+O` save → `Ctrl+X` exit

---

## Level 2: Intermediate

### 4. Search & text processing
| Command | What it does |
|---|---|
| `grep "error" file` | Lines that contain "error" |
| `grep -i` · `-r` · `-v` · `-n` | Ignore case · search folders · lines that do NOT match · show line numbers |
| `find / -name "*.log"` | Find files by name |
| `find /var -size +100M` | Find files bigger than 100 MB |
| `sort file` · `uniq` · `sort \| uniq -c` | Sort · remove duplicates · count each line |
| `cut -d: -f1 /etc/passwd` | Take column 1, split by `:` |
| `awk '{print $1}' file` | Print the first column |
| `sed 's/old/new/g' file` | Replace text (prints the result; `-i` edits the file) |
| `cmd1 \| cmd2` | Pipe: output of cmd1 goes into cmd2 |
| `cmd \| tee out.txt` | Show output AND save it to a file |

### 5. Users & groups
| Command | What it does |
|---|---|
| `id` · `id user1` | User ID, group ID and groups |
| `sudo useradd -m user1` | Create a user with a home folder |
| `sudo passwd user1` | Set the password |
| `sudo groupadd devops` | Create a group |
| `sudo usermod -aG devops user1` | Add a user to a group (`-a` keeps old groups!) |
| `sudo userdel -r user1` ⚠️ | Delete a user and their home folder |
| `su - user1` | Switch user |
| `sudo command` | Run one command as root |
| `cat /etc/passwd` · `/etc/group` · `/etc/shadow` | Users · groups · password hashes (root only) |

### 6. Permissions
`ls -l` → `-rwxr-xr-- 1 user group ...` = **owner | group | others**, where r=4, w=2, x=1

| Command | What it does |
|---|---|
| `chmod 755 script.sh` | Owner rwx, group r-x, others r-x |
| `chmod u+x script.sh` | Give the owner execute permission |
| `sudo chown user1:devops file` | Change owner and group |
| `umask` | Default permissions for new files |
| `setfacl -m u:user2:r file` · `getfacl file` | Extra permission for one user (ACL) · view ACLs |
| `chmod u+s` · `g+s` · `+t` | SUID · SGID · sticky bit (as on `/tmp`) |

### 7. Processes
| Command | What it does |
|---|---|
| `ps aux` | All running processes |
| `ps aux \| grep nginx` | Find one process |
| `top` / `htop` | Live CPU and memory view |
| `kill PID` | Ask a process to stop nicely (SIGTERM, 15) |
| `kill -9 PID` ⚠️ | Force kill (SIGKILL); use it only if a normal kill fails |
| `pkill nginx` | Kill a process by name |
| `cmd &` · `jobs` · `fg` · `bg` | Run in background · list jobs · bring forward · resume in background |
| `nohup cmd &` | Keep running after you log out |
| `nice -n 10 cmd` · `renice` | Lower or change priority |

### 8. Package management
| Ubuntu / Debian | RHEL / Rocky | What it does |
|---|---|---|
| `sudo apt update` | `sudo dnf check-update` | Refresh the package list |
| `sudo apt install nginx` | `sudo dnf install nginx` | Install |
| `sudo apt remove nginx` | `sudo dnf remove nginx` | Remove |
| `apt list --installed` | `rpm -qa` | List installed packages |
| `sudo apt upgrade` | `sudo dnf upgrade` | Update everything ⚠️ (on production only in a change window) |

### 9. Services (systemd)
| Command | What it does |
|---|---|
| `systemctl status nginx` | Is it running? Shows the latest logs too |
| `sudo systemctl start` · `stop` · `restart nginx` | Start · stop · restart |
| `sudo systemctl enable nginx` | Start automatically at boot |
| `systemctl list-units --type=service` | All services |
| `journalctl -u nginx -f` | Live logs of one service |

---

## Level 3: Advanced

### 10. Disks, storage & LVM
| Command | What it does |
|---|---|
| `df -h` | Filesystem usage |
| `du -sh /var/*` | Size of each folder (find what fills the disk) |
| `lsblk` | Disks and partitions as a tree |
| `sudo fdisk -l` | Partition details |
| `sudo mkfs.ext4 /dev/sdb1` ⚠️ | Format a partition (erases everything on it) |
| `sudo mount /dev/sdb1 /data` · `umount /data` | Attach · detach a filesystem |
| `/etc/fstab` | Mounts that happen at boot (a wrong entry can stop the boot ⚠️; test with `mount -a`) |
| `pvcreate` → `vgcreate` → `lvcreate` | LVM: physical volume → volume group → logical volume |
| `sudo lvextend -r -L +5G /dev/vg1/lv1` | Grow an LV and its filesystem together |
| `pvs` · `vgs` · `lvs` | Show LVM status |

### 11. Networking
| Command | What it does |
|---|---|
| `ip a` · `ip r` | IP addresses · routing table |
| `ping -c 4 8.8.8.8` | Is the host reachable? |
| `traceroute google.com` | Path packets take, hop by hop |
| `ss -tulpn` | Open ports and which process uses them |
| `dig google.com` · `nslookup` | DNS lookup |
| `curl -I https://site.com` | HTTP response headers |
| `wget URL` | Download a file |
| `hostnamectl` | Hostname and OS info |
| `ssh user@ip` | Remote login |
| `scp file user@ip:/tmp/` | Copy a file to another server |
| `rsync -avz src/ user@ip:/dst/` | Sync folders (only sends the changes) |

### 12. Archives & compression
| Command | What it does |
|---|---|
| `tar -czvf backup.tar.gz /etc` | Create a compressed archive |
| `tar -xzvf backup.tar.gz` | Extract it |
| `tar -tzvf backup.tar.gz` | List contents without extracting |
| `zip -r a.zip dir` · `unzip a.zip` | Zip · unzip |

### 13. Scheduling with cron
`crontab -e` (edit) · `crontab -l` (list)
Format: `minute hour day month weekday command`
- `0 2 * * * /home/user/backup.sh` → every day at 2:00 AM
- `*/5 * * * * /home/user/check.sh` → every 5 minutes

### 14. Shell scripting basics
```bash
#!/bin/bash
# disk-check.sh: warn when / is more than 80% full
USAGE=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

if [ "$USAGE" -gt 80 ]; then
  echo "WARNING: / is ${USAGE}% full"
else
  echo "OK: / is ${USAGE}% full"
fi
```
Run it: `chmod +x disk-check.sh` → `./disk-check.sh`
Key ideas: variables `NAME=value` · `$1` = first argument · `$?` = exit code of the last command (0 = success) · `for i in 1 2 3; do ...; done` · functions `myfunc() { ... }`

### 15. System info & troubleshooting
| Command | What it does |
|---|---|
| `uname -a` | Kernel version |
| `cat /etc/os-release` | OS name and version |
| `uptime` | Running time and load average |
| `free -h` | Memory |
| `lscpu` | CPU details |
| `dmesg -T \| tail` | Kernel and hardware messages |
| `journalctl -p err -b` | Errors since boot |
| `w` · `last` | Who is logged in · login history |

### 16. Security
| Command | What it does |
|---|---|
| `ssh-keygen -t ed25519` | Create an SSH key pair |
| `ssh-copy-id user@ip` | Log in with a key instead of a password |
| `sudo ufw status` (Ubuntu) · `sudo firewall-cmd --list-all` (RHEL) | Firewall rules |
| `sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload` | Open HTTP on RHEL |
| `getenforce` · `sestatus` | SELinux mode (RHEL) |

---

## ✅ Practice tasks
1. Create user `dcops`, add it to group `infra`, and give it a folder `/data/infra` that only that group can write to.
2. Find every `.log` file bigger than 50 MB under `/var`.
3. Install nginx, enable it at boot, and check port 80 with `ss -tulpn`.
4. Write a cron job that runs `disk-check.sh` every hour and saves the output to a log.
5. In a lab VM, add a new disk, create an LVM volume on it, mount it at `/data`, and make the mount survive a reboot.
