# OpenWrt

Releases provide IPKs for opkg firmware, APKs for APK firmware, and manual-install archives. Use the package architecture reported by the device; package names identify architectures, not board families.

## Install an IPK

Check the device architecture:

```sh
opkg print-architecture
```

Choose a matching supported alias, then replace the placeholders below. `VERSION` excludes the leading `v`:

```sh
VERSION="<version>"
ARCH="<device-architecture>"
wget "https://github.com/rashidbestry/IPScoutDNS/releases/download/v${VERSION}/ipscoutdns-${VERSION}-openwrt-${ARCH}.ipk"
opkg install "./ipscoutdns-${VERSION}-openwrt-${ARCH}.ipk"
```

Examples of catalog aliases include `x86`, `x86_64`, `mips_24kc`, `mipsel_24kc`, `arm_cortex-a9` and `aarch64_cortex-a53`.

## Install an APK

```sh
apk --print-arch
```

For a matching alias in the APK catalog:

```sh
VERSION="<version>"
ARCH="$(apk --print-arch)"
wget "https://github.com/rashidbestry/IPScoutDNS/releases/download/v${VERSION}/ipscoutdns-${VERSION}-openwrt-${ARCH}.apk"
apk add --allow-untrusted "./ipscoutdns-${VERSION}-openwrt-${ARCH}.apk"
```

`--allow-untrusted` permits an APK without a trusted package signature. Use the release asset for the actual device architecture. Historical opkg-only aliases may not have APK assets; use the matching manual archive if needed.

## CPU families and manual archives

| CPU family | Archive suffix | Example package alias |
| --- | --- | --- |
| 32-bit x86 | `386` | `x86` (IPK), `i386_pentium4` |
| 64-bit x86 | `amd64` | `x86_64` |
| ARM, little-endian | `arm` | `arm_cortex-a9` |
| ARM64 | `arm64` | `aarch64_generic` |
| MIPS, big-endian | `mips` | `mips_24kc` |
| MIPS, little-endian | `mipsle` | `mipsel_24kc` |
| MIPS64, big-endian | `mips64` | `mips64_mips64r2` |
| MIPS64, little-endian | `mips64le` | `mips64el_mips64r2` |
| RISC-V64 | `riscv64` | `riscv64_generic` |
| LoongArch64 | `loong64` | `loongarch64_generic` |

The [architecture catalog](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/packaging/openwrt/architectures.json) lists all IPK/APK aliases. `aarch64_generic` is not limited to Rockchip boards. Match CPU family and byte order for manual archives.

A manual archive is named `ipscoutdns-<version>-openwrt-<CPU-family>.tar.gz`. It contains installed `usr/` and `etc/` paths, unlike a regular Linux archive. For a **fresh installation**, extract into a temporary directory and copy explicitly:

```sh
mkdir -p /tmp/ipscoutdns-install
tar -xzf ipscoutdns-<version>-openwrt-<CPU-family>.tar.gz -C /tmp/ipscoutdns-install
cp /tmp/ipscoutdns-install/usr/bin/ipscoutdns /usr/bin/ipscoutdns
mkdir -p /etc/ipscoutdns
cp /tmp/ipscoutdns-install/etc/ipscoutdns.conf /etc/ipscoutdns.conf
cp /tmp/ipscoutdns-install/etc/ipscoutdns/*.txt /etc/ipscoutdns/
cp /tmp/ipscoutdns-install/etc/init.d/ipscoutdns /etc/init.d/ipscoutdns
mkdir -p /usr/share/ipscoutdns
cp /tmp/ipscoutdns-install/usr/share/ipscoutdns/ca-certificates.crt /usr/share/ipscoutdns/
chmod +x /usr/bin/ipscoutdns /etc/init.d/ipscoutdns
```

For upgrades, retain existing config/domain files instead of copying the fresh-install versions over them. Stop the service before replacing its binary, then restart explicitly afterward.

## Configure and start

