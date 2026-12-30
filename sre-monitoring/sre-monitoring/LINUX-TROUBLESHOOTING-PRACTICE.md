# Linux Commands for SRE & DevOps Engineers

## Project Overview

This document contains commonly used Linux commands for daily system administration, SRE, DevOps, and troubleshooting activities.

**Practice Environment:**
- Ubuntu Linux
- Docker Desktop
- Windows CMD / PowerShell

---

# 1. System Information Commands

### 1. `date`
**Purpose:** Displays current system date and time.

**Important points:**
- Useful for checking server time.
- Helps investigate timestamp-related issues.

### 2. `hostname`
**Purpose:** Displays the system hostname.

**Important points:**
- Identifies the server.
- Useful when managing multiple servers.

### 3. `whoami`
**Purpose:** Displays the currently logged-in username.

**Important points:**
- Helps identify current user permissions.
- Root user has administrative privileges.

### 4. `uname -a`
**Purpose:** Displays Linux kernel and system information.

**Important points:**
- Shows kernel version and architecture.
- Useful for compatibility troubleshooting.

### 5. `cat /etc/os-release`
**Purpose:** Displays Linux distribution information.

**Important points:**
- Identifies Ubuntu or another Linux distribution.
- Useful before installing packages.

### 6. `uptime`
**Purpose:** Displays system running time and load average.

**Important points:**
- Shows how long the server has been running.
- Load average helps identify system workload.

---

# 2. Disk Management Commands

### 7. `df -h`
**Purpose:** Displays filesystem disk usage.

**Important points:**
- Size = Total disk space.
- Used = Used disk space.
- Avail = Available disk space.
- Use% = Disk usage percentage.
- Mounted on = Filesystem mount location.

**SRE use case:** Identify disk space issues.

### 8. `du -sh /root/*`
**Purpose:** Displays folder sizes inside `/root`.

**Important points:**
- `du` = Disk usage.
- `-s` = Summary.
- `-h` = Human-readable format.

**SRE use case:** Identify large folders.

### 9. `lsblk`
**Purpose:** Displays available block devices and disks.

**Important points:**
- Shows disks and partitions.
- Useful for storage troubleshooting.

### 10. `du -sh /var/log`
**Purpose:** Checks the total size of the log directory.

**Important points:**
- Helps identify large log storage usage.
- Investigate before deleting logs.

### 11. `df -i`
**Purpose:** Displays inode usage.

**Important points:**
- A filesystem can run out of inodes even when disk space remains.
- Useful when file creation fails.

---

# 3. Memory Management Commands

### 12. `free -h`
**Purpose:** Displays RAM usage in readable units.

**Important points:**
- total = Total memory.
- used = Used memory.
- free = Unused memory.
- available = Estimated memory available for applications.

**SRE use case:** Investigate memory-related issues.

### 13. `free`
**Purpose:** Displays memory usage in KB.

**Important points:**
- Shows memory values without human-readable formatting.

### 14. `vmstat`
**Purpose:** Displays memory, CPU, and system performance statistics.

**Important points:**
- Helps investigate system resource pressure.
- Check swapping and CPU activity.

### 15. `vmstat 1 5`
**Purpose:** Displays system statistics every second for five reports.

**Important points:**
- Useful for short performance investigations.
- Observe CPU and memory activity over time.

---

# 4. Process Management Commands

### 16. `ps aux`
**Purpose:** Displays running processes.

**Important points:**
- USER = Process owner.
- PID = Process ID.
- %CPU = CPU usage.
- %MEM = Memory usage.
- COMMAND = Process command.

**SRE use case:** Identify high CPU or memory processes.

### 17. `top`
**Purpose:** Displays live process and system resource usage.

**Important points:**
- Monitors CPU and memory.
- Press `q` to exit.

### 18. `ps aux | grep nginx`
**Purpose:** Searches for Nginx-related processes.

**Important points:**
- `|` sends output to another command.
- `grep` searches matching text.

### 19. `pgrep nginx`
**Purpose:** Finds process IDs matching Nginx.

**Important points:**
- Useful for identifying process IDs.

### 20. `kill PID`
**Purpose:** Sends a termination signal to a process.

**Important points:**
- Replace PID with the actual process ID.
- Usually requests graceful termination.
- Check the process before stopping it.

