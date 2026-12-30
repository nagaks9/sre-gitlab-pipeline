# DNS Troubleshooting Guide – Linux SRE & DevOps

## 1. Project Overview

DNS stands for Domain Name System.

DNS converts domain names into IP addresses.

Example:

```text
google.com → IP address
```

Computers use IP addresses to communicate with servers. DNS helps users access services using domain names.

### DNS Resolution Flow

```text
User Browser
     |
     v
DNS Resolver
     |
     v
Root DNS Server
     |
     v
TLD DNS Server
     |
     v
Authoritative DNS Server
     |
     v
IP Address Returned
     |
     v
Website Opens
```

## 2. Important DNS Concepts

### 1. DNS Resolver
Receives DNS queries and finds the requested IP address.

### 2. Recursive DNS
Resolver that performs DNS lookups on behalf of clients.

### 3. Root DNS Server
Provides information about top-level domain servers.

### 4. TLD DNS Server
Handles domains such as `.com`, `.org`, and `.net`.

### 5. Authoritative DNS Server
Provides official DNS records for a domain.

### 6. DNS Cache
Stores previously resolved DNS information to speed up future queries.

### 7. TTL
Time To Live. Specifies how long a DNS record may be cached.

---

## 3. Important DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Alias for another hostname |
| MX | Mail server information |
| NS | Authoritative name servers |
| TXT | Text information and verification |
| PTR | Reverse DNS lookup |
| SOA | Zone authority information |
| SRV | Service location information |
| CAA | Specifies authorized certificate authorities |

### Examples

A record:
```bash
dig example.com A
```

AAAA record:
```bash
dig example.com AAAA
```

MX record:
```bash
dig example.com MX
```

NS record:
```bash
dig example.com NS
```

TXT record:
```bash
dig example.com TXT
```

CNAME record:
```bash
dig www.example.com CNAME
```

SOA record:
```bash
dig example.com SOA
```

---

## 4. Essential DNS Commands

### 1. `nslookup google.com`

**Purpose:** Checks DNS resolution.

**Important points:**
- Displays resolved IP addresses.
- Shows the DNS server used for the query.

### 2. `dig google.com`

**Purpose:** Performs detailed DNS lookup.

**Important points:**
- Displays DNS response details.
- Shows query time and DNS server.

### 3. `dig +short google.com`

**Purpose:** Displays only the DNS answer.

### 4. `dig google.com A`

**Purpose:** Checks IPv4 address records.

### 5. `dig google.com AAAA`

**Purpose:** Checks IPv6 address records.

### 6. `dig google.com MX`

**Purpose:** Checks mail exchange records.

### 7. `dig google.com NS`

**Purpose:** Checks authoritative name servers.

### 8. `dig google.com TXT`

**Purpose:** Checks TXT records.

### 9. `dig google.com SOA`

**Purpose:** Checks Start of Authority information.

### 10. `getent hosts google.com`

**Purpose:** Checks hostname resolution through the system's configured name service.

### 11. `host google.com`

**Purpose:** Performs a simple DNS lookup.

### 12. `cat /etc/resolv.conf`

**Purpose:** Displays DNS resolver configuration.

### 13. `cat /etc/hosts`

**Purpose:** Displays local hostname-to-IP mappings.

### 14. `cat /etc/nsswitch.conf`

**Purpose:** Displays name service lookup configuration.

### 15. `resolvectl status`

**Purpose:** Displays DNS resolver information on systems using systemd-resolved.

---

## 5. Advanced DNS Troubleshooting Commands

### 16. `dig @8.8.8.8 google.com`

**Purpose:** Queries Google's public DNS resolver directly.

### 17. `dig @1.1.1.1 google.com`

**Purpose:** Queries Cloudflare's public DNS resolver directly.

### 18. `dig +trace google.com`

**Purpose:** Traces DNS resolution from the root DNS servers through the DNS hierarchy.

### 19. `dig +noall +answer google.com`

