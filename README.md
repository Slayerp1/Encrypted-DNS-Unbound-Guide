# Encrypted DNS with Unbound Guide

A beginner-friendly guide to running your own private, encrypted DNS resolver with **Unbound**: DNS-over-TLS upstreams, DNSSEC, caching for resilience, and domain blocking for privacy.

---

## Table of Contents
1. [Why DNS matters for security](#why-dns-matters-for-security)
2. [DNS privacy options](#dns-privacy-options)
3. [What is Unbound](#what-is-unbound)
4. [Install and basic config](#install-and-basic-config)
5. [DNS-over-TLS upstreams](#dns-over-tls-upstreams)
6. [Resilience: prefetch and serve-expired](#resilience-prefetch-and-serve-expired)
7. [Blocking domains](#blocking-domains)
8. [Access control](#access-control)
9. [Monitoring](#monitoring)
10. [Testing](#testing)

---

## Why DNS matters for security

- Plain DNS (UDP/TCP port 53) is **unencrypted**: your ISP, Wi-Fi owner or anyone on the path sees every domain you visit.
- It can be **modified** in transit (DNS spoofing, ISP ad injection).
- DNS is the first step of almost every attack: phishing domains, malware C2, data exfiltration through DNS tunnelling.
- Controlling your resolver lets you **log, filter and block** at one point.

## DNS privacy options

| Protocol | Port | Notes |
|---|---|---|
| Plain DNS | 53 UDP/TCP | No encryption |
| DNS-over-TLS (DoT) | 853 TCP | Encrypted, easy to identify as DNS |
| DNS-over-HTTPS (DoH) | 443 TCP | Encrypted, looks like normal HTTPS |
| DNSSEC | — | Proves answers are authentic, does **not** encrypt |

DoT/DoH protect the **path**. DNSSEC protects the **answer**. Use both.

## What is Unbound

Unbound is a validating, recursive and caching DNS resolver from NLnet Labs. It can:
- Resolve recursively from the root servers, or forward to upstream resolvers
- Validate DNSSEC
- Forward over TLS
- Block or rewrite domains with `local-zone`
- Serve stale answers when upstreams fail

## Install and basic config

```bash
sudo apt install unbound
```

`/etc/unbound/unbound.conf.d/resolver.conf`:

```yaml
server:
  interface: 127.0.0.1
  # interface: 10.0.0.1          # e.g. a VPN interface for your clients
  access-control: 127.0.0.0/8 allow
  access-control: 10.0.0.0/24 allow
  access-control: 0.0.0.0/0 refuse

  hide-identity: yes
  hide-version: yes
  qname-minimisation: yes        # send only the needed part of the name upstream
  harden-glue: yes
  harden-dnssec-stripped: yes
  use-caps-for-id: yes           # 0x20 randomisation against spoofing
  auto-trust-anchor-file: "/var/lib/unbound/root.key"
```

```bash
sudo unbound-checkconf
sudo systemctl restart unbound
```

## DNS-over-TLS upstreams

Forward all queries to several privacy-focused resolvers over TLS:

```yaml
server:
  tls-cert-bundle: /etc/ssl/certs/ca-certificates.crt

forward-zone:
  name: "."
  forward-tls-upstream: yes
  forward-addr: 1.1.1.1@853#cloudflare-dns.com
  forward-addr: 9.9.9.9@853#dns.quad9.net
  forward-addr: 8.8.8.8@853#dns.google
```

The `#name` after the address is checked against the server's TLS certificate, so a fake server cannot answer.

Use **at least two** different providers so one outage does not stop resolution.

## Resilience: prefetch and serve-expired

```yaml
server:
  prefetch: yes                    # refresh popular records before they expire
  serve-expired: yes               # answer from cache if upstreams are down
  serve-expired-ttl: 86400         # serve stale answers for up to 1 day
  serve-expired-client-timeout: 1800  # ms to wait for a fresh answer first
  cache-min-ttl: 60
  msg-cache-size: 64m
  rrset-cache-size: 128m
```

With these settings, sites you already visited keep working even if every upstream is briefly unreachable.

## Blocking domains

Block telemetry, ads or known-bad domains with `local-zone`:

```yaml
server:
  local-zone: "telemetry.example.com." always_nxdomain
  local-zone: "ads.example.net." always_nxdomain
```

| Type | Effect |
|---|---|
| `always_nxdomain` | Domain and all subdomains "do not exist" |
| `always_refuse` | Query refused |
| `redirect` + `local-data` | Send to a sinkhole IP |

Large blocklists can be converted into `local-zone` lines with a small script and loaded from a separate file. Keep your manual list in its **own file** so automated blocklist updates never overwrite it.

## Access control

Never run an **open resolver** (answers anyone on the internet). It will be abused for DNS amplification DDoS attacks.

- Bind only to localhost and private/VPN interfaces (`interface:`)
- `access-control: 0.0.0.0/0 refuse` as the default
- Firewall port 53 to allowed interfaces only

## Monitoring

```yaml
server:
  extended-statistics: yes
remote-control:
  control-enable: yes
  control-interface: 127.0.0.1
```

```bash
sudo unbound-control stats_noreset | grep -E 'total.num.queries|cachehits|num.answer.rcode'
sudo unbound-control dump_cache | head
```

Watch for:
- Sudden spikes in queries (malware, tunnelling)
- Many `NXDOMAIN` answers (DGA malware generates random domains)
- Very long subdomains (DNS exfiltration)

## Testing

```bash
dig @127.0.0.1 example.com                    # basic answer
dig @127.0.0.1 dnssec-failed.org              # should return SERVFAIL (DNSSEC works)
dig @127.0.0.1 telemetry.example.com          # should return NXDOMAIN (block works)
sudo tcpdump -i eth0 port 53                  # should show NO plain DNS leaving the server
sudo tcpdump -i eth0 port 853                 # encrypted queries to upstreams
```

---

## References
- https://nlnetlabs.nl/projects/unbound/
- `man unbound.conf`
- RFC 7858 (DoT), RFC 8484 (DoH), RFC 9156 (QNAME minimisation)
