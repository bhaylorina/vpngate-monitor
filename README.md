# 🛡️ VPN Gate Monitor

> **Once a day** this repo fetches the complete public [VPN Gate](https://www.vpngate.net/en/) server list, **cleans, deduplicates and archives** it — and then does the part that matters: it **opens a real OpenVPN tunnel to every single listed server**, verifies that traffic genuinely exits through it, checks *where* it exits, and measures real download throughput.
>
> **Everything below this line is the auto-generated living report. No hand-edited numbers.**

[![pipeline](https://github.com/bhaylorina/vpngate-monitor/actions/workflows/vpngate.yml/badge.svg)](https://github.com/bhaylorina/vpngate-monitor/actions/workflows/vpngate.yml)
[![servers tracked](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbhaylorina%2Fvpngate-monitor%2Fmain%2Fbadges%2Fservers.json)](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/badges/servers.json)
[![verified alive](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbhaylorina%2Fvpngate-monitor%2Fmain%2Fbadges%2Falive.json)](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/badges/alive.json)
[![avg measured speed](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbhaylorina%2Fvpngate-monitor%2Fmain%2Fbadges%2Fspeed.json)](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/badges/speed.json)
[![last run](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fbhaylorina%2Fvpngate-monitor%2Fmain%2Fbadges%2Fupdated.json)](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/badges/updated.json)

## 📊 Latest results

| | |
|---|---|
| **Run** | [#55 · view run](https://github.com/bhaylorina/vpngate-monitor/actions/runs/48030381536) · 2026-12-08 09:32:34 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **98** |
| **Duplicates removed** | 0 exact + 0 same-IP |
| **Servers tested** | **13 of 3,000** — all 98 current + 2,902 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **5** — 1 from the current list + 4 historical ♻️ |
| **❌ Dead / unusable** | 8 |
| **Usability** | **1.0%** of everything VPN Gate lists right now actually works |
| **⚡ Measured speed (avg / median / max)** | **11.5 / 11.6 / 17.8 Mbps** |
| **🚀 Fastest verified** | **vpn929411652-udp** · 🇮🇳 India · **17.8 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 2.9 s |
| **Untested** | 2,987 |

## 🚀 Fastest verified servers

| # | Server | Country | List | Endpoint | Handshake | Measured ↓ | Claimed ↓ | Score |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn929411652-udp` | 🇮🇳 India | ♻️ historical | `27.4.116.188:1342`/udp | 2.3s | **17.8 Mbps** | 10.0 Mbps | 150,000 |
| 2 | `vpn368881682-udp` | 🇮🇳 India | ♻️ historical | `106.51.189.183:1407`/udp | 2.3s | **16.3 Mbps** | 10.0 Mbps | 150,000 |
| 3 | `vpn929411652` | 🇮🇳 India | 📋 current | `27.4.116.188:1612`/tcp | 3.5s | **11.6 Mbps** | 73.3 Mbps | 727,342 |
| 4 | `vpn368881682` | 🇮🇳 India | ♻️ historical | `106.51.189.183:1531`/tcp | 3.3s | **10.4 Mbps** | 56.9 Mbps | 611,038 |
| 5 | `vpn359610091-udp` | 🇮🇳 India | ♻️ historical | `103.172.220.133:1195`/udp | 3.3s | **1.2 Mbps** | 10.0 Mbps | 150,000 |

*Measured = 5 MB download through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `vpn929411652` | 🇮🇳 IN | 727,342 | 73.3 Mbps | 11.6 Mbps | 41 | 13.3 h | 2weeks |
| 2 | `vpn368881682` | 🇮🇳 IN | 611,038 | 56.9 Mbps | 10.4 Mbps | 30 | 0.0 h | 2weeks |
| 3 | `vpn929411652-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 17.8 Mbps | 1 | 1.0 h | 2weeks |
| 4 | `vpn368881682-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 16.3 Mbps | 1 | 1.0 h | 2weeks |
| 5 | `vpn359610091-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 1.2 Mbps | 1 | 1.0 h | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 1,186 | 0 | 0.0 Mbps | `` |
| 🇰🇷 Korea Republic of (KR) | 1,031 | 0 | 0.0 Mbps | `` |
| 🇷🇺 Russian Federation (RU) | 289 | 0 | 0.0 Mbps | `` |
| 🇹🇭 Thailand (TH) | 207 | 0 | 0.0 Mbps | `` |
| 🇺🇸 United States (US) | 70 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 64 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 24 | 5 | 17.8 Mbps | `vpn929411652-udp` |
| 🇬🇧 United Kingdom (GB) | 12 | 0 | 0.0 Mbps | `` |
| 🇦🇺 Australia (AU) | 10 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 10 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 10 | 0 | 0.0 Mbps | `` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 9 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 6 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 5 | 0 | 0.0 Mbps | `` |
| 🇦🇷 Argentina (AR) | 4 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 4 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 3 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇪 Peru (PE) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 3 | 0 | 0.0 Mbps | `` |
| 🇸🇪 Sweden (SE) | 3 | 0 | 0.0 Mbps | `` |
| 🇺🇦 Ukraine (UA) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 2 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇪 Estonia (EE) | 2 | 0 | 0.0 Mbps | `` |
| 🇫🇮 Finland (FI) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇺 Hungary (HU) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 2 | 0 | 0.0 Mbps | `` |
| 🇱🇻 Latvia (LV) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇦 Saudi Arabia (SA) | 2 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 1 | 0 | 0.0 Mbps | `` |
| 🇦🇱 Albania (AL) | 1 | 0 | 0.0 Mbps | `` |
| 🇦🇹 Austria (AT) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇿 Czech Republic (CZ) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇰 Denmark (DK) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇷 Greece (GR) | 1 | 0 | 0.0 Mbps | `` |
| … | +13 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn359610091-udp` | 🇮🇳 IN | 10 Mbps | 1.2 Mbps | 12% |
| `vpn929411652` | 🇮🇳 IN | 73 Mbps | 11.6 Mbps | 16% |
| `vpn368881682` | 🇮🇳 IN | 57 Mbps | 10.4 Mbps | 18% |
| `vpn368881682-udp` | 🇮🇳 IN | 10 Mbps | 16.3 Mbps | 163% |
| `vpn929411652-udp` | 🇮🇳 IN | 10 Mbps | 17.8 Mbps | 178% |

Most honest of this round: `vpn929411652-udp` (18 Mbps), `vpn368881682-udp` (16 Mbps), `vpn368881682` (10 Mbps), `vpn929411652` (12 Mbps), `vpn359610091-udp` (1 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 78 runs): `██▇▆▆▃▅▆▅▅▅█▅▅▅▅▅▅▅▅▅▅▅▄▅▄▃▃██▆█████▅▅█▄▄▁▄▂▅▅▆▅▄▄▄▃▃▃▁▃▁▃▁▂▂▂▂▂▃▁▃▃▁▄▁▂▂▂▂▁▄▂`

Avg measured speed (Mbps): `▆▆▅▆▅▇▇▆▅▆▅▆▆▆▆▇▆██▆▇▇▆▇▆▅▅█▇▆▇▇▅▄▆▇▆█▇▆▆▇█▅▅▇█▇▂█▁▆▆▅▇▅▆▇▇▇▇▆▄▆█▃▁▁▁▁▄▁`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-07 18:14:46 UTC | 98 | 2 | 17% | 0.9 | 1.2 | 0 |
| 2026-12-07 05:51:17 UTC | 91 | 4 | 33% | 6.9 | 14.6 | 0 |
| 2026-12-06 23:51:44 UTC | 98 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-12-06 15:05:47 UTC | 92 | 2 | 15% | 0.9 | 1.4 | 0 |
| 2026-12-06 05:28:58 UTC | 94 | 2 | 14% | 0.5 | 0.7 | 0 |
| 2026-12-05 23:45:37 UTC | 89 | 2 | 14% | 1.0 | 1.5 | 0 |
| 2026-12-05 15:05:55 UTC | 93 | 2 | 14% | 0.7 | 1.0 | 0 |
| 2026-12-05 00:32:21 UTC | 93 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-12-04 12:37:42 UTC | 96 | 4 | 33% | 6.1 | 12.9 | 0 |
| 2026-12-03 19:16:21 UTC | 91 | 1 | 9% | 16.3 | 16.3 | 0 |
| 2026-12-02 14:50:15 UTC | 94 | 2 | 20% | 10.9 | 13.1 | 0 |
| 2026-12-01 13:52:51 UTC | 93 | 2 | 20% | 8.2 | 13.6 | 0 |
| 2026-11-30 18:08:29 UTC | 97 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-11-30 05:49:52 UTC | 94 | 3 | 25% | 12.1 | 15.2 | 0 |
| 2026-11-29 23:39:06 UTC | 93 | 2 | 17% | 13.3 | 16.8 | 0 |

## ⚙️ How the pipeline works

```mermaid
flowchart LR
    C["cron: daily 03:23 UTC"] --> F["fetch vpngate.net CSV API"]
    F --> L["log raw + meta"]
    L --> CL["clean + type-check"]
    CL --> D["dedupe hostname + IP"]
    D --> A["archive .csv.gz snapshot"]
    D --> T["REAL test: OpenVPN tunnel per server<br/>egress + geo + throughput"]
    T --> R["report: README + badges + history"]
    R --> P["commit and push"]
```

1. **Fetch** — `GET /api/iphone/` with retries and endpoint fallback; responses are validated (the API sometimes serves an empty placeholder page to datacenter IPs) and the raw bytes are logged and hashed (sha256).
2. **Clean** — parse the special CSV (`*vpn_servers` marker, `#`-prefixed header), type-check every numeric field, validate IPs, drop broken rows, strip noise.
3. **Dedupe** — remove exact `(HostName, IP)` duplicates, then same-IP entries keeping the highest-scoring one.
4. **Archive** — every run writes an immutable gzipped snapshot to `archive/` (auto-pruned to the newest 360 ≈ 90 days).
5. **Test — the real deal.** For **every** server, every run — not just the API's current list, but **the union of every server that has ever appeared** within the 30-day recall window (kept in `data/known_servers.json`): decode the shared VPN Gate OpenVPN template (all servers ship the same CA + dummy client cert — verified), rebuild each server's config with its remembered `(proto, port)`, force it onto a per-worker `tun` device, disable pushed routes, pin two /32 routes through the tunnel to per-worker Cloudflare anycast IPs, wait for *Initialization Sequence Completed*, then verify egress (`cdn-cgi/trace` through the tunnel must return a foreign exit IP + real exit country) and measure a 5 MB download through the same tunnel. Up to 48 isolated tunnels run in parallel; a server that never completes the handshake is hard-killed after 25 s.
6. **Report** — this README, four live badges, `latest.json`, `summary.json` and the `history.jsonl` log are regenerated and committed by `github-actions[bot]`.

## 📁 Data files & programmatic use

All results are in this repo — hotlink them straight from `https://github.com/bhaylorina/vpngate-monitor`:

- [`data/latest.json`](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/data/latest.json) — the merged dataset: every cleaned server + its latest real test result
- [`data/servers_clean.csv`](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/data/servers_clean.csv) — cleaned, deduplicated server list (no bulky config blobs)
- [`data/summary.json`](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/data/summary.json) — compact run summary with failure breakdown
- [`data/history.jsonl`](https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/data/history.jsonl) — one JSON line per run, append-only
- [`archive/`](https://github.com/bhaylorina/vpngate-monitor/tree/main/archive) — immutable gzipped snapshots of every run
- full logs, raw API response and per-server error details are attached to each [Actions run](https://github.com/bhaylorina/vpngate-monitor/actions) as artifacts (30-day retention)

Grab a working VPN right now:

```bash
curl -s https://raw.githubusercontent.com/bhaylorina/vpngate-monitor/main/data/latest.json \
  | python3 -c "import json,sys;[print(s['IP'],s['CountryShort'],s['test']['download_mbps'],'Mbps') for s in json.load(sys.stdin) if s['test'] and s['test']['alive']]" \
  | sort -k3 -nr | head
```

Field units: `Score` points · `Ping` ms · `Speed` bit/s (self-reported) · `Uptime` ms · `TotalUsers` count · `TotalTraffic` bytes · `download_mbps` Mbps (measured through the tunnel).

## 🔬 Methodology & caveats

- **Real tunnels, not CSV checks.** A server only counts as alive if OpenVPN completed its handshake *and* an HTTPS request bound to the tunnel egressed with a foreign IP. A server whose tunnel silently black-holes traffic fails the egress step and is reported dead.
- **No DNS through the VPN.** Test destinations are pinned with `curl --resolve` to per-worker Cloudflare anycast addresses, so a broken/hijacking VPN DNS can never fake a success.
- **Throughput** is one 5 MB download to `speed.cloudflare.com` through the live tunnel — a sample, not a lab measurement.
- **Vantage point**: GitHub Actions runners (Azure, usually US/EU). A server that is slow from there may be fast from your country, and vice versa.
- **Fairness**: volunteer servers are shared — measured speeds dip when many clients are connected (`NumVpnSessions` is listed).
- **Security**: test traffic is TLS to Cloudflare only; we never send anything sensitive through volunteer servers. Neither should you — assume the operator can see traffic metadata.

## ⚠️ Disclaimer

- [VPN Gate](https://www.vpngate.net/en/) is an academic experiment by the University of Tsukuba, Japan (Daiyuu Nobori & co). This project is an independent monitor of its public API and is **not affiliated** with it.
- VPN servers are run by volunteers; some keep connection logs (see `LogType`). Use them legally and responsibly; do not route anything private or illegal through them.
- Data is provided **as-is** for research/educational purposes.

## 📄 License

Code: MIT. Data: originates from VPN Gate's public API — respect their terms.

---
*Auto-generated by [run #55](https://github.com/bhaylorina/vpngate-monitor/actions/runs/48030381536) at 2026-12-08 09:33:38 UTC. Next scheduled run: daily at 03:23 UTC.*
