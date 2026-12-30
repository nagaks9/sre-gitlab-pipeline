# Linux Networking Commands – SRE & DevOps

## 1. Network Interface Commands

### 1. `ip addr`
**Purpose:** Displays IP addresses and network interfaces.

**Important points:**
- Shows IPv4 and IPv6 addresses.
- Identifies network interfaces.
- Helps troubleshoot IP configuration.

### 2. `ip a`
**Purpose:** Short version of `ip addr`.

### 3. `ip link`
**Purpose:** Displays network interface status.

### 4. `ip link show`
**Purpose:** Shows all network interfaces.

### 5. `ip link set eth0 up`
**Purpose:** Enables a network interface.

### 6. `ip link set eth0 down`
**Purpose:** Disables a network interface.

**Important:** Replace `eth0` with the actual interface name. Interface changes may interrupt connectivity.

### 7. `hostname -I`
**Purpose:** Displays assigned IP addresses.

### 8. `hostname -i`
**Purpose:** Displays the hostname's resolved IP address.

### 9. `ip -s link`
**Purpose:** Displays network interface statistics.

**SRE use case:** Investigate packet errors and dropped packets.

### 10. `ip neigh`
**Purpose:** Displays the IP neighbor table.

**Important:** Shows IP-to-MAC address mappings.

---

## 2. IP Address and Routing Commands

### 11. `ip route`
**Purpose:** Displays routing table.

### 12. `ip route show`
**Purpose:** Shows configured routes.

### 13. `ip route get 8.8.8.8`
**Purpose:** Shows which route Linux will use to reach an IP.

### 14. `ip route | grep default`
**Purpose:** Identifies the default gateway route.

### 15. `ip rule`
**Purpose:** Displays routing policy rules.

### 16. `ip -4 addr`
**Purpose:** Displays IPv4 addresses.

### 17. `ip -6 addr`
**Purpose:** Displays IPv6 addresses.

### 18. `ip -4 route`
**Purpose:** Displays IPv4 routing information.

### 19. `ip -6 route`
**Purpose:** Displays IPv6 routing information.

### 20. `ip neigh show`
**Purpose:** Displays neighbor entries.

**SRE use case:** Troubleshoot IP routing and gateway issues.

---

## 3. Connectivity Testing Commands

### 21. `ping google.com`
**Purpose:** Tests network connectivity.

### 22. `ping -c 4 google.com`
**Purpose:** Sends four ping packets.

### 23. `ping -c 4 8.8.8.8`
**Purpose:** Tests connectivity to a public IP address without relying on DNS.

### 24. `ping -i 2 google.com`
**Purpose:** Sends ping packets at two-second intervals.

### 25. `ping -W 2 google.com`
**Purpose:** Sets a two-second response timeout for each ping.

### 26. `traceroute google.com`
**Purpose:** Displays the network path to a destination.

### 27. `tracepath google.com`
**Purpose:** Traces the network path and helps identify path MTU information.

### 28. `mtr google.com`
**Purpose:** Combines ping and traceroute for continuous network diagnostics.

### 29. `mtr -rw google.com`
**Purpose:** Runs MTR in report mode.

### 30. `curl -I https://example.com`
**Purpose:** Checks HTTP response headers.

**Important:** Ping failures do not always mean a server is unavailable. ICMP traffic may be blocked.

---

## 4. DNS Troubleshooting Commands

### 31. `nslookup google.com`
**Purpose:** Looks up DNS records.

### 32. `dig google.com`
**Purpose:** Performs detailed DNS queries.

### 33. `dig +short google.com`
**Purpose:** Displays a short DNS response.

### 34. `dig google.com A`
**Purpose:** Queries IPv4 address records.

### 35. `dig google.com AAAA`
**Purpose:** Queries IPv6 address records.

### 36. `dig google.com MX`
**Purpose:** Queries mail exchange records.

### 37. `dig google.com NS`
**Purpose:** Queries name server records.

### 38. `dig google.com TXT`
**Purpose:** Queries TXT records.

### 39. `getent hosts google.com`
**Purpose:** Resolves a hostname using the system's configured name service.

### 40. `cat /etc/resolv.conf`
**Purpose:** Displays DNS resolver configuration.

**SRE use case:** Investigate DNS resolution failures.

---

## 5. HTTP and HTTPS Commands

### 41. `curl https://example.com`
**Purpose:** Sends an HTTP request and displays response content.

### 42. `curl -I https://example.com`
**Purpose:** Displays HTTP response headers.

### 43. `curl -v https://example.com`
**Purpose:** Displays detailed request and connection information.

