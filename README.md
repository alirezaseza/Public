# Public — Automated Proxy Configuration Collection

[![Collection](https://img.shields.io/badge/pipeline-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/alirezaseza/Public/actions)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![sing-box](https://img.shields.io/badge/benchmark-sing--box-2563EB)](https://github.com/SagerNet/sing-box)
[![License](https://img.shields.io/badge/license-see%20LICENSE-lightgrey)](LICENSE)

**Public is an automated collection and validation pipeline for public proxy share links.** It reads recent posts from public Telegram channel previews, extracts supported proxy URIs, rejects malformed or duplicate entries, applies reachability checks, optionally benchmarks candidates through sing-box, and publishes the resulting subscription file to this repository.

This repository is the **configuration data source** used by clients such as [KestrelVPN](https://github.com/alirezaseza/KestrelVPN). It is not the Android VPN client itself.

- **Published subscription:** [`sub/all.txt`](https://raw.githubusercontent.com/alirezaseza/Public/main/sub/all.txt)
- **Collection workflow:** [`.github/workflows/collect-configs.yml`](.github/workflows/collect-configs.yml)
- **Telegram source list:** [`channels.txt`](channels.txt)
- **Actions runs and logs:** [GitHub Actions](https://github.com/alirezaseza/Public/actions)

> **Trust boundary:** every collected endpoint is operated by a third party. A syntactically valid or reachable proxy is not necessarily trustworthy, private, safe, fast, or available for long. Treat public configurations as untrusted infrastructure.

---

## Contents

- [Pipeline architecture](#pipeline-architecture)
- [What is collected](#what-is-collected)
- [Validation and benchmark stages](#validation-and-benchmark-stages)
- [Published artifact](#published-artifact)
- [Run locally](#run-locally)
- [Command-line reference](#command-line-reference)
- [Scheduled automation](#scheduled-automation)
- [Failure handling and operational guarantees](#failure-handling-and-operational-guarantees)
- [Repository layout](#repository-layout)
- [Limitations and security](#limitations-and-security)
- [Related project](#related-project)

## Pipeline architecture

```mermaid
flowchart TD
    A[`channels.txt`] --> B[Public Telegram preview pages]
    B --> C[Recent-message extraction]
    C --> D[Proxy URI extraction]
    D --> E[Syntax and transport validation]
    E --> F[Canonical deduplication]
    F --> G[Private-address exclusion]
    G --> H[TCP reachability filter]
    H --> I{sing-box available?}
    I -- Yes --> J[Proxy latency and download benchmark]
    I -- No --> K[Keep validated candidates; benchmark skipped]
    J --> L[Sort and write subscription]
    K --> L
    L --> M[`sub/all.txt`]
    M --> N[Commit changed output]
```

The collector is intentionally staged. Cheap checks reduce the number of candidates that reach the more expensive network tests. The scheduled workflow installs a Linux AMD64 sing-box binary, so its normal automated path includes the sing-box benchmark stage.

### Collection source model

The collector reads Telegram's public web-preview pages (the `t.me/s/<channel>` interface). It does not need a Telegram bot token, a user login, or Telegram API credentials.

The source list is maintained in `channels.txt`. Channel names are normalized and deduplicated before collection. The collector walks recent preview pages until it reaches the configured age boundary, extracts proxy links from message text, and retains links that pass the subsequent validation stages.

## Execution model and algorithmic details

The collector is intentionally **stateless across scheduled runs**. Each invocation reconstructs the candidate set from the configured recent-message window. This makes expiry deterministic: a link disappears from the next output once its source message falls outside the configured freshness window, unless it is reposted.

### Source traversal and failure isolation

Each configured channel is scraped independently through Telegram's public preview HTML. Up to six channels are fetched concurrently; within a channel, the collector follows older preview pages with a bounded page count and a monotonic message-ID check to avoid getting stuck on a repeated page. HTTP failures are retried, with special handling for Telegram rate limiting. A first-page failure marks the channel as unreachable; a later-page failure ends that channel's traversal without treating the whole run as a total outage.

The run is guarded by a source-health threshold: if more than half of configured channels are unreachable, the process exits without replacing the generated artifact. A readable page with no recent supported links is different from an unreachable source; it simply contributes no candidates.

### Canonical identity and duplicate suppression

The validator parses each supported URI into protocol-specific fields and builds a normalized identity tuple. The identity includes connection parameters that materially change the outbound (for example host, port, credentials, transport, path, TLS/REALITY metadata and relevant VMess settings), while normalizing fields that should not create false duplicates. The first occurrence is retained, preserving the collector's newest-first ordering before performance sorting.

This is not a cryptographic identity and does not establish that two endpoints are operated by the same party. It is a deterministic deduplication key for equivalent share-link configurations.

### Reachability prefilter

The TCP stage extracts host/port pairs and probes each distinct pair once, even when many share links refer to the same endpoint. Up to 128 worker threads are used for this inexpensive prefilter. A pair that cannot be parsed is retained for later validation rather than being rejected solely because the prefilter could not extract it.

Literal private, loopback, link-local, reserved, multicast and unspecified addresses are rejected. If more than 95% of extracted endpoints fail, the collector treats that pattern as a likely runner/network incident and relaxes the reachability verdict for public candidates instead of discarding almost the entire list. Private destinations remain excluded.

A TCP success only means that a socket accepted a connection. It is not a proxy handshake, TLS identity check, tunnel test or security assessment.

### sing-box benchmark topology

The speed-test adapter converts supported share links into sing-box outbound objects. It groups up to 100 outbounds into one temporary sing-box process. Each outbound is paired with its own loopback-only mixed inbound on a distinct local port, and routing rules bind each inbound to its corresponding outbound. The benchmark process therefore multiplexes many isolated local test paths without launching one native process per candidate.

For each batch:

1. The adapter starts sing-box and waits for the final local inbound to become reachable.
2. It measures latency through the local inbound using the configured HTTPS 204 endpoint, with up to 32 concurrent latency workers.
3. It downloads test payloads only for latency-qualified candidates, with up to eight concurrent throughput workers to limit bandwidth contention.
4. It retains candidates meeting both the configured latency and minimum-throughput thresholds.
5. It terminates the batch process and removes its temporary configuration.

If sing-box reports a specific invalid outbound, that candidate is removed and startup is retried. If the error cannot be attributed to one outbound, the batch is bisected recursively to isolate the configuration that prevents startup. This makes one malformed entry less likely to invalidate an entire batch.

The time budget is applied across batches in newest-first input order. When the budget is exhausted, older candidates that were not tested are omitted from the speed-qualified result. If no candidate passes the speed filter at all, the orchestrator treats the empty result as an unreliable measurement and keeps the pre-speed-test candidate set rather than publishing an empty subscription.

### Ordering semantics

The pipeline has two ordering policies:

- Before benchmarking, source messages are ordered newest first; stable processing preserves the order of links within the same message.
- After successful benchmarking, candidates are sorted by measured download throughput, descending. Python's stable sort preserves the previous newest-first order for equal speeds.

The final output is capped by --max (3,000 by default) after benchmark ordering. The published file is a plain-text list of share URIs, one per line.

### Reproducibility and operational boundaries

The workflow installs the latest sing-box release at run time rather than pinning a fixed version. This keeps the runner current but means identical commits may be benchmarked by different sing-box builds on different days. For reproducible measurements, pin the release tag and verify the downloaded artifact checksum in the workflow.

The pipeline does not persist benchmark history between runs, does not own the endpoints, and does not continuously monitor a proxy after publication. A successful run is a point-in-time measurement from the GitHub-hosted runner's network location.

## What is collected

The subscription validator accepts these URI schemes:

| Scheme | Protocol |
|---|---|
| `vless://` | VLESS |
| `vmess://` | VMess |
| `trojan://` | Trojan |
| `ss://` | Shadowsocks |

The accepted transport names include TCP/raw, WebSocket, gRPC, HTTPUpgrade and HTTP/2 aliases. Malformed authorities, unsupported transports, invalid REALITY parameters and unsupported Shadowsocks plugin links are rejected by the validator or benchmark adapter.

Collection is based on publicly visible channel messages. It does not imply that the channel owner, proxy operator, or configuration has been audited.

## Validation and benchmark stages

### 1. Freshness-aware extraction

Only messages inside the requested age window are considered. The scheduled workflow uses a **25-hour** window. This makes the list a rolling snapshot rather than a permanent archive of every link ever seen.

### 2. URI parsing and canonical deduplication

`scripts/validate_subscription.py`:

- accepts plain-text or base64-encoded subscription input;
- validates supported URI schemes and required fields;
- checks transport compatibility and relevant REALITY fields;
- rejects unsupported Shadowsocks plugin links;
- removes duplicate configurations using normalized connection identity;
- can limit the output size and preserve first-seen timestamps with a JSON state file;
- can emit plain-text or base64 output.

A link that passes this stage is only structurally valid. It has not yet been proven reachable.

### 3. Address and TCP reachability checks

The collector extracts host/port pairs where possible and probes distinct endpoints concurrently. Private, loopback, link-local, reserved, multicast and unspecified IP addresses are excluded from the reachability test and are not treated as public destinations.

The TCP test is a reachability pre-filter, not an end-to-end VPN test. A successful TCP handshake does not prove that the proxy protocol works, that it can reach the wider Internet, or that its throughput is useful.

The collector also uses defensive thresholds around source and probe failures. For example, when a large proportion of configured channels cannot be reached, or the runner appears to have a systemic TCP failure, it avoids interpreting that infrastructure failure as proof that the entire source list is dead.

### 4. sing-box protocol and performance tests

When a sing-box executable is available, `scripts/speedtest.py` creates temporary local SOCKS inbounds and tests supported proxy outbounds through sing-box. It performs latency checks and measures download throughput against configured test endpoints, then filters and sorts candidates by the measured results.

Important implementation details:

- tests are processed in batches rather than starting an unlimited number of native processes;
- the script supports only the outbound features it can translate into a sing-box configuration;
- minimum throughput and maximum latency are configurable;
- the workflow imposes a finite speed-test time budget;
- temporary test processes and local ports are cleaned up after each batch.

**Benchmark availability is conditional.** When sing-box is not installed or cannot be found, the speed-test helper skips benchmarking and returns the input candidates unchanged. In that case, the resulting file must not be interpreted as a speed-verified list. The GitHub Actions workflow installs sing-box before running the collector, but local runs may not.

## Published artifact

The generated file is:

`sub/all.txt`

Raw subscription URL:

```text
https://raw.githubusercontent.com/alirezaseza/Public/main/sub/all.txt
```

The file contains one share URI per line. It is generated output: do not edit it manually, because the next successful collection can replace it. Edit `channels.txt` or the collection scripts to change the pipeline.

## Run locally

### Requirements

- Python 3.10 or newer
- Network access to Telegram public previews and the proxy test endpoints
- sing-box on `PATH` (or its location in the `SINGBOX` environment variable) when you want the protocol and speed benchmark stage

Clone the repository and prepare the Python environment:

```bash
git clone https://github.com/alirezaseza/Public.git
cd Public

python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows PowerShell:
# .venv\\Scripts\\Activate.ps1

python -m pip install --upgrade pip
```

The collection scripts use the Python standard library. No Telegram API credentials are required. Install or provide sing-box separately for the benchmark stage.

Run the complete collection pipeline:

```bash
python scripts/collect_configs.py \
  --channels channels.txt \
  -o sub/all.txt \
  --max-age 25 \
  --speed-budget 900
```

Validate an existing list without running collection:

```bash
python scripts/validate_subscription.py input.txt -o cleaned.txt
```

Encode the validated output as base64:

```bash
python scripts/validate_subscription.py input.txt --base64 -o subscription.b64
```

For a quick syntax-only run that does not perform the TCP or speed stages:

```bash
python scripts/collect_configs.py \
  --channels channels.txt \
  -o sub/all.txt \
  --no-ping \
  --no-speed
```

The `--no-speed` option disables the sing-box benchmark stage. It does not make the remaining candidates performance-verified.

## Command-line reference

The main entry point is `scripts/collect_configs.py`.

| Option | Default | Description |
|---|---:|---|
| `--channels` | `channels.txt` | File containing public Telegram channel names |
| `-o`, `--output` | `sub/all.txt` | Destination subscription file |
| `--max-age` | `25` hours | Maximum age of source messages |
| `--max` | `3000` | Maximum number of retained links |
| `--no-ping` | disabled | Skip TCP reachability filtering |
| `--no-speed` | disabled | Skip sing-box latency/download benchmarking |
| `--min-mbps` | `0.5` | Minimum throughput threshold for benchmark filtering |
| `--max-ms` | `4000` | Maximum accepted benchmark latency |
| `--speed-budget` | `2400` seconds | Time budget for the speed-test stage |

The scheduled workflow overrides the speed budget to **900 seconds**. Check `python scripts/collect_configs.py --help` for the exact options supported by the checked-out revision.

## Scheduled automation

The active workflow lives under `.github/workflows/` and runs:

- on a schedule at minute **07** and **37** of every hour;
- on manual `workflow_dispatch`;
- on `ubuntu-latest`;
- with a 30-minute job timeout and a concurrency group to prevent overlapping collection jobs.

The workflow installs the latest stable Linux AMD64 sing-box release, then runs the collector with:

```bash
python3 scripts/collect_configs.py \
  --channels channels.txt \
  -o sub/all.txt \
  --max-age 25 \
  --speed-budget 900
```

Only the generated `sub/` output is committed, and the workflow pushes a new commit only when the generated content changes. It requests repository-content write permission for this publishing step.

To run it manually, open the repository's [Actions page](https://github.com/alirezaseza/Public/actions), select the collection workflow, and choose **Run workflow**.

## Failure handling and operational guarantees

The collector is designed to avoid destructive publishing when upstream or runner failures make a run unreliable:

- a failed channel is retried;
- if more than half of the configured channels fail, the existing output is preserved;
- an empty collection does not overwrite the existing subscription;
- a very high TCP failure ratio is treated as a possible runner/network problem rather than blindly deleting almost every candidate;
- if speed filtering yields no usable result, the collector retains the validated/reachability-filtered candidate set instead of publishing an empty file;
- GitHub Actions commits only when the generated output differs from the current file.

These safeguards reduce the chance of a temporary Telegram or runner outage wiping the published list. They do not guarantee that each published proxy will remain online after publication.

## Repository layout

```text
.
├── .github/
│   └── workflows/
│       └── collect-configs.yml   # Scheduled and manual publisher
├── channels.txt                  # Public Telegram sources
├── scripts/
│   ├── collect_configs.py        # End-to-end collection orchestrator
│   ├── validate_subscription.py  # URI validation and canonical deduplication
│   └── speedtest.py              # sing-box-based latency and download tests
└── sub/
    └── all.txt                   # Generated subscription artifact
```

## Limitations and security

- **No trust guarantee:** the project does not operate or audit the proxy servers it collects.
- **No uptime guarantee:** a proxy can stop working immediately after a successful test.
- **No anonymity guarantee:** a proxy operator may observe traffic metadata and any content that is not protected by end-to-end encryption.
- **No cryptographic safety verdict:** reachability and throughput are operational measurements, not security audits.
- **External services:** the collector contacts public Telegram previews; benchmark traffic is sent through third-party proxy endpoints to the configured probe/download services.
- **Best-effort transport support:** a URI may be syntactically accepted but still fail in sing-box because of server-side incompatibility, outdated parameters, or unsupported features.
- **Public data:** subscription links may contain credentials. Do not add private subscription links or personal tokens to `channels.txt`, issues, or commits.

Use HTTPS for websites and services, avoid sending sensitive data through unknown proxies, and prefer a subscription from an operator you trust.

## Related project

- [KestrelVPN](https://github.com/alirezaseza/KestrelVPN) — Android VPN client that can consume the generated subscription.
- [PulseLink](https://github.com/alirezaseza/PulseLink) — separate self-hosted Telegram proxy collection and delivery system.
- [Persian-Poetry-Generation](https://github.com/alirezaseza/Persian-Poetry-Generation) — separate Persian poetry language-model project.
