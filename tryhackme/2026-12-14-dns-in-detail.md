# DNS in Detail — TryHackMe (recap)

Date: 2026-12-14
Module: How the Web Works

## What I learned

**What DNS is**
- DNS (Domain Name System) translates human-readable domain names (e.g. `example.com`) into IP addresses, so computers can find each other.

**Domain hierarchy**
- Root → TLD (top-level domain: `.com`, `.org`, country codes like `.fi`) → second-level domain → subdomain.

**Common record types**
- **A** — domain → IPv4 address.
- **AAAA** — domain → IPv6 address.
- **CNAME** — domain → another domain (an alias).
- **MX** — the mail servers responsible for the domain.
- **TXT** — free text; often used for domain ownership verification and email security (SPF, DKIM).
- **NS** — the authoritative nameservers for the domain.

**How a DNS lookup works (simplified)**
1. The computer checks its local cache.
2. If not cached, it asks a recursive resolver (often the ISP's).
3. The resolver asks a root server → which points to the correct TLD server.
4. The TLD server → points to the domain's authoritative nameserver.
5. The authoritative server returns the record (e.g. the A record's IP).
6. The resolver caches the answer for its TTL and returns it.

**TTL (Time To Live)** — how long a record is allowed to stay cached before it must be looked up again.

## Why it matters (security)
- DNS is the **first step of recon**: enumerating a target's records (A, CNAME, MX, TXT, NS) and subdomains maps the attack surface — mail servers, hosting providers, forgotten subdomains.
- **Subdomain enumeration** often uncovers dev/staging sites that are less protected than production.
- Misconfigured records (e.g. a dangling CNAME) can lead to **subdomain takeover**.
- TXT records (SPF/DKIM/DMARC) are about **email-spoofing defenses** — worth checking in an assessment.

## Next
- HTTP in Detail (same module) — done alongside this; see that note.
