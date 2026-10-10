# Troubleshooting

Start with the release version, selected config path, mode, routes and timezone shown in startup logs. Check runtime errors after the listening messages. [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging) explains the status summaries.

## Service will not start

| Error or symptom | Check |
| --- | --- |
| Config cannot be opened | Pass `--config` explicitly; check path and permissions |
| `mode is required` or duplicate mode | Supply one `mode=active` or `mode=passive` entry |
| Flat config/unsupported setting error | Remove section headers and use supported [keys](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration) |
| `domains_file was removed` | Use `active_domains_file` or `passive_domains_file` |
| No upstream resolver configured | Supply at least one `direct_dns` or `proxy_dns` entry |
| Domain file missing | Check the config-relative path or OpenWrt installed path |
| Invalid regex | Correct the Active allowlist; Passive accepts literal names only |
| PRE command failure | Check the reported command position, shell, path and service permissions |
| Output/log setup failure | Check writable directories and distinct output filenames |

Edit the original settings instead of appending another copy. Close all blocks. Use separate-line empty resolver blocks as shown in [Configuration](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration).

## UDP/TCP listener failure

Another DNS service may own the address or port. On Windows, inspect TCP and UDP separately:

```powershell
netstat -ano -p tcp
netstat -ano -p udp
```

Find the configured port in the local-address column and identify its PID in Task Manager. On Linux, `ss -lntup` can show listeners; OpenWrt firmware may provide `netstat -lntup`. Command availability varies with installed utilities.

A Windows access-denied bind error is not enough to conclude that elevation is the solution; inspect port ownership first. On OpenWrt, check whether dnsmasq already uses port 53. Choose a free listener port and retest both UDP and TCP. Passive mode does not bind DNS sockets.

## DNS answers arrive, but filtering does not run

- Confirm the client actually queries IPScoutDNS's address and port.
- Confirm the query type is A; non-A requests are forwarded.
- Check the Active regex allowlist. An empty file matches no domains; `.*` matches all.
- Look for `WORKING IP` or `CACHE HIT`; fallback can also return an answer.
- Restart after changing the Active allowlist or config.

## No IPv4 candidates or resolver failures

Verify the resolver from the same network and route. Distinguish a transport error, DNS failure code, and a valid response without usable A answers.

DoH belongs in `proxy_dns` and requires HTTPS. Check the SOCKS5 address, CONNECT support, CA roots and clock. The proxy must support no-authentication SOCKS5; credentials are not configured by this tool. An HTTP `200` response still needs a valid DNS body. HTTP `403`/`429`, malformed bodies and unsuitable IPv4 answers can produce no candidates.

No candidates leave domain reachability inconclusive and produce no result summary. Active falls back; Passive does not. Direct DNS and fallback use plain UDP, while proxy IP resolvers use DNS-over-TCP; see [DNS and routing](https://github.com/rashidbestry/IPScoutDNS/wiki/DNS-and-routing).

## Slow discovery or passes

`dns_timeout` is per upstream request after a global slot is acquired. A long resolver list can take several timeout periods to finish. Reduce consistently failing resolvers before increasing concurrency blindly.

Check the three separate limits: `dns_query_parallel`, `passive_resolve_parallel`, and `parallel_tests`. A positive `hosts_max_ips_per_domain` stops further candidate checks after enough successes. `0` disables the host cap; `dns_query_parallel=0` separately makes upstream DNS unlimited.

Hooks wait for each command to finish. A long POST command delays interval scheduling and can cause daily dates to be skipped.

## IP reachable, but no working domain

`reachable.ips` includes successful TCP connections and eligible ICMP checks. TLS/HTTP-enabled selection requires a successful service check, so the domain can remain unreachable despite a reachable IP.

`TCP[] TLS[X] HTTP[X]` can indicate TCP success followed by failing service checks. Empty brackets can also mean disabled or unattempted; they are not proof of success by themselves. Confirm the hostname, port, route and enabled probes.

A remote TLS `internal_error` can trigger early HTTP after the distinct-IP threshold. Other TLS errors do not count. A remote `insufficient_security` has a separate one-time ALPN retry. HTTP success uses port 80 and does not prove HTTPS compatibility. See [Reachability probes](https://github.com/rashidbestry/IPScoutDNS/wiki/Reachability-probes).

## Interface or socket-mark failure

Use an existing interface name or usable local source IP. Source and destination families must match. Source binding does not add routes. A nonzero `direct_tcp_mark` requires Linux and the permissions needed to set the mark, plus existing firewall/policy rules that interpret it. A marking failure fails the direct probe.

ICMP is skipped with `tcp_route=proxy`; no direct ping is substituted. For direct ICMP, check that `ping` is installed and that its configured source selector works on the OS.

## Passive schedule appears idle

With `passive_resolve_time` set, the service waits for the next daily local deadline instead of running immediately. Check `timezone` and `timezone_source` in startup logs, the system clock, `/etc/TZ` on OpenWrt, and any `TZ` override.

Leave `passive_resolve_time` blank for an immediate pass followed by interval waits. Daily mode ignores interval scheduling and skips missed dates. Config/timezone changes require a restart. A later invalid domain-list edit skips that pass; the first invalid pass stops startup.

## Outputs missing or stale

Check the actual platform directory rather than the config directory. Windows writes beside the executable; ordinary Linux uses working-directory `outputs/`; OpenWrt package builds use `/tmp/ipscoutdns/`.

Blank output settings disable files. Active records remain between resolutions; Passive clears results before valid passes. Cache hits do not re-probe. Unknown/untested results do not automatically produce unreachable entries.

On OpenWrt, `/etc` copies lag runtime files until the next successful scheduled copy or completed pass. The sample Active output interval is 24 hours. A reboot clears `/tmp`. POST is skipped after a failed Passive output copy; copy and permission errors are logged separately.

## Logs missing

Check `save_logs`, file/directory permissions and the [platform log paths](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging). Console suppression and file saving are independent. OpenWrt's persistent saved-log copies have their own schedule. Startup messages still appear with `logs_enabled=false`.

For procd service diagnostics:

```sh
/etc/init.d/ipscoutdns status
logread -e ipscoutdns
```

## Report a reproducible issue

Use the repository's [issue tracker](https://github.com/rashidbestry/IPScoutDNS/issues). Include the release version, OS/architecture (and OpenWrt firmware), mode, relevant settings, an affected domain, exact errors, and whether the same query succeeds through fallback. Omit credentials and unrelated private data.

Sources: [config validation](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/config.go), [listener setup](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/main.go), [DNS/probe selection](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/resolver.go), [Passive lifecycle](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/passive.go).