### 21. `kill -9 PID`
**Purpose:** Forcefully terminates a process.

**Important points:**
- Does not allow normal cleanup.
- Use only when necessary.

### 22. `jobs`
**Purpose:** Displays background and suspended jobs in the current shell.

### 23. `bg`
**Purpose:** Resumes a suspended job in the background.

### 24. `fg`
**Purpose:** Brings a background job to the foreground.

---

# 5. File and Directory Commands

### 25. `pwd`
**Purpose:** Displays the current working directory.

### 26. `ls`
**Purpose:** Lists files and directories.

### 27. `ls -l`
**Purpose:** Displays detailed file information.

**Important points:**
- Permissions.
- Owner.
- File size.
- Modification date.

### 28. `ls -la`
**Purpose:** Displays all files, including hidden files.

### 29. `cd /root`
**Purpose:** Changes the current directory to `/root`.

### 30. `cd ..`
**Purpose:** Moves one directory level up.

### 31. `mkdir test`
**Purpose:** Creates a directory named test.

### 32. `mkdir -p /root/sre-practice`
**Purpose:** Creates directories, including missing parent directories.

### 33. `touch test.txt`
**Purpose:** Creates an empty file if it does not exist.

### 34. `cp test.txt backup.txt`
**Purpose:** Copies a file.

### 35. `mv backup.txt new-backup.txt`
**Purpose:** Moves or renames a file.

### 36. `rm backup.txt`
**Purpose:** Deletes a file.

**Important points:**
- Deleted files may not be recoverable.
- Verify the filename before deleting.

### 37. `find /root -name "*.txt"`
**Purpose:** Searches for text files inside `/root`.

### 38. `file test.txt`
**Purpose:** Identifies a file's type.

---

# 6. File Reading and Editing Commands

### 39. `cat test.txt`
**Purpose:** Displays file contents.

### 40. `less filename`
**Purpose:** Opens a file for page-by-page reading.

**Important points:**
- Press `q` to exit.

### 41. `head filename`
**Purpose:** Displays the first 10 lines.

### 42. `head -n 5 filename`
**Purpose:** Displays the first five lines.

### 43. `tail filename`
**Purpose:** Displays the last 10 lines.

### 44. `tail -f /var/log/syslog`
**Purpose:** Continuously monitors new log entries.

**SRE use case:** Monitor live application or system logs.

### 45. `nano filename`
**Purpose:** Opens a text editor in the terminal.

### 46. `echo "Hello SRE" > test.txt`
**Purpose:** Writes text into a file.

**Important points:**
- `>` overwrites existing content.

### 47. `echo "Learning Linux" >> test.txt`
**Purpose:** Adds text to the end of a file.

**Important points:**
- `>>` appends without overwriting existing content.

### 48. `grep "error" filename`
**Purpose:** Searches for a word or pattern inside a file.

### 49. `grep -i "error" filename`
**Purpose:** Searches without case sensitivity.

### 50. `grep -r "error" /var/log`
**Purpose:** Searches recursively through files in a directory.

**SRE use case:** Find errors in application and system logs.

---

# 7. Linux Permissions Commands

### 51. `ls -l`
**Purpose:** Displays file permissions.

**Important points:**
- `r` = Read.
- `w` = Write.
- `x` = Execute.
- Permissions apply to owner, group, and others.

### 52. `chmod 644 test.txt`
**Purpose:** Gives owner read/write and others read-only permissions.

### 53. `chmod 755 script.sh`
**Purpose:** Gives owner full permissions and others read/execute permissions.

### 54. `chmod +x script.sh`
**Purpose:** Adds execute permission.

### 55. `chown user:user filename`
**Purpose:** Changes file owner and group.

**Important points:**
- Requires suitable privileges.
- Replace user with an actual Linux username.

---

# 8. Networking Commands

### 56. `ip addr`
**Purpose:** Displays network interfaces and IP addresses.

### 57. `ip route`
**Purpose:** Displays network routing information.

### 58. `ping -c 4 google.com`
**Purpose:** Checks network connectivity using four packets.

**Important points:**
- Checks whether a destination responds.
- A failed ping does not always mean the server is down; ICMP may be blocked.

### 59. `curl https://example.com`
**Purpose:** Makes an HTTP request and displays the response.

