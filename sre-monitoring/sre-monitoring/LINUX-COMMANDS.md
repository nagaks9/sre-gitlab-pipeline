# Linux Commands Cheat Sheet – SRE & DevOps

## 1. System Information

| Command | Purpose |
|---|---|
| `uptime` | System running time and load average |
| `date` | Display current date and time |
| `hostname` | Display system hostname |
| `whoami` | Display current logged-in user |
| `uname -a` | Display Linux system information |
| `cat /etc/os-release` | Check Linux distribution |
| `free -h` | Check memory usage |
| `df -h` | Check disk space |
| `lsblk` | List storage devices |

## 2. File and Directory Management

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files and directories |
| `ls -la` | Show all files including hidden files |
| `cd folder` | Enter a directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Go to home directory |
| `mkdir folder` | Create a directory |
| `mkdir -p a/b` | Create nested directories |
| `touch file.txt` | Create an empty file |
| `cp file1 file2` | Copy a file |
| `cp -r dir1 dir2` | Copy a directory |
| `mv old new` | Rename or move a file |
| `rm file.txt` | Delete a file |
| `rmdir folder` | Remove an empty directory |
| `find /path -name "file.txt"` | Find a file |
| `file filename` | Identify file type |

## 3. Reading and Editing Files

| Command | Purpose |
|---|---|
| `cat file.txt` | Display file contents |
| `less file.txt` | Read a file page by page |
| `head file.txt` | Display first 10 lines |
| `head -n 20 file.txt` | Display first 20 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -n 20 file.txt` | Display last 20 lines |
| `tail -f app.log` | Monitor log file live |
| `nano file.txt` | Edit a file |
| `echo "Hello" > file.txt` | Write or replace file contents |
| `echo "Hello" >> file.txt` | Append content to a file |
| `grep "error" app.log` | Search for a word in a file |
| `grep -i "error" app.log` | Search ignoring case |

## 4. File Permissions and Ownership

| Command | Purpose |
|---|---|
| `ls -l` | View file permissions |
| `chmod 644 file.txt` | Set read/write permissions |
| `chmod 755 script.sh` | Set executable permissions |
| `chmod +x script.sh` | Add execute permission |
| `chown user file.txt` | Change file owner |
| `chown -R user:group folder` | Change ownership recursively |

Permission reference:

- `r` = Read
- `w` = Write
- `x` = Execute
- `644` = Owner read/write; others read
- `755` = Owner full permissions; others read/execute

## 5. Process Management

| Command | Purpose |
|---|---|
| `ps aux` | List running processes |
| `ps aux \| grep nginx` | Search for a process |
| `top` | Monitor processes live |
| `pgrep nginx` | Find process ID |
| `kill PID` | Send termination signal |
| `kill -9 PID` | Forcefully terminate a process |
| `jobs` | List background jobs |
| `bg` | Resume a job in background |
| `fg` | Bring a job to foreground |

## 6. Disk and Memory Monitoring

| Command | Purpose |
|---|---|
| `df -h` | Check filesystem disk usage |
| `du -sh folder` | Check folder size |
| `du -sh /var/log/*` | Check log directory sizes |
| `free -h` | Check RAM usage |
| `vmstat 1` | Monitor system memory and processes |
| `iostat` | Monitor disk I/O (requires sysstat) |
| `lsblk` | List disks and partitions |

## 7. Networking Commands

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces and IP addresses |
| `ip route` | Display routing table |
| `ping -c 4 google.com` | Test network connectivity |
| `curl https://example.com` | Test HTTP connectivity |
| `curl -I https://example.com` | Check HTTP response headers |
| `wget URL` | Download a file |
| `ss -tulnp` | Display listening network ports |
| `getent hosts google.com` | Check DNS resolution |
| `traceroute google.com` | Trace network route (may require installation) |

## 8. Linux Logs and Troubleshooting

| Command | Purpose |
|---|---|
| `dmesg` | Display kernel messages |
| `dmesg \| tail -20` | Display latest kernel messages |
| `journalctl` | View system logs |
| `journalctl -xe` | View recent system errors and context |
| `journalctl -u nginx` | View Nginx service logs |
| `journalctl -f` | Monitor logs live |
| `systemctl status nginx` | Check service status |
| `systemctl restart nginx` | Restart a service |
| `systemctl stop nginx` | Stop a service |
| `systemctl start nginx` | Start a service |

Note: systemctl and journalctl require a Linux environment with systemd. Some Docker containers do not include them.

## 9. Package Management (Ubuntu/Debian)

| Command | Purpose |
|---|---|
| `apt update` | Update package lists |
| `apt upgrade` | Upgrade installed packages |
| `apt install package` | Install a package |
| `apt remove package` | Remove a package |
| `apt search package` | Search available packages |
| `apt list --installed` | List installed packages |

## 10. User Management

| Command | Purpose |
|---|---|
| `whoami` | Current user |
| `who` | Logged-in users |
| `id` | Display user and group IDs |
| `groups` | Display user groups |
| `sudo command` | Run command with elevated privileges |
| `passwd` | Change password |

Some user-management commands require administrator privileges.

## 11. Archive and Compression

| Command | Purpose |
|---|---|
| `tar -cvf archive.tar folder/` | Create TAR archive |
| `tar -xvf archive.tar` | Extract TAR archive |
| `tar -czvf archive.tar.gz folder/` | Create compressed TAR archive |
| `tar -xzvf archive.tar.gz` | Extract compressed archive |
| `zip -r archive.zip folder/` | Create ZIP archive |
| `unzip archive.zip` | Extract ZIP archive |

## 12. Useful Command Combinations

```bash
ps aux | grep nginx
```
Find Nginx processes.

```bash
df -h && free -h
```
Check disk and memory usage.

```bash
tail -f /var/log/syslog
```
Monitor system logs live.

```bash
du -sh /var/log/*
```
Find large log directories.

```bash
ss -tulnp
```
Check listening ports.

```bash
find /var/log -name "*.log"
```
Find log files.

## 13. Git Commands for DevOps

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone URL` | Clone repository |
| `git status` | Check working tree |
| `git add .` | Stage changes |
| `git add filename` | Stage a specific file |
| `git commit -m "message"` | Commit changes |
| `git push` | Push commits |
| `git pull` | Fetch and integrate changes |
| `git log --oneline` | View commit history |
| `git branch` | List branches |
| `git switch branch` | Switch branches |
| `git diff` | View file changes |
| `git remote -v` | View remote repositories |

## 14. Important SRE Troubleshooting Checklist

When a Linux server has an issue:

1. Check system uptime using `uptime`.
2. Check CPU and processes using `top`.
3. Check memory using `free -h`.
4. Check disk space using `df -h`.
5. Identify large folders using `du -sh`.
6. Check service status using `systemctl status`.
7. Check logs using `journalctl`.
8. Check listening ports using `ss -tulnp`.
9. Test connectivity using `ping` and `curl`.
10. Investigate the issue before restarting services.

## Important Safety Notes

- Avoid running unknown commands as root.
- Be careful with `rm -rf`.
- Do not expose passwords, tokens, or private keys.
- Check disk and process information before terminating processes.
- Practice potentially destructive commands only in a test environment.

## Project Practice Environment

These commands were practiced in a temporary Ubuntu Docker container.

Some commands require additional packages or a full Linux server environment. Command availability may vary between Linux distributions and Docker images.

This cheat sheet is intended for Linux beginners and SRE/DevOps practice.
