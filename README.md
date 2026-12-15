<div align="center">

# Public

### Stateless Proxy-Subscription Collection, Validation & Benchmark Pipeline

**Scrapes public Telegram channel previews, validates and de-duplicates share links, benchmarks them through real sing-box processes, and publishes a speed-ranked subscription — entirely inside GitHub Actions.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/runtime%20deps-stdlib%20only-success)
![GitHub Actions](https://img.shields.io/badge/automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![sing-box](https://img.shields.io/badge/benchmark%20core-sing--box-orange)
![Schedule](https://img.shields.io/badge/refresh-every%2030%20min-informational)

[Subscription](#published-artifact) · [Architecture](#architecture) · [Algorithms](#pipeline-stages-in-detail) · [Run locally](#running-locally) · [CLI reference](#cli-reference) · [Safety guarantees](#failure-safety-and-publication-guarantees) · [فارسی](#خلاصه-فارسی)

</div>

---

## Table of contents

1. [Overview](#overview)
2. [Published artifact](#published-artifact)
3. [Architecture](#architecture)
4. [Pipeline stages in detail](#pipeline-stages-in-detail)
5. [Failure safety and publication guarantees](#failure-safety-and-publication-guarantees)
6. [Automation (GitHub Actions)](#automation-github-actions)
7. [Running locally](#running-locally)
8. [CLI reference](#cli-reference)
9. [Repository layout](#repository-layout)
10. [Ecosystem](#ecosystem)
11. [Limitations and threat model](#limitations-and-threat-model)
12. [Known repository issues](#known-repository-issues)
13. [License](#license)
14. [خلاصه فارسی](#خلاصه-فارسی)

---

## Overview

`Public` is a **serverless data pipeline**. A scheduled GitHub Actions job rebuilds a text subscription from scratch on every run:

```
scrape → extract → validate → de-duplicate → TCP prefilter → sing-box latency → sing-box throughput → rank → publish
```

Design properties:

| Property | Behaviour |
|---|---|
| **Stateless** | No database, no cache. Every run rebuilds the list from a bounded message-age window (default **25 h**). A link disappears automatically once its source message ages out. |
| **Serverless** | No bot, no daemon. One workflow, three Python scripts. |
| **Dependency-free** | The Python code uses the standard library only. The single external requirement is the `sing-box` binary, and only for the benchmark stage. |
| **Evidence-based ranking** | Links are ordered by *measured* download speed through a real proxy core, not by a TCP handshake. |
| **Fail-safe** | Several guards prevent an upstream or runner outage from overwriting a good published file with an empty or degraded one. |

## Published artifact

```text
https://raw.githubusercontent.com/alirezaseza/Public/main/sub/all.txt
```

A newline-delimited list of share URIs (`vless://`, `vmess://`, `trojan://`, `ss://`), **fastest first**. Snapshot of the committed file at the time this README was written: 257 links (108 VLESS, 103 Shadowsocks, 44 VMess, 2 Trojan) from 41 configured source channels. Counts change on every run.

The file is consumed directly by [KestrelVPN](https://github.com/alirezaseza/KestrelVPN), whose built-in default subscription URL points here.

## Architecture

```mermaid
flowchart TD
    CH["channels.txt<br/>(41 public channels)"] --> SCR["collect_configs.py<br/>scrape()"]
    TG["t.me/s/&lt;channel&gt;<br/>public web preview"] --> SCR
    SCR --> EXT["parse_page()<br/>message id · timestamp · text"]
    EXT --> LNK["LINK_RE<br/>vless | vmess | trojan | ss"]
    LNK --> VAL["validate_subscription.check()<br/>structure + canonical key"]
    VAL --> DED["Canonical de-duplication<br/>(newest wins)"]
    DED --> TCP["ping_filter()<br/>TCP connect, 128 workers"]
    TCP --> CONV["speedtest.to_outbound()<br/>URI → sing-box outbound"]
    CONV --> BATCH["Batches of 100<br/>one sing-box process each"]
    BATCH --> LAT["Latency probe<br/>32 workers"]
    LAT --> SPD["Throughput probe<br/>8 workers"]
    SPD --> RANK["Stable sort: fastest first"]
    RANK --> OUT["sub/all.txt"]
    OUT --> GIT["git commit + push<br/>(only if changed)"]
```

### Components

| File | Role |
|---|---|
| `channels.txt` | Source list. One channel per line; `#` comments allowed. Accepts bare names, `@name`, `t.me/name`, `t.me/s/name` and full URLs — all normalised to the bare channel name; duplicates are removed case-insensitively. |
| `scripts/collect_configs.py` | Orchestrator: scraping, extraction, de-dup, TCP prefilter, benchmark invocation, output writing, safety guards. |
| `scripts/validate_subscription.py` | Protocol-aware validator. `check(link)` returns a *canonical identity tuple* (or a rejection reason). Also usable as a standalone cleaner CLI. |
| `scripts/speedtest.py` | Converts links to sing-box outbounds, runs them in batched temporary sing-box processes and measures latency + throughput. |
| `.github/workflows/collect-configs.yml` | The only active workflow: installs sing-box, runs the collector, commits the result. |

## Pipeline stages in detail

### 1 · Source traversal

* Each channel is read from Telegram's **public web preview** (`https://t.me/s/<channel>`), no API key or login.
* Up to **6 channels** are scraped concurrently. Inside a channel, older pages are fetched via `?before=<message_id>` for at most **25 pages**, stopping as soon as a message older than the cutoff appears.
* **Loop protection:** if a page fails to move the message-id cursor backwards, traversal stops.
* **Politeness:** 0.6 s pause between pages; 3 attempts per request with growing back-off; HTTP `429` honours `Retry-After` (capped at 30 s).
* **Reachability semantics:** failing to fetch the *first* page marks a channel *unreachable* (a network problem). Failing a *later* page merely ends that channel's traversal.
* **Reply-quote safety:** the text regex targets `js-message_text` only, never the quoted-reply preview (`js-message_reply_text`), so links quoted from other messages are not mis-dated.

### 2 · Link extraction

Message HTML is stripped (`<br>` → newline, tags removed, entities unescaped) and scanned with a regex for `vless|vmess|trojan|ss` URIs that are not preceded by an alphanumeric character. Trailing punctuation (`. , ; )`) is trimmed.

### 3 · Validation and canonical identity

`validate_subscription.check()` accepts only what the downstream benchmark and the Android client can actually run.

| Protocol | Rejected when… |
|---|---|
| **VLESS / Trojan** | missing host, port (1–65535) or credential; transport not supported; `security=reality` without `pbk` |
| **VMess** | Base64/JSON undecodable; missing `add`, `id` or valid `port`; transport not supported |
| **Shadowsocks** | `plugin=` present; undecodable body; no `@host:port` |

Supported transports: `tcp / raw / none`, `ws / websocket`, `grpc`, `httpupgrade`, `h2 / http` (and empty = TCP).

The **identity key** is built from connection-material fields — protocol, host (lower-cased), port, credential, transport, path, SNI, security, flow, REALITY `pbk`/`sid`, fingerprint, ALPN (sorted, normalised), `host` header, gRPC service name, and for VMess also `aid` and cipher. Cosmetic differences (fragment/name, parameter order, case of hostnames) therefore never produce duplicates. VLESS UUIDs are compared case-insensitively; **Trojan passwords are case-sensitive**, as they should be.

> The key is a deterministic de-duplication handle. It is **not** a cryptographic identity and does not prove that two endpoints share an operator.

Candidates are processed **newest-first**; on a key collision the newest link is kept.

### 4 · TCP reachability prefilter

`ping_filter()` extracts unique `host:port` pairs (many links share a server), probes each once with up to **128 threads**, 4 s timeout, 2 attempts. Literal **private, loopback, link-local, reserved, multicast and unspecified** addresses (and `localhost`) are rejected outright, so the CI runner is never made to probe internal networks.

*Outage heuristic:* if more than **95 %** of endpoints fail, the runner's own network is assumed broken; the reachability verdict is then ignored (private addresses stay excluded).

A successful TCP connect proves only that a socket was accepted — not a proxy handshake, TLS validity or tunnel health.

### 5 · sing-box conversion and batch topology

`to_outbound()` translates each URI into a sing-box outbound (TLS, REALITY, uTLS fingerprint, ALPN, TCP/WS/gRPC/HTTPUpgrade/HTTP transports). Unsupported variants (e.g. `xhttp`, `kcp`, `quic`, TCP HTTP-header obfuscation) are skipped here.

Up to **100** outbounds share **one temporary sing-box process**: outbound *N* is wired to a dedicated loopback inbound on port `21000 + N` via a routing rule.

```mermaid
flowchart LR
    subgraph P["One temporary sing-box process"]
        I0["127.0.0.1:21000"] --> O0["outbound 0"]
        I1["127.0.0.1:21001"] --> O1["outbound 1"]
        IN["127.0.0.1:21000+N"] --> ON["outbound N"]
    end
    T["Test client<br/>(urllib via http proxy)"] --> I0 & I1 & IN
```

**Self-healing batches.** If sing-box refuses to start, the error text is parsed for the offending outbound index; that link is dropped and the batch retried. If the error cannot be attributed, the batch is **recursively bisected** until the broken link is isolated.

### 6 · Latency and throughput

| Phase | Target | Concurrency | Limits |
|---|---|---:|---|
| Latency | `https://www.gstatic.com/generate_204` | 32 | 6 s timeout; must be ≤ `--max-ms` (default 4000) |
| Throughput | Cloudflare 1 MB → CacheFly 1 MB → OVH 1 MB (first host that delivers data wins) | 8 | up to 6 s window per link; must reach `--min-mbps` (default 0.5) |

Throughput concurrency is deliberately lower so simultaneous downloads do not starve each other. Throughput is `bytes × 8 / seconds` measured after response headers arrive.

### 7 · Time budget and ranking

Batches are processed newest-first until the wall-clock budget (`--speed-budget`) is exhausted; links not reached are **not published** as speed-verified. Survivors are sorted by measured Mbit/s using a **stable sort**, so ties keep newest-first order. The list is finally truncated to `--max` (default 3000).

## Failure safety and publication guarantees

The collector refuses to publish a worse file than the one already committed:

| Condition | Behaviour |
|---|---|
| > 50 % of channels unreachable | Exit `0`, **file untouched** (`::warning::` annotation). |
| No candidates after validation | File untouched. |
| Speed test passes **zero** links | Result **ignored**; the pre-benchmark list is kept (zero passes ⇒ broken runner network or missing sing-box, not thousands of dead servers). |
| `sing-box` not on `PATH` | Benchmark skipped with a warning; links are returned **not speed-verified**. |
| > 95 % TCP failures | Reachability filter ignored; private addresses still removed. |
| Nothing collected | `nothing collected - leaving the existing file untouched`. |

The workflow commits only when `sub/` actually changed.

## Automation (GitHub Actions)

`.github/workflows/collect-configs.yml`

| Setting | Value |
|---|---|
| Triggers | `schedule: 7,37 * * * *` (twice per hour) and `workflow_dispatch` |
| Runner / timeout | `ubuntu-latest`, 30 min |
| Concurrency | group `collect-configs`, `cancel-in-progress: false` (runs queue, never overlap) |
| Permissions | `contents: write` |
| Command | `collect_configs.py --channels channels.txt -o sub/all.txt --max-age 25 --speed-budget 900` |
| Publish | `git reset --soft origin/main` → `git add sub` → commit (`Update configs (last 25h)`) only if the index differs → `git push origin HEAD:main` |

sing-box is resolved at runtime from the **latest** GitHub release asset matching `linux-amd64.tar.gz` (legacy / musl / glibc variants excluded). This keeps the core current but means two runs may benchmark with different sing-box versions. For reproducible benchmarking, pin a version and verify its checksum.

## Running locally

**Requirements:** Python 3.10+; outbound access to `t.me` and the benchmark hosts; `sing-box` on `PATH` for real benchmarking (optional).

```bash
git clone https://github.com/alirezaseza/Public.git
cd Public

# full pipeline (same flags as CI)
python scripts/collect_configs.py \
  --channels channels.txt \
  --output sub/all.txt \
  --max-age 25 \
  --speed-budget 900

# collect + validate + TCP only (no sing-box needed)
python scripts/collect_configs.py --no-speed

# validate / clean any subscription file
python scripts/validate_subscription.py input.txt -o cleaned.txt
python scripts/validate_subscription.py input.txt -o cleaned.b64 --base64 --max 500
```

`validate_subscription.py` auto-detects a Base64-wrapped subscription, drops comment lines, prints a per-reason drop report to stderr, writes to stdout when `-o` is omitted, and exits with code **1** when no valid link remains (so it can gate a CI step).

## CLI reference

`collect_configs.py`

| Option | Default | Description |
|---|---:|---|
| `--channels` | `channels.txt` | Source channel list |
| `-o`, `--output` | `sub/all.txt` | Output file (parent directory is created) |
| `--max-age` | `25` (hours) | Freshness window for source messages |
| `--max` | `3000` | Cap on published links, fastest first; `0` = unlimited |
| `--no-ping` | off | Skip the TCP prefilter |
| `--no-speed` | off | Skip the sing-box benchmark |
| `--min-mbps` | `0.5` | Minimum accepted throughput |
| `--max-ms` | `4000` | Maximum accepted latency |
| `--speed-budget` | `2400` s | Wall-clock budget for the benchmark (CI uses `900`) |

`validate_subscription.py INPUT [-o OUTPUT] [--base64] [--max N]`

## Repository layout

```text
Public/
├── .github/workflows/
│   └── collect-configs.yml     # the only active workflow
├── scripts/
│   ├── collect_configs.py      # orchestrator (221 lines)
│   ├── speedtest.py            # sing-box batch benchmark (280 lines)
│   └── validate_subscription.py# validator + canonical keys (132 lines)
├── sub/
│   └── all.txt                 # published subscription (generated)
├── channels.txt                # source channels
├── ci.yml                      # ⚠ not an active workflow here — see "Known repository issues"
└── README.md
```

## Ecosystem

```mermaid
flowchart LR
    A["Public<br/>(this repo)<br/>collect · validate · benchmark"] -->|"sub/all.txt"| B["KestrelVPN<br/>Android client<br/>re-benchmarks on-device"]
```

This repository is the **supply side**: it pre-filters the world's public configs down to ones that parse and carry traffic from a datacentre vantage point. [KestrelVPN](https://github.com/alirezaseza/KestrelVPN) is the **demand side** and re-measures every candidate on the user's actual network.

## Limitations and threat model

* **Vantage point bias.** Benchmarks are measured from a GitHub-hosted runner, not from a subscriber's ISP. A server fast in a datacentre can be blocked or throttled on a given consumer network.
* **Point-in-time evidence.** A pass says "this worked during this run", not "this will keep working".
* **Parser coupling.** Telegram preview markup can change; channels can disable previews. Extraction regexes would then need updating (a channel with no readable messages is logged).
* **Coverage limits.** Only the transports implemented in `speedtest.py` are benchmarked; Shadowsocks plugins and exotic transports are dropped by design.
* **Untrusted operators.** Public proxy servers are third-party infrastructure that can observe and modify unencrypted traffic. The pipeline establishes **neither trustworthiness, anonymity nor end-to-end security**. Treat every published entry as hostile.
* **Mutable benchmark core.** Because the latest sing-box release is installed each run, results can shift between runs for reasons unrelated to the servers.

## Known repository issues

Discovered while auditing the repository; listed here so they can be fixed:

1. **`ci.yml` is misplaced.** It is the *KestrelVPN* Android CI (Gradle, Go, `libbox.aar`, `check_i18n.py`) and references files that do not exist in this repository. Because it is not under `.github/workflows/`, GitHub never runs it. Delete it.
2. **Empty file `download`** in the repository root (0 bytes). Safe to remove.
3. **No `LICENSE` file** is present. Add one before inviting reuse or contributions.

## License

No license file is currently included in this repository; until one is added, default copyright applies.

---

## خلاصه فارسی

**Public** یک خط‌لولهٔ بدون‌سرور و بدون‌وضعیت (stateless) است که در GitHub Actions اجرا می‌شود و هر ~۳۰ دقیقه یک‌بار:

1. پیش‌نمایش عمومی ۴۱ کانال تلگرام (`t.me/s/…`) را می‌خواند (فقط پیام‌های ۲۵ ساعت اخیر)،
2. لینک‌های `vless / vmess / trojan / ss` را استخراج و با کلید هویتی کانونی اعتبارسنجی و بی‌تکرار می‌کند،
3. با تست TCP (تا ۱۲۸ نخ) سرورهای ناپایدار را حذف می‌کند و آدرس‌های خصوصی/لوکال را هرگز تست نمی‌کند،
4. لینک‌ها را در دسته‌های ۱۰۰تایی از طریق sing-box واقعی تست تأخیر (۳۲ نخ) و سرعت (۸ نخ) می‌کند،
5. خروجی را **از سریع‌ترین به کندترین** در `sub/all.txt` منتشر می‌کند.

**سازوکارهای ایمنی:** اگر بیش از نیمی از کانال‌ها در دسترس نباشند، یا هیچ کانفیگی پیدا نشود، یا تست سرعت صفر نتیجه بدهد، فایل قبلی دست‌نخورده می‌ماند و هرگز با یک فایل خالی جایگزین نمی‌شود.

**اجرای محلی:**

```bash
python scripts/collect_configs.py --channels channels.txt -o sub/all.txt --max-age 25 --speed-budget 900
```

> ⚠️ این سرورها زیرساخت شخص ثالث و غیرقابل‌اعتماد هستند؛ این پروژه هیچ تضمینی دربارهٔ امنیت، ناشناسی یا پایداری آن‌ها نمی‌دهد.