**Purpose:** Displays only DNS answer records.

### 20. `dig +time=3 +tries=1 google.com`

**Purpose:** Sets query timeout and retry count.

### 21. `dig -x 8.8.8.8`

**Purpose:** Performs reverse DNS lookup.

### 22. `dig google.com ANY`

**Purpose:** Requests an ANY DNS query.

**Important:** ANY queries do not reliably return every DNS record. Query specific record types instead.

### 23. `nslookup google.com 8.8.8.8`

**Purpose:** Queries a specific DNS server.

### 24. `host -t MX google.com`

**Purpose:** Checks MX records.

### 25. `host -t NS google.com`

**Purpose:** Checks NS records.

---

## 6. DNS Troubleshooting Scenarios

### Scenario 1: Website Is Not Opening

**Problem:** User reports that a website is unavailable.

Step 1:
```bash
ping -c 4 8.8.8.8
```

Purpose: Check IP connectivity.

Step 2:
```bash
nslookup google.com
```

Purpose: Check DNS resolution.

Step 3:
```bash
dig google.com
```

Purpose: Inspect DNS response.

Step 4:
```bash
curl -I https://google.com
```

Purpose: Check HTTP response.

**Investigation:** Determine whether the issue is network connectivity, DNS, or application availability.

### Scenario 2: DNS Resolution Failure

**Problem:** Domain name cannot be resolved.

Commands:

```bash
cat /etc/resolv.conf
```

```bash
nslookup google.com
```

```bash
dig google.com
```

```bash
getent hosts google.com
```

**Check:**
- DNS resolver configuration.
- DNS server availability.
- Domain name spelling.
- Network connectivity.
- DNS response errors.

### Scenario 3: IP Works but Domain Does Not

**Problem:** Public IP connectivity works, but domain resolution fails.

Step 1:
```bash
ping -c 4 8.8.8.8
```

Step 2:
```bash
nslookup google.com
```

Step 3:
```bash
dig @8.8.8.8 google.com
```

**Possible causes:**
- Incorrect DNS configuration.
- DNS server unavailable.
- Firewall blocking DNS traffic.
- DNS resolver issue.

### Scenario 4: DNS Record Changed but Old IP Appears

**Problem:** DNS record was updated, but an old IP address is returned.

Commands:

```bash
dig example.com
```

```bash
dig example.com +noall +answer
```

```bash
dig example.com @8.8.8.8
```

**Check:**
- TTL value.
- Resolver cache.
- Authoritative DNS records.
- DNS propagation.

**Important:** DNS changes may take time to appear across different resolvers.

### Scenario 5: DNS Works on One Server but Not Another

**Problem:** Same domain resolves on one machine but fails on another.

Compare:

```bash
cat /etc/resolv.conf
```

```bash
dig example.com
```

```bash
getent hosts example.com
```

```bash
ip route
```

**Check:**
- DNS resolver configuration.
- Network routing.
- Firewall rules.
- Local host file entries.

---

## 7. Common DNS Error Codes

| DNS Response | Meaning |
|---|---|
| NOERROR | Query completed successfully |
| NXDOMAIN | Domain name does not exist |
| SERVFAIL | DNS server failed to process query |
| REFUSED | DNS server refused the query |
| FORMERR | DNS query format error |
| NOTIMP | Requested operation not implemented |

### Common Problems

**NXDOMAIN**
- Incorrect hostname.
- Missing DNS record.
- Domain does not exist.

**SERVFAIL**
- DNS server problem.
- DNSSEC validation issue.
- Authoritative server failure.

**REFUSED**
- DNS server policy restriction.
- Client not authorized to query.

---

## 8. DNS Ports and Protocols

| Port | Protocol | Purpose |
|---|---|---|
| 53 | UDP | Standard DNS queries |
| 53 | TCP | DNS queries and zone transfers |
| 853 | TCP | DNS over TLS |
| 443 | TCP | DNS over HTTPS uses HTTPS |

