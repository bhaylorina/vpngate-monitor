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
| **Run** | [#67 · view run](https://github.com/bhaylorina/vpngate-monitor/actions/runs/49900016317) · 2026-12-16 20:42:28 UTC · trigger: `schedule` |
| **Servers fetched (unique)** | **91** |
| **Duplicates removed** | 0 exact + 0 same-IP |
| **Servers tested** | **13 of 3,000** — all 91 current + 2,909 historical (every server seen in the API within 30 days) |
| **✅ Verified alive** (tunnel up + egress proven) | **5** — 0 from the current list + 5 historical ♻️ |
| **❌ Dead / unusable** | 8 |
| **Usability** | **0.0%** of everything VPN Gate lists right now actually works |
| **⚡ Measured speed (avg / median / max)** | **10.3 / 14.1 / 18.1 Mbps** |
| **🚀 Fastest verified** | **vpn769846531-udp** · 🇮🇳 India · **18.1 Mbps** |
| **🧭 Exit-country mismatches** | 0 (server exits somewhere else than it claims) |
| **🤝 Handshake time (alive, avg)** | 3.1 s |
| **Untested** | 2,987 |

## 🚀 Fastest verified servers

| # | Server | Country | List | Endpoint | Handshake | Measured ↓ | Claimed ↓ | Score |
|---:|---|---|---|---|---:|---:|---:|---:|
| 1 | `vpn769846531-udp` | 🇮🇳 India | ♻️ historical | `183.83.161.219:47143`/udp | 2.8s | **18.1 Mbps** | 10.0 Mbps | 150,000 |
| 2 | `vpn769846531-udp` | 🇮🇳 India | ♻️ historical | `183.83.161.219:47143`/udp | 2.8s | **18.1 Mbps** | 10.0 Mbps | 150,000 |
| 3 | `vpn431360022-udp` | 🇮🇳 India | ♻️ historical | `183.87.161.202:1195`/udp | 2.8s | **14.1 Mbps** | 10.0 Mbps | 150,000 |
| 4 | `vpn431360022` | 🇮🇳 India | ♻️ historical | `183.87.161.202:995`/tcp | 2.8s | **0.6 Mbps** | 521.5 Mbps | 964,059 |
| 5 | `vpn359610091` | 🇮🇳 India | ♻️ historical | `103.172.220.133:995`/tcp | 4.3s | **0.5 Mbps** | 308.2 Mbps | 1,465,140 |

*Measured = 5 MB download through the live tunnel to speed.cloudflare.com. Claimed = the server's self-reported line speed in the VPN Gate API. 'Historical' servers are no longer in the API's current top list but still answered our tunnel — we keep re-testing everything we have ever seen.*

## ⭐ Top-scored & verified alive

| # | Server | Country | Score | Claimed ↓ | Measured ↓ | Sessions | Uptime | Log policy |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | `vpn359610091` | 🇮🇳 IN | 1,465,140 | 308.2 Mbps | 0.5 Mbps | 24 | 33.4 d | 2weeks |
| 2 | `vpn431360022` | 🇮🇳 IN | 964,059 | 521.5 Mbps | 0.6 Mbps | 67 | 3.0 d | 2weeks |
| 3 | `vpn769846531-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 18.1 Mbps | 1 | 1.0 h | 2weeks |
| 4 | `vpn769846531-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 18.1 Mbps | 1 | 1.0 h | 2weeks |
| 5 | `vpn431360022-udp` | 🇮🇳 IN | 150,000 | 10.0 Mbps | 14.1 Mbps | 1 | 1.0 h | 2weeks |

## 🌍 Countries

| Country | Servers | Verified alive | Best measured ↓ | Fastest server |
|---|---:|---:|---:|---|
| 🇯🇵 Japan (JP) | 1,175 | 0 | 0.0 Mbps | `` |
| 🇰🇷 Korea Republic of (KR) | 1,033 | 0 | 0.0 Mbps | `` |
| 🇷🇺 Russian Federation (RU) | 290 | 0 | 0.0 Mbps | `` |
| 🇹🇭 Thailand (TH) | 196 | 0 | 0.0 Mbps | `` |
| 🇺🇸 United States (US) | 79 | 0 | 0.0 Mbps | `` |
| 🇻🇳 Viet Nam (VN) | 63 | 0 | 0.0 Mbps | `` |
| 🇮🇳 India (IN) | 29 | 5 | 18.1 Mbps | `vpn769846531-udp` |
| 🇭🇷 Croatia (LOCAL Name: Hrvatska) (HR) | 13 | 0 | 0.0 Mbps | `` |
| 🇮🇩 Indonesia (ID) | 11 | 0 | 0.0 Mbps | `` |
| 🇬🇧 United Kingdom (GB) | 10 | 0 | 0.0 Mbps | `` |
| 🇨🇦 Canada (CA) | 9 | 0 | 0.0 Mbps | `` |
| 🇦🇺 Australia (AU) | 8 | 0 | 0.0 Mbps | `` |
| 🇲🇽 Mexico (MX) | 8 | 0 | 0.0 Mbps | `` |
| 🇫🇷 France (FR) | 5 | 0 | 0.0 Mbps | `` |
| 🇻🇪 Venezuela (VE) | 5 | 0 | 0.0 Mbps | `` |
| 🇦🇷 Argentina (AR) | 4 | 0 | 0.0 Mbps | `` |
| 🇺🇦 Ukraine (UA) | 4 | 0 | 0.0 Mbps | `` |
| 🇭🇰 Hong Kong (HK) | 3 | 0 | 0.0 Mbps | `` |
| 🇭🇺 Hungary (HU) | 3 | 0 | 0.0 Mbps | `` |
| 🇯🇴 Jordan (JO) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇪 Peru (PE) | 3 | 0 | 0.0 Mbps | `` |
| 🇵🇭 Philippines (PH) | 3 | 0 | 0.0 Mbps | `` |
| 🇸🇦 Saudi Arabia (SA) | 3 | 0 | 0.0 Mbps | `` |
| 🇦🇪 United Arab Emirates (AE) | 2 | 0 | 0.0 Mbps | `` |
| 🇧🇾 Belarus (BY) | 2 | 0 | 0.0 Mbps | `` |
| 🇩🇪 Germany (DE) | 2 | 0 | 0.0 Mbps | `` |
| 🇫🇮 Finland (FI) | 2 | 0 | 0.0 Mbps | `` |
| 🇱🇻 Latvia (LV) | 2 | 0 | 0.0 Mbps | `` |
| 🇳🇱 Netherlands (NL) | 2 | 0 | 0.0 Mbps | `` |
| 🇸🇪 Sweden (SE) | 2 | 0 | 0.0 Mbps | `` |
| 🇹🇼 Taiwan (TW) | 2 | 0 | 0.0 Mbps | `` |
| 🇦🇱 Albania (AL) | 1 | 0 | 0.0 Mbps | `` |
| 🇧🇷 Brazil (BR) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇭 Switzerland (CH) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇳 China (CN) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇴 Colombia (CO) | 1 | 0 | 0.0 Mbps | `` |
| 🇨🇾 Cyprus (CY) | 1 | 0 | 0.0 Mbps | `` |
| 🇩🇰 Denmark (DK) | 1 | 0 | 0.0 Mbps | `` |
| 🇪🇨 Ecuador (EC) | 1 | 0 | 0.0 Mbps | `` |
| 🇪🇪 Estonia (EE) | 1 | 0 | 0.0 Mbps | `` |
| … | +15 more countries | | | |

## 🕵️ Claim vs. reality

The VPN Gate `Speed` field is whatever the server *claims*. Here is the truth, measured through a live tunnel — the hall of shame (claimed ≫ delivered):

| Server | Country | Claims | Delivers | Reality ratio |
|---|---|---:|---:|---:|
| `vpn431360022` | 🇮🇳 IN | 522 Mbps | 0.6 Mbps | 0% |
| `vpn359610091` | 🇮🇳 IN | 308 Mbps | 0.5 Mbps | 0% |
| `vpn431360022-udp` | 🇮🇳 IN | 10 Mbps | 14.1 Mbps | 141% |
| `vpn769846531-udp` | 🇮🇳 IN | 10 Mbps | 18.1 Mbps | 181% |
| `vpn769846531-udp` | 🇮🇳 IN | 10 Mbps | 18.1 Mbps | 181% |

Most honest of this round: `vpn769846531-udp` (18 Mbps), `vpn769846531-udp` (18 Mbps), `vpn431360022-udp` (14 Mbps), `vpn359610091` (0 Mbps), `vpn431360022` (1 Mbps).

## 🧭 Exit-country mismatches

. ✅ Every verified server exits where it claims.

## 📈 History

Alive % trend (last 90 runs): `██▇▆▆▃▅▆▅▅▅█▅▅▅▅▅▅▅▅▅▅▅▄▅▄▃▃██▆█████▅▅█▄▄▁▄▂▅▅▆▅▄▄▄▃▃▃▁▃▁▃▁▂▂▂▂▂▃▁▃▃▁▄▁▂▂▂▂▁▄▂▄▁▄▃▁▄▄▂▂▄▃▁`

Avg measured speed (Mbps): `▆▆▅▆▅▇▇▆▅▆▅▆▆▆▆▇▆██▆▇▇▆▇▆▅▅█▇▆▇▇▅▄▆▇▆█▇▆▆▇█▅▅▇█▇▂█▁▆▆▅▇▅▆▇▇▇▇▆▄▆█▃▁▁▁▁▄▁▆▁▄▅▁▅▅▁▅▅▃▁`

| Run at | Fetched | Alive | Alive % | Avg ↓ | Max ↓ | Mismatches |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-16 08:19:39 UTC | 91 | 1 | 9% | 0.4 | 0.4 | 0 |
| 2026-12-15 13:39:25 UTC | 94 | 3 | 25% | 6.2 | 10.5 | 0 |
| 2026-12-14 12:04:49 UTC | 97 | 3 | 33% | 9.0 | 14.9 | 0 |
| 2026-12-13 20:48:36 UTC | 97 | 2 | 17% | 9.5 | 18.6 | 0 |
| 2026-12-13 03:47:38 UTC | 94 | 1 | 10% | 0.4 | 0.4 | 0 |
| 2026-12-12 09:06:53 UTC | 92 | 3 | 30% | 8.4 | 15.0 | 0 |
| 2026-12-11 13:20:25 UTC | 95 | 3 | 30% | 9.2 | 15.7 | 0 |
| 2026-12-10 21:52:43 UTC | 93 | 1 | 9% | 0.6 | 0.6 | 0 |
| 2026-12-10 02:13:40 UTC | 92 | 3 | 23% | 9.6 | 18.6 | 0 |
| 2026-12-09 09:12:08 UTC | 97 | 4 | 31% | 7.2 | 16.5 | 0 |
| 2026-12-08 22:58:46 UTC | 92 | 1 | 8% | 0.5 | 0.5 | 0 |
| 2026-12-08 09:32:34 UTC | 98 | 5 | 38% | 11.5 | 17.8 | 0 |
| 2026-12-07 18:14:46 UTC | 98 | 2 | 17% | 0.9 | 1.2 | 0 |
| 2026-12-07 05:51:17 UTC | 91 | 4 | 33% | 6.9 | 14.6 | 0 |
| 2026-12-06 23:51:44 UTC | 98 | 0 | 0% | 0.0 | 0.0 | 0 |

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
*Auto-generated by [run #67](https://github.com/bhaylorina/vpngate-monitor/actions/runs/49900016317) at 2026-12-16 20:44:04 UTC. Next scheduled run: daily at 03:23 UTC.*
