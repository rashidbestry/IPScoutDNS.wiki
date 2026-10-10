# IPScoutDNS

IPScoutDNS discovers IPv4 addresses for domains, tests their reachability, and selects a working address. Run it as an on-demand DNS server in **Active mode**, or scan a domain list on a schedule in **Passive mode**.

It combines direct and SOCKS5 upstream DNS discovery with configurable TCP, TLS, HTTP and ICMP probes. Selected addresses can be returned to DNS clients and saved as hosts mappings.

## Start here

1. [Install IPScoutDNS](https://github.com/rashidbestry/IPScoutDNS/wiki/Installation) on Windows, Linux or [OpenWrt](https://github.com/rashidbestry/IPScoutDNS/wiki/OpenWrt).
2. Edit the [configuration](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration) and choose [Active](https://github.com/rashidbestry/IPScoutDNS/wiki/Active-mode) or [Passive](https://github.com/rashidbestry/IPScoutDNS/wiki/Passive-mode) mode.
3. Choose [DNS and routing](https://github.com/rashidbestry/IPScoutDNS/wiki/DNS-and-routing) settings suitable for your network.
4. Check [outputs and logs](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging), then use [troubleshooting](https://github.com/rashidbestry/IPScoutDNS/wiki/Troubleshooting) if needed.

## Choose a mode

| | Active | Passive |
| --- | --- | --- |
| Trigger | Incoming DNS request | Immediate/interval pass or daily local time |
| Input domains | Regex allowlist | Literal hostnames |
| DNS listener | UDP and TCP | None |
| Candidate discovery | On demand, with a selected-IP cache | Fresh discovery each pass |
| When no IP qualifies | Forward request to fallback DNS | Save classified results; no fallback |
| Typical use | Serve filtered DNS answers | Generate hosts/domain/IP lists |

Only IPv4 A answers enter the reachability-selection pipeline. In Active mode, other query types and domains outside the allowlist are forwarded to `fallback_dns`.

## Documentation

| Page | Contents |
| --- | --- |
| [Installation](https://github.com/rashidbestry/IPScoutDNS/wiki/Installation) | Download, first run, query check and source builds |
| [Configuration](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration) | Format, paths, defaults and compatibility aliases |
| [Active mode](https://github.com/rashidbestry/IPScoutDNS/wiki/Active-mode) | Regex filtering, cache, DNS answers and fallback |
| [Passive mode](https://github.com/rashidbestry/IPScoutDNS/wiki/Passive-mode) | Domain lists, schedules and command hooks |
| [DNS and routing](https://github.com/rashidbestry/IPScoutDNS/wiki/DNS-and-routing) | Resolver transports, SOCKS5, interfaces and socket marks |
| [Reachability probes](https://github.com/rashidbestry/IPScoutDNS/wiki/Reachability-probes) | Selection rules, TLS retry, HTTP fallback and limits |
| [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging) | File formats, platform paths, copying and log summaries |
| [OpenWrt](https://github.com/rashidbestry/IPScoutDNS/wiki/OpenWrt) | Packages, manual installation, service and compatibility |
| [Troubleshooting](https://github.com/rashidbestry/IPScoutDNS/wiki/Troubleshooting) | Listener, resolver, probe, schedule and output problems |
| [Flowchart](https://github.com/rashidbestry/IPScoutDNS/wiki/FLOWCHART) | Current startup and resolution diagrams |

This wiki follows the reviewed source revision linked in the footer. Older releases may behave differently. Download binaries from [GitHub Releases](https://github.com/rashidbestry/IPScoutDNS/releases/latest); the project is [MIT licensed](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/LICENSE).