### 44. `curl -L https://example.com`
**Purpose:** Follows HTTP redirects.

### 45. `curl -o output.html https://example.com`
**Purpose:** Saves the response into a file.

### 46. `curl -w "%{http_code}\n" -o /dev/null -s https://example.com`
**Purpose:** Displays only the HTTP status code.

### 47. `curl --connect-timeout 5 https://example.com`
**Purpose:** Sets a five-second connection timeout.

### 48. `curl -X GET https://example.com`
**Purpose:** Sends an HTTP GET request.

### 49. `curl -X POST https://example.com`
**Purpose:** Sends an HTTP POST request.

### 50. `wget https://example.com/file`
**Purpose:** Downloads a file from a URL.

**Important points:**
- HTTP 200 = Successful response.
- HTTP 301/302 = Redirect.
- HTTP 400 = Client error.
- HTTP 401/403 = Authentication or authorization issue.
- HTTP 404 = Resource not found.
- HTTP 500 = Server error.
- HTTP 502/503/504 = Common gateway or availability issues.

---

## 6. Port and Socket Troubleshooting

### 51. `ss -tuln`
**Purpose:** Displays listening TCP and UDP ports.

### 52. `ss -tulnp`
**Purpose:** Displays listening ports and associated processes where permissions allow.

### 53. `ss -t`
**Purpose:** Displays TCP sockets.

### 54. `ss -u`
**Purpose:** Displays UDP sockets.

### 55. `ss -l`
**Purpose:** Displays listening sockets.

### 56. `ss -a`
**Purpose:** Displays all sockets.

### 57. `ss -tan`
**Purpose:** Displays TCP sockets with numeric addresses and ports.

### 58. `ss -s`
**Purpose:** Displays socket summary statistics.

### 59. `ss -tn state established`
**Purpose:** Displays established TCP connections.

### 60. `ss -tuln | grep :80`
**Purpose:** Checks whether a service is listening on port 80.

**SRE use case:** Investigate port conflicts and service connectivity.

---

## 7. Network Port Testing Commands

### 61. `nc -zv example.com 443`
**Purpose:** Tests TCP connectivity to port 443.

### 62. `nc -zv example.com 80`
**Purpose:** Tests TCP connectivity to port 80.

### 63. `nc -l 8080`
**Purpose:** Starts a TCP listener on port 8080.

### 64. `nc localhost 8080`
**Purpose:** Connects to a local TCP listener on port 8080.

### 65. `telnet example.com 80`
**Purpose:** Tests TCP connection to a host and port.

### 66. `timeout 5 bash -c '</dev/tcp/example.com/443'`
**Purpose:** Tests TCP connectivity with a five-second timeout in Bash.

**Important:**
- `nc` is also called Netcat.
- Some commands require installing `netcat-openbsd` or `telnet`.
- Never open production ports without authorization.

---

## 8. Network Configuration and Hostname Commands

### 67. `cat /etc/hosts`
**Purpose:** Displays local hostname-to-IP mappings.

### 68. `cat /etc/hostname`
**Purpose:** Displays the system hostname configuration.

### 69. `hostnamectl`
**Purpose:** Displays hostname and operating system information on systemd-based systems.

### 70. `getent hosts example.com`
**Purpose:** Checks hostname resolution.

### 71. `ip route get 1.1.1.1`
**Purpose:** Checks the route used to reach an external IP.

### 72. `ip neigh`
**Purpose:** Checks neighbor discovery information.

### 73. `cat /etc/nsswitch.conf`
**Purpose:** Displays name service lookup configuration.

---

## 9. Firewall and Security Commands

### 74. `ufw status`
**Purpose:** Checks UFW firewall status.

### 75. `ufw status verbose`
**Purpose:** Displays detailed firewall status.

### 76. `iptables -L`
**Purpose:** Lists iptables firewall rules.

### 77. `iptables -L -n -v`
**Purpose:** Displays firewall rules with numeric addresses and packet counters.

### 78. `nft list ruleset`
**Purpose:** Displays nftables firewall configuration.

### 79. `ss -tulnp`
**Purpose:** Identifies listening services and ports.

**Important:**
- Firewall commands may require root privileges.
- Minimal Docker containers may not have these utilities.
- Avoid changing production firewall rules without approval.

---

## 10. Network Troubleshooting and Statistics

### 80. `ip -s link`
**Purpose:** Displays interface packet statistics.

### 81. `cat /proc/net/dev`
**Purpose:** Displays network interface statistics.

### 82. `sar -n DEV 1 5`
**Purpose:** Displays network device activity at one-second intervals for five reports.

### 83. `nstat`
**Purpose:** Displays Linux network statistics.