Important points:
- DNS commonly uses UDP port 53.
- TCP port 53 is also important.
- DNS over HTTPS and DNS over TLS provide encrypted DNS transport.

---

## 9. DNS and Network Connectivity Checks

### Check DNS port connectivity

```bash
nc -zv 8.8.8.8 53
```

Purpose: Tests TCP connectivity to port 53.

Note: This does not verify that DNS queries over UDP are working.

### Check HTTPS

```bash
curl -I https://example.com
```

Purpose: Checks website response.

### Check route

```bash
ip route
```

Purpose: Checks routing information.

### Check network interfaces

```bash
ip addr
```

Purpose: Checks assigned IP addresses.

---

## 10. DNS Troubleshooting Workflow for SRE

When a domain is not resolving:

1. Confirm the domain name.
2. Check IP connectivity.
3. Inspect `/etc/resolv.conf`.
4. Run `nslookup`.
5. Run `dig`.
6. Query an alternative resolver if permitted.
7. Check authoritative DNS records.
8. Check TTL and caching.
9. Verify firewall and port connectivity.
10. Document findings and resolution.

**Important:** Do not change DNS server settings until you identify the actual problem and understand the environment.

---

## 11. Practical DNS Lab

Run these commands in an Ubuntu environment.

### Step 1: Update packages

```bash
apt update
```

### Step 2: Install DNS tools

```bash
apt install -y dnsutils
```

### Step 3: Check DNS resolution

```bash
nslookup google.com
```

### Step 4: Detailed DNS lookup

```bash
dig google.com
```

### Step 5: Check IPv4 record

```bash
dig google.com A
```

### Step 6: Check mail record

```bash
dig google.com MX
```

### Step 7: Check DNS server

```bash
cat /etc/resolv.conf
```

### Step 8: Query an alternative resolver

```bash
dig @8.8.8.8 google.com
```

### Step 9: Trace DNS resolution

```bash
dig +trace google.com
```

### Step 10: Check HTTP connectivity

```bash
curl -I https://google.com
```

---

## 12. DNS Interview Questions

### Q1. What is DNS?
DNS translates domain names into IP addresses.

### Q2. What is an A record?
An A record maps a hostname to an IPv4 address.

### Q3. What is an AAAA record?
An AAAA record maps a hostname to an IPv6 address.

### Q4. What is a CNAME record?
A CNAME record creates an alias for another hostname.

### Q5. What is an MX record?
An MX record identifies mail servers for a domain.

### Q6. What is TTL?
TTL defines how long a DNS record can be cached.

### Q7. What is NXDOMAIN?
It means the requested domain name does not exist.

### Q8. What is the difference between nslookup and dig?
Both perform DNS lookups. `dig` provides more detailed diagnostic information.

### Q9. What is recursive DNS?
A resolver that performs DNS lookups on behalf of a client.

### Q10. What happens when DNS fails?
Clients may be unable to resolve domain names, even when the destination server is reachable by IP.

### Q11. What is reverse DNS?
Reverse DNS maps an IP address to a hostname, commonly using PTR records.

### Q12. What is DNS caching?
DNS caching stores previous lookup results to reduce repeated queries.

---

## 13. Important Safety Notes

- Do not expose private DNS configuration publicly.
- Do not modify production DNS records without approval.
- Validate DNS changes before deployment.
- Check TTL before investigating propagation delays.
- Do not assume every DNS failure is caused by the DNS server.
- Use authorized resolvers for company environments.

---

## 14. Learning Outcomes

After completing this guide, you should understand:

- DNS fundamentals
- DNS record types
- DNS resolution process
- DNS commands
- DNS caching and TTL
- DNS error codes
- DNS troubleshooting
- DNS and network connectivity
- SRE incident investigation

**Practice Environment:** Ubuntu Linux Docker container.

**Note:** DNS behavior can differ between Docker containers, Windows hosts, and production Linux servers. Some utilities require additional packages or privileges.
