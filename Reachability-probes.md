# Reachability probes

The shared pipeline collects unique valid global-unicast IPv4 candidates from upstream A answers, tests enabled protocols, and selects the first eligible candidate in collected order. It does not rank candidates by latency. Resolver completion order can change candidate order between scans.

“Global-unicast” follows Go's IP classification; it does not by itself exclude private IPv4 ranges. Loopback, unspecified, multicast and non-IPv4 answers do not enter selection.

## Probe switches

```ini
tcp_probe=true
tls_probe=true
http_probe=true
icmp_probe=true
```

All four default to enabled. TLS and HTTP establish their own required TCP connections even when `tcp_probe=false`.

| Enabled service checks | Candidate eligible for selection and hosts mapping |
| --- | --- |
| TLS and HTTP | Successful TLS handshake, or successful HTTP fallback |
| TLS only | Successful TLS handshake |
| HTTP only, with or without TCP | Successful HTTP response |
| TCP enabled; TLS and HTTP disabled | Successful TCP connection on `tcp_port` |
| ICMP only, direct route | Successful ping |
| All probes disabled, or ICMP only on a proxy route | No eligible candidate |

If TLS or HTTP is enabled, TCP/ICMP reachability alone does not qualify the domain. With every probe disabled, no working IP is selected and previous domain status is preserved; Active requests use fallback.

## TCP and TLS

TCP/TLS connects to the candidate on `tcp_port` (default `443`) through the selected route. TLS uses that same connection and the domain as SNI, with TLS 1.2 or newer. The TLS reachability check disables certificate verification: its success establishes handshake reachability, not certificate validity. This differs from the verified HTTPS connection used for DoH.

If every TCP connection in a TCP/TLS round fails, the round is retried once before classification. A TLS-only failure after TCP success does not trigger this full-round retry.

### ALPN retry

A remote `insufficient_security` alert triggers one retry on a fresh connection advertising ALPN `h2` and `http/1.1`. The retry keeps the same candidate, hostname, port, route and source selector and shares the original candidate timeout. Success qualifies for `[TLS]`. Other alerts, EOFs and timeouts do not trigger this retry.

## HTTP fallback

When no TLS-ready candidate has been found and `http_probe=true`, IPScoutDNS tries separate connections to candidate **port 80**. It sends `HEAD /` with the domain as the Host header.

A valid final status from `200` through `599`, or `101`, counts as reachable. Redirects and error responses count; redirects are not followed. HTTP success qualifies for `[HTTP]` selection but does not establish HTTPS compatibility.

### Early HTTP

```ini
http_fallback_tls_alerts=2
```

When both TLS and HTTP are enabled, remote TLS `internal_error` alerts from that many distinct candidate IPs after TCP success can pause the remaining TLS checks, provided no TLS candidate succeeded and untested candidates remain.

If HTTP succeeds, selection uses HTTP and leaves remaining TLS checks unattempted. If HTTP fails, remaining TLS checks resume before final classification. Timeouts, EOFs and other TLS errors do not count toward the threshold. The counter resets each fresh resolution. `0` disables early fallback; normal HTTP fallback remains enabled by `http_probe`.

## ICMP and classification

Direct-route candidates checked without a successful TCP connection may receive a system ping when `icmp_probe=true` and the success quota has not been reached. Ping uses a one-second reply timeout and a two-second process deadline. It requires the system `ping` command and compatible source selection.

IP status and domain eligibility are separate:

- TCP success on either the TCP/TLS port or HTTP port records an IP reachable even if the service check fails.
- ICMP can mark an IP reachable without qualifying its domain when TCP/TLS/HTTP selection rules require another protocol.
- A domain is reachable when at least one candidate qualifies. Completed checks with none qualifying classify it unreachable.
- No IPv4 candidates, all probes disabled, or cancellation before classification leave domain status inconclusive.
- Candidates skipped because the success quota was reached remain unknown.

## Limits

| Key | Scope | Default / special value |
| --- | --- | --- |
| `dns_query_parallel` | Upstream DNS across the service | `4`; `0` unlimited |
| `passive_resolve_parallel` | Domain jobs per Passive pass | `16`; must be positive |
| `parallel_tests` | Concurrent candidate checks per domain | `16`; must be positive |
| `hosts_max_ips_per_domain` | Successful-IP and host-mapping cap per domain | `8`; `0` unlimited |
| `tcp_timeout` | Each TCP/TLS or HTTP candidate attempt | `3s`; must be positive |

Failures do not consume the success quota. Checks run in batches limited by the remaining quota, stopping further checks when enough eligible candidates have been found. A positive host limit refreshes that domain's mappings; `0` permits accumulation without a per-domain cap. Active still returns one selected A record.

Sources: [selection and batching](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/resolver.go), [TLS/HTTP probes](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/probe.go), [ICMP and host records](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/hosts.go). See the [flowchart](https://github.com/rashidbestry/IPScoutDNS/wiki/FLOWCHART).