### 84. `ethtool eth0`
**Purpose:** Displays network interface details.

### 85. `tcpdump -i any`
**Purpose:** Captures network packets on available interfaces.

### 86. `tcpdump -i any port 80`
**Purpose:** Captures traffic matching port 80.

### 87. `tcpdump -i any host 8.8.8.8`
**Purpose:** Captures traffic involving a specific IP address.

### 88. `tcpdump -c 10 -i any`
**Purpose:** Captures ten packets and exits.

### 89. `tcpdump -i any -w capture.pcap`
**Purpose:** Saves captured packets to a file.

**Important:**
- Packet capture can expose sensitive data.
- Use only on systems and networks you are authorized to inspect.
- Some tools require additional packages and privileges.

---

## 11. Network Interface and Connection Utilities

### 90. `arp -a`
**Purpose:** Displays the ARP table.

### 91. `ip neigh show`
**Purpose:** Displays neighbor IP and MAC information.

### 92. `ethtool -i eth0`
**Purpose:** Displays network driver information.

### 93. `ethtool -S eth0`
**Purpose:** Displays interface hardware statistics where supported.

### 94. `ifconfig`
**Purpose:** Displays network interface configuration (legacy utility).

### 95. `route -n`
**Purpose:** Displays the routing table (legacy utility).

### 96. `nmcli device status`
**Purpose:** Displays network devices managed by NetworkManager.

### 97. `nmcli connection show`
**Purpose:** Lists NetworkManager connections.

### 98. `resolvectl status`
**Purpose:** Displays DNS resolver status on systems using systemd-resolved.

### 99. `whois example.com`
**Purpose:** Displays domain registration information.

### 100. `curl -s https://api.ipify.org`
**Purpose:** Checks the public IP address using an external service.

---

# 12. Common Network Troubleshooting Scenarios

| Problem | Command |
|---|---|
| Check IP address | `ip addr` |
| Check gateway | `ip route` |
| Test internet connectivity | `ping -c 4 8.8.8.8` |
| Test DNS | `nslookup google.com` |
| Detailed DNS | `dig google.com` |
| Check HTTP status | `curl -I URL` |
| Check HTTPS connection | `curl -v URL` |
| Check listening ports | `ss -tulnp` |
| Test remote port | `nc -zv HOST PORT` |
| Trace network route | `traceroute HOST` |
| Continuous network test | `mtr HOST` |
| Check firewall | `ufw status` |
| Inspect packets | `tcpdump -i any` |
| Check interface errors | `ip -s link` |

---

# 13. SRE Network Troubleshooting Workflow

When a server cannot access an application or external service:

1. Check the network interface using `ip addr`.
2. Check the default gateway using `ip route`.
3. Test IP connectivity using `ping`.
4. Check DNS using `nslookup` or `dig`.
5. Test HTTP connectivity using `curl`.
6. Check listening ports using `ss -tulnp`.
7. Test remote ports using `nc`.
8. Inspect network routes using `traceroute` or `mtr`.
9. Check firewall rules.
10. Review packet and interface statistics.

**Troubleshooting principle:** Check one layer at a time. Do not change network configuration before identifying the actual problem.

---

# 14. Installation of Common Networking Tools on Ubuntu

Run these commands inside Ubuntu when the utilities are missing:

```bash
apt update
apt install -y iputils-ping
apt install -y dnsutils
apt install -y curl
apt install -y wget
apt install -y iproute2
apt install -y net-tools
apt install -y traceroute
apt install -y mtr-tiny
apt install -y netcat-openbsd
apt install -y tcpdump
apt install -y iputils-tracepath
apt install -y ethtool
apt install -y whois
```

Some tools may not work in a restricted container because of missing privileges, capabilities, or network access.

---

# 15. Important Safety Notes

- Do not change network interfaces on production servers without approval.
- Never expose private IPs, passwords, or network credentials publicly.
- Use packet capture only with authorization.
- Avoid changing firewall rules without understanding their impact.
- Do not assume a failed ping means the destination is down.
- Verify DNS, routing, ports, and application response separately.
- Use a safe lab environment for practice.

---

# 16. Learning Outcomes

After practicing these commands, you will understand:

- IP addressing
- Network interfaces
- Routing and gateways
- DNS troubleshooting
- HTTP and HTTPS
- TCP and UDP ports
- Firewall basics
- Network packet analysis
- Connectivity troubleshooting
- SRE network incident investigation

**Practice Environment:** Ubuntu Linux Docker container.

**Note:** Some commands are advanced and may require extra packages, root privileges, or host networking access. Docker Desktop containers do not expose every Windows host networking feature.