### 60. `curl -I https://example.com`
**Purpose:** Displays HTTP response headers.

**SRE use case:** Check website availability and HTTP status.

### 61. `wget https://example.com/file`
**Purpose:** Downloads a file from a URL.

### 62. `ss -tulnp`
**Purpose:** Displays listening network ports and sockets.

**Important points:**
- `-t` = TCP.
- `-u` = UDP.
- `-l` = Listening.
- `-n` = Numeric addresses and ports.
- `-p` = Process information where permitted.

### 63. `getent hosts google.com`
**Purpose:** Checks hostname resolution.

### 64. `traceroute google.com`
**Purpose:** Shows the network path to a destination.

**Important points:**
- Helps investigate network routing.
- May require installing the traceroute package.

---

# 9. Logs and System Troubleshooting

### 65. `dmesg`
**Purpose:** Displays kernel messages.

**Important points:**
- Useful for hardware and kernel troubleshooting.
- Permission restrictions may apply.

### 66. `dmesg | tail -20`
**Purpose:** Displays the latest 20 kernel message lines.

### 67. `journalctl`
**Purpose:** Displays system logs managed by systemd.

### 68. `journalctl -n 50`
**Purpose:** Displays the latest 50 journal entries.

### 69. `journalctl -f`
**Purpose:** Follows live system logs.

### 70. `systemctl status nginx`
**Purpose:** Checks the status of the Nginx service.

### 71. `systemctl restart nginx`
**Purpose:** Restarts the Nginx service.

### 72. `systemctl stop nginx`
**Purpose:** Stops the Nginx service.

### 73. `systemctl start nginx`
**Purpose:** Starts the Nginx service.

**Important points:**
- These commands apply to systems using systemd.
- A minimal Docker container may not have systemd.
- Verify service status before restarting production services.

---

# 10. Ubuntu Package Management

### 74. `apt update`
**Purpose:** Refreshes the package lists.

### 75. `apt upgrade`
**Purpose:** Upgrades installed packages.

### 76. `apt install -y procps`
**Purpose:** Installs the procps package without interactive confirmation.

### 77. `apt install -y iputils-ping`
**Purpose:** Installs the ping utility package.

### 78. `apt remove package-name`
**Purpose:** Removes an installed package.

### 79. `apt search nginx`
**Purpose:** Searches for packages.

### 80. `apt list --installed`
**Purpose:** Lists installed packages.

**Important points:**
- `apt update` does not itself upgrade installed software.
- Package installation may require root privileges.

---

# 11. User Management Commands

### 81. `whoami`
**Purpose:** Displays current username.

### 82. `who`
**Purpose:** Displays logged-in users.

### 83. `id`
**Purpose:** Displays user ID and group IDs.

### 84. `groups`
**Purpose:** Displays groups associated with the current user.

### 85. `sudo command`
**Purpose:** Runs a command with elevated privileges.

### 86. `passwd`
**Purpose:** Changes the current user's password.

**Important points:**
- Use administrative privileges only when required.
- Never share passwords or access tokens.

---

# 12. Archive and Compression Commands

### 87. `tar -cvf backup.tar folder/`
**Purpose:** Creates a TAR archive.

### 88. `tar -xvf backup.tar`
**Purpose:** Extracts a TAR archive.

### 89. `tar -czvf backup.tar.gz folder/`
**Purpose:** Creates a compressed TAR archive.

### 90. `tar -xzvf backup.tar.gz`
**Purpose:** Extracts a compressed TAR archive.

### 91. `zip -r backup.zip folder/`
**Purpose:** Compresses a directory into ZIP format.

### 92. `unzip backup.zip`
**Purpose:** Extracts ZIP contents.

---

# 13. Useful Linux Command Combinations

### 93. `df -h && free -h`
**Purpose:** Checks disk and memory usage together.

### 94. `ps aux | sort -nrk 3 | head`
**Purpose:** Displays processes with high CPU usage near the top.

### 95. `ps aux | sort -nrk 4 | head`
**Purpose:** Displays processes with high memory usage near the top.

### 96. `du -sh *`
**Purpose:** Displays sizes of items in the current directory.

### 97. `history`
**Purpose:** Displays previously executed shell commands.

### 98. `clear`
**Purpose:** Clears terminal display.

### 99. `command1 && command2`
**Purpose:** Runs the second command only if the first succeeds.

