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
| **Run** | [#115 · view run](https://github.com/bhaylorina/vpngate-monitor/actions/runs/53151383866) · 2027-01-01 14:24:35 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **94** |
| **Duplicates removed** | 0 exact + 1 same-IP |
| **Servers tested** | **15 of 3,000** — all 94 current + 2,906 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **4** — 0 from the current list + 4 historical ♻️ |
| **❌ Dead / unusable** | 11 |
| **Usability** | **0.0%** of everything VPN Gate lists right now actually works |
| **⚡ Measured speed (avg / median / max)** | **10.4 / 13.6 / 14.6 Mbps** |
| **🚀 Fastest verified** | **vpn929411652-udp** · 🇮🇳 India · **14.6 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.3 s |
| **Untested** | 2,985 |

## 🚀 Fastest verified servers

| # | Server | Country | List | Endpoint | Handshake | Measured ↓ | Claimed ↓ | Score |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn929411652-udp` | 🇮🇳 India | ♻️ historical | `115.97.244.95:1342`/udp | 2.3s | **14.6 Mbps** | 10.0 Mbps | 150,000 |
| 2 | `vpn605649431-udp` | 🇮🇳 India | ♻️ historical | `103.249.78.38:1881`/udp | 2.5s | **13.6 Mbps** | 10.0 Mbps | 150,000 |
| 3 | `vpn929411652` | 🇮🇳 India | ♻️ historical | `115.97.244.95:1612`/tcp | 4.3s | **11.9 Mbps** | 74.5 Mbps | 634,481 |
| 4 | `vpn605649431` | 🇮🇳 India | ♻️ historical | `103.249.78.38:1472`/tcp | 4.3s | **1.5 Mbps** | 63.4 Mbps | 612,242 |

*Measured = 5 MB download through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `vpn929411652` | 🇮🇳 IN | 634,481 | 74.5 Mbps | 11.9 Mbps | 10 | 0.0 h | 2weeks |
| 2 | `vpn605649431` | 🇮🇳 IN | 612,242 | 63.4 Mbps | 1.5 Mbps | 0 | 0.0 h | 2weeks |
| 3 | `vpn929411652-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 14.6 Mbps | 1 | 1.0 h | 2weeks |
| 4 | `vpn605649431-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 13.6 Mbps | 1 | 1.0 h | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 1,258 | 0 | 0.0 Mbps | `` |
| 🇰🇷 Korea Republic of (KR) | 1,117 | 0 | 0.0 Mbps | `` |
| 🇹🇭 Thailand (TH) | 173 | 0 | 0.0 Mbps | `` |
| 🇷🇺 Russian Federation (RU) | 172 | 0 | 0.0 Mbps | `` |
| 🇺🇸 United States (US) | 62 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 52 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 25 | 4 | 14.6 Mbps | `vpn929411652-udp` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 15 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 8 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 8 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 8 | 0 | 0.0 Mbps | `` |
| 🇦🇺 Australia (AU) | 7 | 0 | 0.0 Mbps | `` |
| 🇺🇦 Ukraine (UA) | 6 | 0 | 0.0 Mbps | `` |
| 🇦🇷 Argentina (AR) | 5 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 5 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 5 | 0 | 0.0 Mbps | `` |
| 🇵🇪 Peru (PE) | 5 | 0 | 0.0 Mbps | `` |
| 🇪🇸 Spain (ES) | 4 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 4 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 4 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 3 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 3 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 3 | 0 | 0.0 Mbps | `` |
| 🇲🇲 Myanmar (MM) | 3 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 3 | 0 | 0.0 Mbps | `` |
| 🇧🇪 Belgium (BE) | 2 | 0 | 0.0 Mbps | `` |
| 🇪🇬 Egypt (EG) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 2 | 0 | 0.0 Mbps | `` |
| 🇭🇺 Hungary (HU) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇷 Iran (ISLAMIC Republic Of) (IR) | 2 | 0 | 0.0 Mbps | `` |
| 🇮🇹 Italy (IT) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇦 Panama (PA) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 2 | 0 | 0.0 Mbps | `` |
| 🇵🇹 Portugal (PT) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇬 Singapore (SG) | 2 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 2 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇾 Cyprus (CY) | 1 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 1 | 0 | 0.0 Mbps | `` |
| … | +14 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn605649431` | 🇮🇳 IN | 63 Mbps | 1.5 Mbps | 2% |
| `vpn929411652` | 🇮🇳 IN | 75 Mbps | 11.9 Mbps | 16% |
| `vpn605649431-udp` | 🇮🇳 IN | 10 Mbps | 13.6 Mbps | 136% |
| `vpn929411652-udp` | 🇮🇳 IN | 10 Mbps | 14.6 Mbps | 146% |

Most honest of this round: `vpn929411652-udp` (15 Mbps), `vpn605649431-udp` (14 Mbps), `vpn929411652` (12 Mbps), `vpn605649431` (1 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 138 runs): `██▇▆▆▃▅▆▅▅▅█▅▅▅▅▅▅▅▅▅▅▅▄▅▄▃▃██▆█████▅▅█▄▄▁▄▂▅▅▆▅▄▄▄▃▃▃▁▃▁▃▁▂▂▂▂▂▃▁▃▃▁▄▁▂▂▂▂▁▄▂▄▁▄▃▁▄▄▂▂▄▃▁▄▄▅▃▄▄▁▁▃▄▂▂▂▂▂▁▁▃▁▄▁▂▄▂▁▄▃▂▃▃▄▅▄▃▄▃▃▂▂▃▂▃▃▁▁▁▂▁`

Avg measured speed (Mbps): `▅▅▄▅▄▆▅▅▄▅▄▅▅▅▅▆▅▆▆▅▅▆▅▆▅▅▄▇▅▅▆▆▄▄▅▅▅▇▆▅▅▆▇▄▄▆▇▆▂▆▁▅▅▅▆▄▅▆▆▆▆▅▄▅▇▃▁▁▁▁▃▁▅▁▃▄▁▄▄▁▄▄▃▁▅▄▅▄▅▄▁▄▅▄▄▄▄▄▁▁▆▁▄▁▁▄▁█▅▃▆▄▄▄▅▅▅▃▄▄▄▃▄▄▄▄▆█`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|
| 2027-01-01 05:02:26 UTC | 94 | 1 | 7% | 17.9 | 17.9 | 0 |
| 2026-12-31 23:04:43 UTC | 95 | 2 | 13% | 12.8 | 14.2 | 0 |
| 2026-12-31 13:49:27 UTC | 96 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-12-31 04:47:17 UTC | 96 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-12-30 23:13:13 UTC | 96 | 0 | 0% | 0.0 | 0.0 | 0 |
| 2026-12-30 13:34:54 UTC | 95 | 4 | 29% | 9.9 | 14.1 | 0 |
| 2026-12-30 04:41:55 UTC | 93 | 4 | 24% | 9.7 | 15.6 | 0 |
| 2026-12-29 22:59:51 UTC | 92 | 3 | 18% | 7.8 | 14.3 | 0 |
| 2026-12-29 14:26:48 UTC | 97 | 5 | 29% | 8.2 | 15.1 | 0 |
| 2026-12-29 01:26:17 UTC | 96 | 3 | 18% | 5.4 | 13.6 | 0 |
| 2026-12-28 15:26:02 UTC | 98 | 3 | 18% | 8.1 | 14.2 | 0 |
| 2026-12-28 04:25:29 UTC | 93 | 4 | 27% | 9.2 | 14.6 | 0 |
| 2026-12-27 21:49:55 UTC | 96 | 4 | 25% | 8.7 | 17.1 | 0 |
| 2026-12-27 12:33:52 UTC | 97 | 5 | 31% | 5.5 | 15.8 | 0 |
| 2026-12-27 03:57:26 UTC | 88 | 5 | 29% | 11.1 | 16.1 | 0 |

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
*Auto-generated by [run #115](https://github.com/bhaylorina/vpngate-monitor/actions/runs/53151383866) at 2027-01-01 14:27:08 UTC. Next scheduled run: daily at 03:23 UTC.*
