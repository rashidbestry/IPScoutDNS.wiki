# Installation

## Choose an archive

Download the matching asset from [GitHub Releases](https://github.com/rashidbestry/IPScoutDNS/releases/latest).

| Platform | Architectures | Archive filename |
| --- | --- | --- |
| Windows | `amd64`, `arm64` | `ipscoutdns-v<version>-windows-<architecture>.zip` |
| Linux | `amd64`, `arm64` | `ipscoutdns-v<version>-linux-<architecture>.tar.gz` |
| OpenWrt | Multiple CPU families and package aliases | See [OpenWrt installation](https://github.com/rashidbestry/IPScoutDNS/wiki/OpenWrt) |

Prebuilt binaries do not require Go. Extract the executable and `config/` folder together. ICMP probing uses the system `ping` command.

## Prepare the first run

Edit `config/ipscoutdns.conf`. Start with a free local port, such as:

```ini
mode=active
server=127.0.0.1:5354
tcp_route=direct
```

These are edits to the existing sample, not a complete replacement config. Replace existing entries rather than appending another `mode` line.

The sample contains proxy resolvers that expect a SOCKS5 server at `127.0.0.1:1080`. If you do not run that proxy, replace the entire `proxy_dns` block with:

```ini
proxy_dns={
}
```

Keep at least one usable resolver in `direct_dns`. Configure `fallback_dns` for requests that bypass filtering or find no working candidate. The sample Active allowlist contains `.*`, which matches every domain; edit `config/active-domains.txt` to narrow it if desired.

## Start

**Windows, PowerShell:**

```powershell
.\ipscoutdns.exe --config .\config\ipscoutdns.conf
```

**Linux:**

```sh
chmod +x ./ipscoutdns
./ipscoutdns --config ./config/ipscoutdns.conf
```

Use Ctrl+C to stop a foreground run. Startup logs show the selected config, mode, probe settings and timezone. Check for later UDP/TCP bind errors as well as the startup listening messages.

## Check a DNS answer

With the example listener above, query an allowed domain from a machine with `dig`:

```sh
dig @127.0.0.1 -p 5354 example.com A
dig @127.0.0.1 -p 5354 example.com A +tcp
```

These check both listeners. An answer can come from fallback; a `WORKING IP` or `CACHE HIT` log identifies a selected address. See [Active mode](https://github.com/rashidbestry/IPScoutDNS/wiki/Active-mode) before pointing a client or another resolver at the service.

On Windows without `dig`, use `nslookup example.com 127.0.0.1` when IPScoutDNS is configured on port 53. For another port, use interactive `nslookup`, set `port=5354`, select `server 127.0.0.1`, then query the domain.

## Config override

An explicit `--config` is convenient when launching from another directory. You can also set `IPSCOUTDNS_CONFIG`:

```powershell
$env:IPSCOUTDNS_CONFIG = 'C:\IPScoutDNS\config\ipscoutdns.conf'
.\ipscoutdns.exe
```

```sh
IPSCOUTDNS_CONFIG=/path/to/ipscoutdns.conf ./ipscoutdns
```

Domain-list paths resolve beside the config file. Linux output/log paths resolve from the process working directory. See [Configuration](https://github.com/rashidbestry/IPScoutDNS/wiki/Configuration) and [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging).

## Build from source

Install the Go version required by [go.mod](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/go.mod), then run from the repository root:

```sh
go test ./...
go build -o ipscoutdns .
```

On Windows, use `go build -o ipscoutdns.exe .`. Keep the repository's `config/` folder with the build. Local builds log release `dev` unless a version is supplied at build time. Regular Linux builds use the local output layout; OpenWrt package builds use a separate build flag and package layout.

Sources: [release workflow](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/.github/workflows/release.yml), [startup](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/main.go), [config selection](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/config.go).