### 100. `command1 | command2`
**Purpose:** Sends the output of the first command to the second command.

---

# 14. Git Commands for DevOps Engineers

### 101. `git init`
**Purpose:** Initializes a Git repository.

### 102. `git clone REPOSITORY_URL`
**Purpose:** Downloads a remote repository.

### 103. `git status`
**Purpose:** Displays changed and untracked files.

### 104. `git add .`
**Purpose:** Stages all changes in the current repository.

### 105. `git commit -m "message"`
**Purpose:** Saves staged changes as a commit.

### 106. `git push`
**Purpose:** Uploads local commits to the remote repository.

### 107. `git pull`
**Purpose:** Fetches and integrates remote changes.

### 108. `git log --oneline`
**Purpose:** Displays a compact commit history.

### 109. `git branch`
**Purpose:** Lists local branches.

### 110. `git switch main`
**Purpose:** Switches to the main branch.

### 111. `git diff`
**Purpose:** Displays changes that have not been staged.

### 112. `git remote -v`
**Purpose:** Displays configured remote repositories.

---

# 15. Docker Commands for SRE / DevOps

### 113. `docker --version`
**Purpose:** Displays Docker version.

### 114. `docker ps`
**Purpose:** Lists running containers.

### 115. `docker ps -a`
**Purpose:** Lists all containers, including stopped containers.

### 116. `docker images`
**Purpose:** Lists locally available Docker images.

### 117. `docker run -it --rm ubuntu bash`
**Purpose:** Starts a temporary interactive Ubuntu container.

### 118. `docker logs CONTAINER_NAME`
**Purpose:** Displays container logs.

### 119. `docker inspect CONTAINER_NAME`
**Purpose:** Displays detailed container configuration.

### 120. `docker stats`
**Purpose:** Displays live container CPU, memory, and resource usage.

### 121. `docker stop CONTAINER_NAME`
**Purpose:** Stops a running container.

### 122. `docker start CONTAINER_NAME`
**Purpose:** Starts a stopped container.

### 123. `docker restart CONTAINER_NAME`
**Purpose:** Restarts a container.

### 124. `docker rm CONTAINER_NAME`
**Purpose:** Removes a stopped container.

### 125. `docker rmi IMAGE_NAME`
**Purpose:** Removes a local Docker image.

### 126. `docker compose up -d`
**Purpose:** Starts services defined in Docker Compose in the background.

### 127. `docker compose ps`
**Purpose:** Displays Compose service status.

### 128. `docker compose logs`
**Purpose:** Displays Compose service logs.

### 129. `docker compose down`
**Purpose:** Stops and removes Compose containers and network.

---

# 16. Important SRE Troubleshooting Workflow

When a server issue occurs, investigate systematically.

| Problem | Command |
|---|---|
| Disk full | `df -h` |
| Large folders | `du -sh *` |
| Inodes full | `df -i` |
| High memory | `free -h` |
| High CPU | `top` |
| Running processes | `ps aux` |
| Service failure | `systemctl status SERVICE` |
| Application errors | `tail -f LOG_FILE` |
| Network issue | `ping HOST` |
| DNS issue | `getent hosts HOST` |
| Port issue | `ss -tulnp` |
| HTTP issue | `curl -I URL` |
| Container failure | `docker ps -a` |
| Container logs | `docker logs CONTAINER` |
| Container resource usage | `docker stats` |

# 17. Important Safety Notes

1. Always investigate before restarting services.
2. Never delete unknown system files.
3. Check the process ID before using kill.
4. Avoid `kill -9` unless necessary.
5. Check disk usage before deleting logs.
6. Never expose passwords, API keys, or access tokens.
7. Use `sudo` only when necessary.
8. Verify commands before running them on production servers.
9. Practice destructive commands only in safe test environments.

# 18. Learning Outcomes

Skills covered:

- Linux system monitoring
- Disk and memory troubleshooting
- Process management
- File and directory management
- Linux permissions
- Networking troubleshooting
- Log analysis
- Package management
- User management
- Git version control
- Docker container management
- SRE troubleshooting fundamentals

**Note:** Some commands require additional packages or administrative privileges. Commands using systemd may not work inside minimal Ubuntu Docker containers. Docker container metrics may not represent the complete Windows host resources.
