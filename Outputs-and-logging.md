# Outputs and logging

Output config keys select filenames. IPScoutDNS selects their parent directory from the platform/build. Blank filenames disable individual output files.

## Files

| Sample filename | Config key | Format and meaning |
| --- | --- | --- |
| `reachable.hosts` | `reachable_hosts` | Eligible `IP domain` mappings |
| `reachable.domains` | `reachable_domains_file` | One classified reachable domain per line |
| `unreachable.domains` | `unreachable_domains_file` | One classified unreachable domain per line |
| `reachable.ips` | `reachable_ips_file` | One reachable IP per line |
| `unreachable.ips` | `unreachable_ips_file` | One unreachable IP per line |

Illustrative hosts-format entry:

```text
93.184.215.14 example.com
```

IP reachability and domain eligibility are different. A TCP connection may mark an IP reachable even when TLS/HTTP does not qualify the domain. Untested candidates and domains with no IPv4 candidates are not automatically unreachable.

A later classification removes the same domain/IP from its opposite status file. Active files retain results between resolutions; cache hits do not revalidate them. Passive clears runtime outputs before each valid pass and preserves saved logs. On Windows, cleanup removes only configured output files from the shared executable directory.

IPScoutDNS writes files but does not automatically replace the OS hosts file or configure dnsmasq to consume them.

## Directories

| Platform/build | Runtime outputs | Saved logs | Persistent copies |
| --- | --- | --- | --- |
| Windows | Beside executable | `logs/` beside executable | None |
| Regular Linux | `./outputs/` from working directory | `./logs/` from working directory | None |
| OpenWrt package build | `/tmp/ipscoutdns/` | `/tmp/ipscoutdns/` | Outputs: `/etc/ipscoutdns/outputs/`; logs: `/etc/ipscoutdns/logs/` |

Only OpenWrt builds made with `-X main.openWrtPackage=true` use the package layout and copying. An ordinary Linux build keeps its local layout even when launched on OpenWrt. Relative config paths and output paths use different bases; see [Configuration](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration).

## OpenWrt copies

| Mode | Output copies | Saved-log copies |
| --- | --- | --- |
| Active | At `active_copy_interval` | Separately at `active_log_copy_interval`, plus a final attempt on clean shutdown |
| Passive | After each completed pass, before POST | After POST and the next-pass message |

Active waits one interval before the first scheduled copy. The sample uses `active_copy_interval=24h` and `active_log_copy_interval=1h`; the built-in output-copy interval is `1h`. Runtime files in `/tmp` are not persistent across reboot. Persistent copies reflect the last successful copy, which may lag current runtime results.

If Passive output copying fails, POST is skipped. Copy failures are logged; later passes/copies can continue. Regular Linux and Windows write directly to their runtime directories and ignore these copying operations.

## Console and saved logs

```ini
logs_enabled=true
save_logs=true
log_max_size=2MB
log_keep_files=10
```

These are sample values. Built-in defaults are `logs_enabled=true`, `save_logs=false`, `log_max_size=10MB` and `log_keep_files=7`.

`logs_enabled` controls runtime console logs; startup/config messages always appear. `save_logs` independently saves startup and runtime messages. Turning the console off does not disable saved logs.

Log rotation keeps whole messages together. `log_keep_files` includes the current file. OpenWrt package builds also retain uncopied logs until a successful copy, so temporary retention can exceed the configured count. Size/count settings are inactive when log saving is disabled.

## Read a resolution summary

Illustrative success:

```text
- example.com: collected[12] reached[3] WORKING IP = 93.184.215.14 [TLS]
```

`collected` counts unique usable IPv4 candidates. `reached` counts eligible addresses found for host mappings. These are not the number of probe attempts. The selected protocol can be `TLS`, `HTTP`, `TCP` or `ICMP` according to enabled probes.

Illustrative failure:

```text
- example.com: collected[4] reached[0] TCP[] TLS[X] HTTP[X] ICMP[] NO WORKING IP
```

`X` means the stage was attempted without success. Empty brackets mean success, disabled or not attempted; they do not alone prove a successful stage.

A cache hit shows `CACHE HIT` with the cached IP/protocol and no new resolution summary. No-candidate domains produce no result summary. Normal resolution uses compact logging, suppressing per-candidate DNS/TLS/HTTP/ICMP diagnostics. Active fallback failures and file/copy failures can still appear separately.

Startup logs include the release version (`dev` for local builds), detected timezone, config path and configured limits. See [Troubleshooting](https://github.com/rashidbestry/IPScoutDNS/wiki/Troubleshooting) for interpreting failures.

Sources: [output paths and copying](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/outputs.go), [host/status files](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/hosts.go), [saved logs](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/logging.go), [summary formatting](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/logging_format.go).