| Item | Installed path |
| --- | --- |
| Binary | `/usr/bin/ipscoutdns` |
| Config | `/etc/ipscoutdns.conf` |
| Active/Passive lists | `/etc/ipscoutdns/active-domains.txt`, `/etc/ipscoutdns/passive-domains.txt` |
| Init service | `/etc/init.d/ipscoutdns` |
| Bundled roots | `/usr/share/ipscoutdns/ca-certificates.crt` |

Packages preserve the canonical config and domain files byte-for-byte. Default relative domain filenames resolve under `/etc/ipscoutdns/` when the package binary loads `/etc/ipscoutdns.conf`.

Edit the config before starting. The sample listener is `127.0.0.1:53`; dnsmasq may already occupy that port. Choose a free address/port, such as `127.0.0.1:5354`, and configure any forwarding separately. Passive mode opens no listener. The sample also expects a SOCKS5 server at `127.0.0.1:1080`; configure it or empty `proxy_dns` as described in [Installation](https://github.com/rashidbestry/IPScoutDNS/wiki/Installation).

Release packages leave boot startup disabled after installation:

```sh
/etc/init.d/ipscoutdns start
/etc/init.d/ipscoutdns enable
```

On procd firmware, inspect the service and system logs:

```sh
/etc/init.d/ipscoutdns status
logread -e ipscoutdns
```

On classic init firmware, use `pidof ipscoutdns` to check the process. The 12.09 init fallback supports start/stop/reload and boot enable/disable, but has no automatic crash respawn. Procd firmware manages respawn.

After changing config, use `restart`. `reload` uses procd's tracked-file change detection for the packaged config/domain paths; it does not watch files automatically. For custom domain-list paths, use `restart` when a restart is needed. Passive also reloads its list each pass.

```sh
/etc/init.d/ipscoutdns restart
/etc/init.d/ipscoutdns stop
/etc/init.d/ipscoutdns disable
```

IPScoutDNS reads a flat config at startup; it does not use UCI or SIGHUP to reload settings.

## Clock, certificates and storage

The service selects bundled Mozilla roots with `SSL_CERT_FILE`, preserving an explicit override. A manual launch on firmware without system roots needs:

```sh
SSL_CERT_FILE=/usr/share/ipscoutdns/ca-certificates.crt /usr/bin/ipscoutdns --config /etc/ipscoutdns.conf
```

Keep the clock and certificate bundle current for DoH HTTPS verification. Package upgrades refresh the bundled roots; restart the service to use the new binary.

Passive daily schedules read the router timezone from `/etc/TZ`, unless `TZ` overrides it. Restart after timezone changes. Runtime files live in `/tmp/ipscoutdns/`; persistent output/log copies use `/etc/ipscoutdns/outputs/` and `/etc/ipscoutdns/logs/`. See [Passive mode](https://github.com/rashidbestry/IPScoutDNS/wiki/Passive-mode) and [Outputs and logging](https://github.com/rashidbestry/IPScoutDNS/wiki/Outputs-and-logging).

## Compatibility and small devices

The repository documents QEMU lifecycle smoke coverage for original OpenWrt 12.09 and 14.07 **x86** images with 64 MiB RAM, including installation, fallback DNS, service lifecycle, config preservation and removal. That does not establish physical-device coverage, full probe-workload memory requirements, or compatibility for every architecture/firmware pair. Other targets require device testing. Use the runtime/CPU requirements in the [packaging guide](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/packaging/openwrt/README.md).

For a small device, start with lower concurrency and measure the actual workload:

```ini
parallel_tests=2
dns_query_parallel=2
passive_resolve_parallel=1
save_logs=false
```

Packaging does not silently reduce sample settings. Normal version upgrades are preferred on the 14.07 baseline; the packaging guide records an opkg crash with `--force-reinstall`.

Sources: [packaging guide](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/packaging/openwrt/README.md), [service script](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/packaging/openwrt/files/ipscoutdns.init), [package workflow](https://github.com/rashidbestry/IPScoutDNS/blob/c44a2bb64f785f8b0c253a404f575731f668ca38/.github/workflows/openwrt-package.yml).
