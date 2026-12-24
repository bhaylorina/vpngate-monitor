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
| **Run** | [#92 · view run](https://github.com/bhaylorina/vpngate-monitor/actions/runs/51591261086) · 2026-12-24 13:08:14 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **94** |
| **Duplicates removed** | 0 exact + 0 same-IP |
| **Servers tested** | **13 of 3,000** — all 94 current + 2,906 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **5** — 1 from the current list + 4 historical ♻️ |
| **❌ Dead / unusable** | 8 |
| **Usability** | **1.1%** of everything VPN Gate lists right now actually works |
| **⚡ Measured speed (avg / median / max)** | **11.8 / 11.3 / 14.5 Mbps** |
| **🚀 Fastest verified** | **vpn393724795-udp** · 🇮🇳 India · **14.5 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.2 s |
| **Untested** | 2,987 |

## 🚀 Fastest verified servers

| # | Server | Country | List | Endpoint | Handshake | Measured ↓ | Claimed ↓ | Score |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn393724795-udp` | 🇮🇳 India | ♻️ historical | `183.82.144.243:1386`/udp | 2.5s | **14.5 Mbps** | 10.0 Mbps | 150,000 |
| 2 | `vpn368881682-udp` | 🇮🇳 India | ♻️ historical | `106.51.189.183:1407`/udp | 2.3s | **14.3 Mbps** | 10.0 Mbps | 150,000 |
| 3 | `vpn368881682` | 🇮🇳 India | ♻️ historical | `106.51.189.183:1531`/tcp | 3.8s | **11.3 Mbps** | 56.9 Mbps | 611,038 |
| 4 | `vpn393724795` | 🇮🇳 India | 📋 current | `183.82.144.243:1643`/tcp | 3.5s | **10.0 Mbps** | 48.3 Mbps | 635,248 |
| 5 | `vpn605649431` | 🇮🇳 India | ♻️ historical | `103.249.78.38:1472`/tcp | 3.8s | **8.8 Mbps** | 61.3 Mbps | 616,837 |

*Measured = 5 MB download through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `vpn393724795` | 🇮🇳 IN | 635,248 | 48.3 Mbps | 10.0 Mbps | 11 | 0.0 h | 2weeks |
| 2 | `vpn605649431` | 🇮🇳 IN | 616,837 | 61.3 Mbps | 8.8 Mbps | 1 | 0.0 h | 2weeks |
| 3 | `vpn368881682` | 🇮🇳 IN | 611,038 | 56.9 Mbps | 11.3 Mbps | 30 | 0.0 h | 2weeks |
| 4 | `vpn393724795-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 14.5 Mbps | 1 | 1.0 h | 2weeks |
| 5 | `vpn368881682-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 14.3 Mbps | 1 | 1.0 h | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 1,161 | 0 | 0.0 Mbps | `` |
| 🇰🇷 Korea Republic of (KR) | 1,085 | 0 | 0.0 Mbps | `` |
| 🇷🇺 Russian Federation (RU) | 268 | 0 | 0.0 Mbps | `` |
| 🇹🇭 Thailand (TH) | 177 | 0 | 0.0 Mbps | `` |
| 🇺🇸 United States (US) | 75 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 55 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 26 | 5 | 14.5 Mbps | `vpn393724795-udp` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 19 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 10 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 10 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 10 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 9 | 0 | 0.0 Mbps | `` |
| 🇦🇺 Australia (AU) | 7 | 0 | 0.0 Mbps | `` |
| 🇦🇷 Argentina (AR) | 6 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 5 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 5 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 5 | 0 | 0.0 Mbps | `` |
| 🇺🇦 Ukraine (UA) | 5 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 4 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 4 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 3 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇪 Peru (PE) | 3 | 0 | 0.0 Mbps | `` |
| 🇸🇦 Saudi Arabia (SA) | 3 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 3 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇬 Egypt (EG) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇺 Hungary (HU) | 2 | 0 | 0.0 Mbps | `` |
| 🇱🇻 Latvia (LV) | 2 | 0 | 0.0 Mbps | `` |
| 🇲🇲 Myanmar (MM) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇪 Sweden (SE) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇬 Singapore (SG) | 2 | 0 | 0.0 Mbps | `` |
| 🇧🇪 Belgium (BE) | 1 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇾 Cyprus (CY) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇰 Denmark (DK) | 1 | 0 | 0.0 Mbps | `` |
| … | +13 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn605649431` | 🇮🇳 IN | 61 Mbps | 8.8 Mbps | 14% |
| `vpn368881682` | 🇮🇳 IN | 57 Mbps | 11.3 Mbps | 20% |
| `vpn393724795` | 🇮🇳 IN | 48 Mbps | 10.0 Mbps | 21% |
| `vpn368881682-udp` | 🇮🇳 IN | 10 Mbps | 14.3 Mbps | 144% |
| `vpn393724795-udp` | 🇮🇳 IN | 10 Mbps | 14.5 Mbps | 145% |

Most honest of this round: `vpn393724795-udp` (15 Mbps), `vpn368881682-udp` (14 Mbps), `vpn393724795` (10 Mbps), `vpn368881682` (11 Mbps), `vpn605649431` (9 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 115 runs): `██▇▆▆▃▅▆▅▅▅█▅▅▅▅▅▅▅▅▅▅▅▄▅▄▃▃██▆█████▅▅█▄▄▁▄▂▅▅▆▅▄▄▄▃▃▃▁▃▁▃▁▂▂▂▂▂▃▁▃▃▁▄▁▂▂▂▂▁▄▂▄▁▄▃▁▄▄▂▂▄▃▁▄▄▅▃▄▄▁▁▃▄▂▂▂▂▂▁▁▃▁▄▁▂▄▂▁`

Avg measured speed (Mbps): `▅▅▄▅▄▆▅▅▄▅▄▅▅▅▅▆▅▆▆▅▅▆▅▆▅▅▄▇▅▅▆▆▄▄▅▅▅▇▆▅▅▆▇▄▄▆▇▆▂▆▁▅▅▅▆▄▅▆▆▆▆▅▄▅▇▃▁▁▁▁▃▁▅▁▃▄▁▄▄▁▄▄▃▁▅▄▅▄▅▄▁▄▅▄▄▄▄▄▁▁▆▁▄▁▁▄▁█`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-24 04:39:39 UTC | 98 | 1 | 9% | 20.0 | 20.0 | 0 |
| 2026-12-23 22:31:00 UTC | 93 | 1 | 10% | 0.5 | 0.5 | 0 |
| 2026-12-23 12:59:58 UTC | 99 | 3 | 30% | 8.7 | 13.0 | 0 |
| 2026-12-23 04:32:38 UTC | 95 | 2 | 17% | 1.4 | 2.5 | 0 |
| 2026-12-22 18:39:52 UTC | 93 | 1 | 8% | 0.4 | 0.4 | 0 |
| 2026-12-22 06:02:11 UTC | 94 | 4 | 36% | 8.1 | 11.4 | 0 |
| 2026-12-21 23:58:53 UTC | 95 | 1 | 9% | 0.5 | 0.5 | 0 |
| 2026-12-21 14:01:59 UTC | 87 | 3 | 27% | 13.0 | 17.7 | 0 |
| 2026-12-21 03:42:53 UTC | 94 | 1 | 9% | 0.3 | 0.3 | 0 |
| 2026-12-20 21:00:57 UTC | 91 | 1 | 9% | 0.5 | 0.5 | 0 |
| 2026-12-20 16:43:01 UTC | 96 | 2 | 18% | 8.7 | 17.0 | 0 |
| 2026-12-20 11:31:26 UTC | 95 | 2 | 18% | 8.9 | 17.4 | 0 |
| 2026-12-20 03:21:30 UTC | 96 | 2 | 18% | 9.5 | 18.5 | 0 |
| 2026-12-19 20:49:38 UTC | 96 | 2 | 18% | 8.0 | 15.6 | 0 |
| 2026-12-19 16:26:36 UTC | 98 | 2 | 15% | 8.5 | 16.6 | 0 |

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
*Auto-generated by [run #92](https://github.com/bhaylorina/vpngate-monitor/actions/runs/51591261086) at 2026-12-24 13:09:30 UTC. Next scheduled run: daily at 03:23 UTC.*
