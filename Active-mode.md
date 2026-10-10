# Active mode

Active mode listens for DNS requests over UDP and TCP. It filters allowed A queries through the shared discovery/probe pipeline and returns one selected IPv4 address.

## Setup

Edit these entries in the shipped config:

```ini
mode=active
server=127.0.0.1:5354
active_domains_file=active-domains.txt
ttl=24h
answer_ttl=300
fallback_dns=8.8.8.8:53
```

Configure upstream resolvers and probe routes using [DNS and routing](https://github.com/rashidbestry/IPScoutDNS/wiki/DNS-and-routing). Start with the commands on [Installation](https://github.com/rashidbestry/IPScoutDNS/wiki/Installation).

## Regex allowlist

`active-domains.txt` contains Go regular expressions, one per line. Blank lines and `#` comments are ignored. The domain is lowercased and its trailing dot removed before matching.

```text
# Match exactly this domain
^example\.com$

# Match the domain and its subdomains
(^|\.)example\.org$
```

`.*` matches every domain and is present in the shipped allowlist. An empty allowlist matches none. Anchor patterns when exact matches matter; an unanchored `example` also matches names containing that text.

A missing file or invalid regex stops startup. The file is loaded at startup; restart after edits.

## Request behavior

| Request/result | Action |
| --- | --- |
| A query matching the allowlist | Discover/probe candidates, or use a fresh cache entry |
| Non-A query, including AAAA | Forward the original request to `fallback_dns` |
| A query outside the allowlist | Forward the original request to `fallback_dns` |
| Allowed A query with no selected IP | Forward the original request to `fallback_dns` |
| Fallback transport failure | Return `SERVFAIL` |
| Request with no question | Return `SERVFAIL` |

Fallback DNS is independent of `proxy_dns` and uses `fallback_dns_interface`. Point it at another resolver; configuring it to loop back into this listener can create a forwarding loop.

## Cache and answers

Concurrent allowed requests for the same domain share an in-flight lookup. A fresh, valid cache entry returns the selected IP and protocol without new probes.

`ttl` controls the internal selected-IP cache lifetime. `answer_ttl` controls the TTL of the returned A record. These are separate: `ttl=24h` does not make a client's answer TTL 24 hours.

Fresh selection follows collected candidate order rather than latency ranking. The selected response contains **one** A record even when `reachable.hosts` contains several eligible addresses for the domain. The cache is held in memory and is rebuilt after a process restart.

## Outputs and failure meaning

Completed checks classify domains and IPs and update configured output files. An IP can be reachable by TCP while its domain has no eligible TLS/HTTP candidate. DNS discovery with no candidates is inconclusive and preserves existing domain status. A fallback answer does not prove that IPScoutDNS's probes found a working IP.

See [Reachability probes](https://github.com/rashidbestry/IPScoutDNS/wiki/Reachability-probes), [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging), and the [flowchart](https://github.com/rashidbestry/IPScoutDNS/wiki/FLOWCHART).

Sources: [request handler and selection](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/resolver.go), [startup and listeners](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/main.go), [cache](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/cache.go).
