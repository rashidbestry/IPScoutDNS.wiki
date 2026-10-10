# Configuration

Use the [canonical sample](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/config/ipscoutdns.conf) as a starting point. Both modes use the same flat `key=value` format. Section headers such as `[server]` are rejected. Unknown settings stop startup.

## Syntax

Use `#` or `;` at the start of a line for a comment. Put explanatory comments on separate lines from settings. Durations use Go syntax, such as `3s`, `30m` or `24h`; use `24h` rather than `1d`. Use `true`/`false` for probe and log switches.

Resolver lists contain comma-separated entries:

```ini
direct_dns={
    8.8.8.8,
    1.1.1.1
}
```

To empty a resolver list, use a two-line block with `{` and `}` on separate lines. Replace the original list rather than adding another list later in the file.

Command blocks contain one whole shell command per line, without commas:

```ini
pre_launch_commands={
}

passive_post_commands={
    /etc/init.d/dnsmasq reload
}
```

The POST example is for a Linux/OpenWrt deployment that needs a dnsmasq reload after a scan. See [Passive mode](https://github.com/rashidbestry/IPScoutDNS/wiki/Passive-mode) for hook order and failures.

## Config and input paths

The first applicable config selection wins:

1. `--config <path>`.
2. `IPSCOUTDNS_CONFIG`, then legacy `IPSELECTOR_CONFIG`.
3. `config/ipscoutdns.conf` in the working directory.
4. Legacy `ipscoutdns.conf` in the working directory.
5. `/etc/ipscoutdns.conf` on Unix, or `IPScoutDNS/ipscoutdns.conf` under the Windows user config directory.

An explicit override is used as given; an unreadable override does not silently fall back to another file. Relative domain-list paths resolve beside the selected config, independently of the working directory. In an OpenWrt package build using `/etc/ipscoutdns.conf`, the default filenames `active-domains.txt` and `passive-domains.txt` resolve under `/etc/ipscoutdns/`. Other relative input paths resolve beside the config.

Output settings choose **filenames**. The platform selects their directories, even if a directory was included in the configured value. See [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging).

## Modes and scheduling

“Built-in” means the value when a key is omitted. “Sample” means the value in the shipped config. Required fields must be supplied.

| Key | Built-in | Sample | Meaning |
| --- | --- | --- | --- |
| `mode` | Required | `active` | Exactly one `active` or `passive` entry |
| `server` | `127.0.0.1:5354` | `127.0.0.1:53` | Active UDP/TCP listener, `host:port` |
| `ttl` | `24h` | `24h` | Selected-IP cache lifetime |
| `active_copy_interval` | `1h` | `24h` | OpenWrt Active output-copy interval |
| `active_domains_file` | Required in Active | `active-domains.txt` | Regex allowlist |
| `passive_domains_file` | Required in Passive | `passive-domains.txt` | Literal hostname list |
| `passive_resolve_time` | Blank | Blank | Daily local `HH:MM`; overrides interval scheduling |
| `passive_resolve_interval` | `24h` | `24h` | Wait after each interval-mode pass and POST |
| `passive_resolve_parallel` | `16` | `16` | Concurrent Passive domain jobs |
| `pre_launch_commands` | Empty | Empty | Ordered startup commands in either mode |
| `passive_post_commands` | Empty | Empty | Commands after a completed Passive pass and successful output copy |

Intervals and `ttl` must be positive. `passive_resolve_parallel` must be positive. Mode-specific validation still requires a positive Passive interval even when daily scheduling is selected.

## DNS and routing

| Key | Built-in | Sample | Meaning |
| --- | --- | --- | --- |
| `direct_dns` | Empty | `8.8.8.8`, `1.1.1.1` | Direct plain DNS resolver list |
| `proxy_dns` | Empty | IP and HTTPS DoH resolvers | Upstream DNS through SOCKS5 |
| `proxy_dns_address` | `127.0.0.1:1080` | Same | SOCKS5 server for `proxy_dns` |
| `direct_dns_interface` | Blank/system choice | `default` | Direct DNS interface name or source IP |
| `fallback_dns` | `127.0.0.1:53053` | `8.8.8.8:53` | Active fallback destination, `host:port` |
| `fallback_dns_interface` | Blank/system choice | `default` | Fallback interface name or source IP |
| `dns_timeout` | `3s` | `3s` | Network timeout per upstream request, excluding slot wait |
| `dns_query_parallel` | `4` | `4` | Global upstream query limit; `0` is unlimited |
| `answer_ttl` | `300` | `300` | TTL of a selected A answer, in seconds |

At least one resolver must be supplied in `direct_dns` or `proxy_dns`. `dns_timeout` and `answer_ttl` must be positive. `dns_query_parallel` may be zero but cannot be negative. [DNS and routing](https://github.com/rashidbestry/IPScoutDNS/wiki/DNS-and-routing) explains the implemented transports and independent routes.

## Reachability probes

| Key | Built-in | Sample | Meaning |
| --- | --- | --- | --- |
| `tcp_port` | `443` | `443` | TCP/TLS target port; HTTP uses port 80 separately |
| `tcp_route` | `direct` | `direct` | `direct` or SOCKS5 `proxy` route |
| `tcp_proxy` | Inherits DNS SOCKS5 address | `127.0.0.1:1080` | SOCKS5 server for proxy probes |
| `direct_tcp_interface` | Blank/system choice | `default` | Source selector for direct TCP/TLS/HTTP/ICMP |
| `direct_tcp_mark` | `0` | `0` | Linux/OpenWrt direct TCP/TLS/HTTP socket mark |
| `tcp_timeout` | `3s` | `3s` | Per-candidate TCP/TLS or HTTP timeout |
| `parallel_tests` | `16` | `16` | Concurrent candidate checks per domain |
| `hosts_max_ips_per_domain` | `8` | `8` | Successful-IP/host limit; `0` removes the cap |
| `tcp_probe` | `true` | `true` | TCP-only eligibility when TLS and HTTP are disabled |
| `tls_probe` | `true` | `true` | TLS handshake check |
| `http_probe` | `true` | `true` | HTTP reachability when no TLS-ready candidate exists |
| `icmp_probe` | `true` | `true` | Eligible direct-route system ping checks |
| `http_fallback_tls_alerts` | `2` | `2` | Distinct remote TLS `internal_error` threshold; `0` disables early HTTP |

`parallel_tests` and `tcp_timeout` must be positive. `tcp_port` is 1–65535. The host limit and early-fallback threshold cannot be negative. A nonzero socket mark is accepted only on Linux; decimal and hexadecimal values are supported. See [Reachability probes](https://github.com/rashidbestry/IPScoutDNS/wiki/Reachability-probes).

## Output and logging

| Key | Built-in | Sample | Meaning |
| --- | --- | --- | --- |
| `reachable_hosts` | Disabled/blank | `reachable.hosts` | Eligible `IP domain` mappings |
| `reachable_domains_file` | Disabled/blank | `reachable.domains` | Classified reachable domains |
| `unreachable_domains_file` | Disabled/blank | `unreachable.domains` | Classified unreachable domains |
| `reachable_ips_file` | Disabled/blank | `reachable.ips` | Classified reachable IPs |
| `unreachable_ips_file` | Disabled/blank | `unreachable.ips` | Classified unreachable IPs |
| `logs_enabled` | `true` | `true` | Runtime console logs; startup/config logs always appear |
| `save_logs` | `false` | `true` | Save logs independently of console settings |
| `log_max_size` | `10MB` | `2MB` | Saved-log rotation threshold |
| `log_keep_files` | `7` | `10` | Saved-log retention count |
| `active_log_copy_interval` | `1h` | `1h` | OpenWrt Active saved-log copy interval |

Blank output filenames disable their files. Output filenames must be distinct and must not conflict with protected inputs or the executable. Log size/count must be positive when saving; use positive copy intervals. See [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging).

## Compatibility aliases

Prefer the current names in new configs. The parser also supports:

| Current name | Accepted aliases |
| --- | --- |
| `server` | `address`, `listen` |
| `direct_dns_interface` | `dns_interface` |
| `fallback_dns_interface` | `fallback_interface` |
| `proxy_dns_address` | `dns_proxy_address`, `dns_proxy`, `dns_socks5` |
| `proxy_dns_port` | `dns_proxy_port` |
| `tcp_proxy` | `tcp_proxy_address`, `tls_proxy`, `tls_proxy_address` |
| `tcp_proxy_port` | `tls_proxy_port` |
| `tcp_port` | `tls_port` |
| `tcp_route` | `tls_route` |
| `tcp_timeout` | `tls_timeout` |
| `parallel_tests` | `max_parallel_tests` |
| `reachable_domains_file` | `reachable_domains` |
| `unreachable_domains_file` | `unreachable_domains` |
| `reachable_ips_file` | `reachable_ips` |
| `unreachable_ips_file` | `unreachable_ips` |

Optional separate DNS/probe proxy-port keys combine with their address settings. `domains_file` was removed and is rejected; use the mode-specific domain-file key.

Source: [config parser, defaults and validation](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/config.go).
