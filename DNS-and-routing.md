# DNS and routing

DNS discovery and reachability probing have independent routes. You can discover candidates through SOCKS5 while probing those candidates directly, or use a proxy for both.

## Upstream resolver transports

| Config setting | Resolver entry | Implemented path |
| --- | --- | --- |
| `direct_dns` | `8.8.8.8` or `8.8.8.8:53` | Plain DNS over direct UDP |
| `proxy_dns` | `8.8.8.8` or `8.8.8.8:53` | Plain DNS over TCP through SOCKS5 |
| `proxy_dns` | HTTPS URL ending in the provider's DoH path | DNS-over-HTTPS through SOCKS5 |
| `fallback_dns` | `8.8.8.8:53` | Direct UDP forwarding for Active requests |

Resolver entries without a port use port 53. DoH URLs in `direct_dns` are ignored. DoH requires an `https://` endpoint. The current configured paths do not implement native DNS-over-TLS (DoT); `tls_probe` checks candidate service reachability and is separate from DNS transport. A DoT-only port cannot be used as a plain DNS resolver merely by changing the port number.

## Direct DNS

Replace the corresponding sample settings:

```ini
direct_dns={
    8.8.8.8,
    1.1.1.1
}
direct_dns_interface=default
```

If you do not need proxy discovery, empty its original list:

```ini
proxy_dns={
}
```

At least one upstream resolver is required across the two lists. Public resolver availability and responses depend on the network; the sample endpoints are configuration examples, not a guarantee of reachability.

## SOCKS5 DNS and DoH

```ini
proxy_dns_address=127.0.0.1:1080
proxy_dns={
    8.8.8.8:53,
    https://dns.adguard-dns.com/dns-query
}
```

Run a SOCKS5 server at the configured address. The implementation supports SOCKS5 CONNECT with no authentication; username/password authentication is not implemented. For hostname targets such as DoH, the hostname is passed to the proxy.

DoH sends DNS wire messages as HTTPS POST requests. Its HTTPS connection verifies the endpoint's certificate, so it needs a suitable CA trust store and correct system clock. A `200` HTTP status alone is not enough: the response must decode to a DNS message with usable IPv4 answers. On OpenWrt, see [bundled roots and service setup](https://github.com/rashidbestry/IPScoutDNS/wiki/OpenWrt).

## Probe route

**Direct probes:**

```ini
tcp_route=direct
direct_tcp_interface=default
direct_tcp_mark=0
```

**SOCKS5 probes:**

```ini
tcp_route=proxy
tcp_proxy=127.0.0.1:1080
```

`tcp_route` applies to TCP, TLS and HTTP. ICMP is always skipped on proxy routes, even if `icmp_probe=true`; a direct ping is never used to validate a failed proxy connection. `tcp_proxy` can differ from the DNS proxy. When it is omitted, it inherits the DNS SOCKS5 address.

## Interface and source selection

| Key | Traffic affected |
| --- | --- |
| `direct_dns_interface` | Direct discovery DNS |
| `fallback_dns_interface` | Active fallback DNS |
| `direct_tcp_interface` | Direct TCP/TLS/HTTP and eligible ICMP |

Use `default` or blank for OS selection, a real interface name for source-address selection, or a local source IP. The source must be usable for the destination address family. Source binding does not create routes or firewall exceptions. These direct selectors do not bind SOCKS5 connections.

## Linux/OpenWrt socket mark

`direct_tcp_mark` applies a Linux socket mark to direct TCP/TLS/HTTP connections while preserving configured source binding. Use a value that your existing firewall/policy-routing rules recognize, for example:

```ini
direct_tcp_mark=255
```

`0xff` is the same value; `0` disables marking. Root or a suitable network capability is required. Marking failure fails the probe. The setting does not mark DNS, ICMP or SOCKS5 connections, and nonzero values are rejected on other operating systems. It does not install firewall rules.

## DNS concurrency and timeout

`dns_query_parallel=4` limits concurrent upstream requests across the service. Direct DNS, SOCKS5 DNS, DoH and Active fallback share the same limit. `0` means unlimited.

`dns_timeout` starts after acquiring a slot, so queued time does not consume the network timeout. A full discovery round can take longer than one `dns_timeout` when many resolvers must be queried. Remove consistently failing resolvers if they delay every scan. Shutdown cancels queued and running queries.

Sources: [upstream and fallback queries](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/resolver.go), [SOCKS5 transport](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/socks5.go), [source binding](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/interface.go), [Linux socket marking](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/tcp_mark_linux.go).
