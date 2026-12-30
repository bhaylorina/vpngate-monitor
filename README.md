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
| **Run** | [#108 · view run](https://github.com/bhaylorina/vpngate-monitor/actions/runs/52680844623) · 2026-12-30 04:41:55 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **93** |
| **Duplicates removed** | 0 exact + 4 same-IP |
| **Servers tested** | **17 of 3,000** — all 93 current + 2,907 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **4** — 0 from the current list + 4 historical ♻️ |
| **❌ Dead / unusable** | 13 |
| **Usability** | **0.0%** of everything VPN Gate lists right now actually works |
| **⚡ Measured speed (avg / median / max)** | **9.7 / 10.8 / 15.6 Mbps** |
| **🚀 Fastest verified** | **vpn393724795-udp** · 🇮🇳 India · **15.6 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 2.9 s |
| **Untested** | 2,983 |

## 🚀 Fastest verified servers

| # | Server | Country | List | Endpoint | Handshake | Measured ↓ | Claimed ↓ | Score |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn393724795-udp` | 🇮🇳 India | ♻️ historical | `183.82.144.243:1386`/udp | 2.3s | **15.6 Mbps** | 10.0 Mbps | 150,000 |
| 2 | `vpn605649431-udp` | 🇮🇳 India | ♻️ historical | `103.249.78.38:1881`/udp | 2.8s | **10.8 Mbps** | 10.0 Mbps | 150,000 |
| 3 | `vpn605649431` | 🇮🇳 India | ♻️ historical | `103.249.78.38:1472`/tcp | 3.0s | **10.1 Mbps** | 63.4 Mbps | 612,242 |
| 4 | `vpn393724795` | 🇮🇳 India | ♻️ historical | `183.82.144.243:1643`/tcp | 3.8s | **2.4 Mbps** | 48.3 Mbps | 635,248 |

*Measured = 5 MB download through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `vpn393724795` | 🇮🇳 IN | 635,248 | 48.3 Mbps | 2.4 Mbps | 11 | 0.0 h | 2weeks |
| 2 | `vpn605649431` | 🇮🇳 IN | 612,242 | 63.4 Mbps | 10.1 Mbps | 0 | 0.0 h | 2weeks |
| 3 | `vpn393724795-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 15.6 Mbps | 1 | 1.0 h | 2weeks |
| 4 | `vpn605649431-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 10.8 Mbps | 1 | 1.0 h | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 1,190 | 0 | 0.0 Mbps | `` |
| 🇰🇷 Korea Republic of (KR) | 1,128 | 0 | 0.0 Mbps | `` |
| 🇷🇺 Russian Federation (RU) | 201 | 0 | 0.0 Mbps | `` |
| 🇹🇭 Thailand (TH) | 177 | 0 | 0.0 Mbps | `` |
| 🇺🇸 United States (US) | 77 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 55 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 23 | 4 | 15.6 Mbps | `vpn393724795-udp` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 19 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 11 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 7 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 7 | 0 | 0.0 Mbps | `` |
| 🇦🇺 Australia (AU) | 6 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 6 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 6 | 0 | 0.0 Mbps | `` |
| 🇺🇦 Ukraine (UA) | 6 | 0 | 0.0 Mbps | `` |
| 🇦🇷 Argentina (AR) | 5 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 5 | 0 | 0.0 Mbps | `` |
| 🇵🇪 Peru (PE) | 5 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 4 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 4 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 3 | 0 | 0.0 Mbps | `` |
| 🇲🇲 Myanmar (MM) | 3 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 3 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇪 Belgium (BE) | 2 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇬 Egypt (EG) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇸 Spain (ES) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇱🇻 Latvia (LV) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇦 Saudi Arabia (SA) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇬 Singapore (SG) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇾 Cyprus (CY) | 1 | 0 | 0.0 Mbps | `` |
| 🇬🇩 Grenada (GD) | 1 | 0 | 0.0 Mbps | `` |
| … | +16 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn393724795` | 🇮🇳 IN | 48 Mbps | 2.4 Mbps | 5% |
| `vpn605649431` | 🇮🇳 IN | 63 Mbps | 10.1 Mbps | 16% |
| `vpn605649431-udp` | 🇮🇳 IN | 10 Mbps | 10.8 Mbps | 108% |
| `vpn393724795-udp` | 🇮🇳 IN | 10 Mbps | 15.6 Mbps | 156% |

Most honest of this round: `vpn393724795-udp` (16 Mbps), `vpn605649431-udp` (11 Mbps), `vpn605649431` (10 Mbps), `vpn393724795` (2 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 131 runs): `██▇▆▆▃▅▆▅▅▅█▅▅▅▅▅▅▅▅▅▅▅▄▅▄▃▃██▆█████▅▅█▄▄▁▄▂▅▅▆▅▄▄▄▃▃▃▁▃▁▃▁▂▂▂▂▂▃▁▃▃▁▄▁▂▂▂▂▁▄▂▄▁▄▃▁▄▄▂▂▄▃▁▄▄▅▃▄▄▁▁▃▄▂▂▂▂▂▁▁▃▁▄▁▂▄▂▁▄▃▂▃▃▄▅▄▃▄▃▃▂▂▃▂`

Avg measured speed (Mbps): `▅▅▄▅▄▆▅▅▄▅▄▅▅▅▅▆▅▆▆▅▅▆▅▆▅▅▄▇▅▅▆▆▄▄▅▅▅▇▆▅▅▆▇▄▄▆▇▆▂▆▁▅▅▅▆▄▅▆▆▆▆▅▄▅▇▃▁▁▁▁▃▁▅▁▃▄▁▄▄▁▄▄▃▁▅▄▅▄▅▄▁▄▅▄▄▄▄▄▁▁▆▁▄▁▁▄▁█▅▃▆▄▄▄▅▅▅▃▄▄▄▃▄▄`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-29 22:59:51 UTC | 92 | 3 | 18% | 7.8 | 14.3 | 0 |
| 2026-12-29 14:26:48 UTC | 97 | 5 | 29% | 8.2 | 15.1 | 0 |
| 2026-12-29 01:26:17 UTC | 96 | 3 | 18% | 5.4 | 13.6 | 0 |
| 2026-12-28 15:26:02 UTC | 98 | 3 | 18% | 8.1 | 14.2 | 0 |
| 2026-12-28 04:25:29 UTC | 93 | 4 | 27% | 9.2 | 14.6 | 0 |
| 2026-12-27 21:49:55 UTC | 96 | 4 | 25% | 8.7 | 17.1 | 0 |
| 2026-12-27 12:33:52 UTC | 97 | 5 | 31% | 5.5 | 15.8 | 0 |
| 2026-12-27 03:57:26 UTC | 88 | 5 | 29% | 11.1 | 16.1 | 0 |
| 2026-12-26 21:18:58 UTC | 93 | 6 | 35% | 11.4 | 15.6 | 0 |
| 2026-12-26 12:20:05 UTC | 98 | 6 | 40% | 12.0 | 18.9 | 0 |
| 2026-12-26 04:18:15 UTC | 96 | 4 | 31% | 10.0 | 18.6 | 0 |
| 2026-12-25 22:25:42 UTC | 100 | 3 | 23% | 8.5 | 15.6 | 0 |
| 2026-12-25 12:58:41 UTC | 97 | 4 | 29% | 9.6 | 14.6 | 0 |
| 2026-12-25 04:20:25 UTC | 99 | 2 | 14% | 12.9 | 15.2 | 0 |
| 2026-12-24 22:26:23 UTC | 93 | 3 | 21% | 5.5 | 13.7 | 0 |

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
*Auto-generated by [run #108](https://github.com/bhaylorina/vpngate-monitor/actions/runs/52680844623) at 2026-12-30 04:43:11 UTC. Next scheduled run: daily at 03:23 UTC.*
