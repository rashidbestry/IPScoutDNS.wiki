# Passive mode

Passive mode resolves a literal domain list in scheduled passes and writes output files. It opens no DNS listener and uses no fallback DNS. Each pass performs fresh discovery/probing, bypassing the Active cache.

## Domain list

Edit the existing config entries:

```ini
mode=passive
passive_domains_file=passive-domains.txt
passive_resolve_parallel=16
```

Put one hostname per line in `passive-domains.txt` beside the config:

```text
example.com
www.example.org
# A comment
```

Names are lowercased, a trailing dot is removed, and duplicates are removed. Use literal ASCII hostnames (punycode for international names). Regexes, URLs and IP addresses are rejected. The domain file is reloaded each pass, so edits take effect on the next pass without restarting the binary. Config changes require restart.

## Interval schedule

```ini
passive_resolve_time=
passive_resolve_interval=24h
```

The first pass starts immediately. The next starts after the previous pass, POST commands and final log-copy work complete, followed by the interval. Passes never overlap; this is a delay between passes, not a fixed start-to-start period.

## Daily schedule

```ini
passive_resolve_time=03:00
passive_resolve_interval=24h
```

The first pass waits for the next occurrence of 03:00 in the detected local timezone. `passive_resolve_interval` is ignored for scheduling while the daily time is set, although it must remain a valid positive config value.

Linux also reads OpenWrt's `/etc/TZ`, including POSIX daylight-saving rules. An explicit `TZ` environment value takes precedence. Check the detected timezone in startup logs; restart after timezone changes.

Daily waits recheck the OS clock at least every 30 seconds. A forward correction past the deadline starts one due pass; a backward correction postpones it. An attempted local date is not repeated. Missed dates, including those missed while commands run, are not replayed.

## Pass lifecycle and hooks

1. Load and validate the domain list.
2. Clear previous runtime outputs, preserving saved logs.
3. Resolve domains with fresh discovery and reachability checks.
4. Copy output files on OpenWrt package builds.
5. Run `passive_post_commands` if the pass completed and output copying succeeded.
6. Log the next pass and copy saved logs on OpenWrt package builds.
7. Wait for the next interval or daily deadline.

`pre_launch_commands` runs once before scheduling in either mode. POST runs after each eligible Passive pass. For example, on OpenWrt:

```ini
passive_post_commands={
    /etc/init.d/dnsmasq reload
}
```

This command reloads dnsmasq; consuming IPScoutDNS's generated files requires a separate dnsmasq configuration. IPScoutDNS does not automatically install or apply host mappings to another service.

Commands run sequentially in separate shells, inherit the service's environment/working directory/permissions, and wait for completion. Use one command per line without commas. Output is discarded; failures are reported by position. Empty lists disable hooks. PRE failures stop startup after the list; POST failures allow future passes. Shutdown cancels hooks.

## Failure and concurrency

A domain-list failure on the first pass stops the service. A later load failure skips the pass and preserves previous outputs. Cleanup failure stops the service. Output-copy failure skips POST; saved-log copying is still attempted after the completed pass. Skipped/interrupted passes do not run POST. Regular Linux and Windows do not copy outputs, but still run POST after a completed pass.

`passive_resolve_parallel` limits domain jobs. `parallel_tests` limits candidate checks within each domain. `dns_query_parallel` separately limits upstream DNS across all domains. Start with smaller values on devices with limited RAM; see [OpenWrt](https://github.com/rashidbestry/IPScoutDNS/wiki/OpenWrt).

Sources: [pass lifecycle](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/passive.go), [command hooks](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/commands.go), [timezone handling](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/timezone.go). See the [flowchart](https://github.com/rashidbestry/IPScoutDNS/wiki/FLOWCHART).
