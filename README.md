<div align="center">

# Public — Proxy Configuration Collection Pipeline

**A scheduled, stateless pipeline for collecting, validating, benchmarking and publishing public proxy share links.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/automation-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![sing-box](https://img.shields.io/badge/benchmark-sing--box-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

[Subscription output](sub/all.txt) · [Sources](channels.txt) · [Workflow](.github/workflows/collect-configs.yml)

</div>

---

## Contents

- [Purpose and operating model](#purpose-and-operating-model)
- [Pipeline architecture](#pipeline-architecture)
- [Collection algorithm](#collection-algorithm)
- [Validation and canonical identity](#validation-and-canonical-identity)
- [Reachability and benchmark stages](#reachability-and-benchmark-stages)
- [Publication and failure safety](#publication-and-failure-safety)
- [Run locally](#run-locally)
- [Automation](#automation)
- [Repository layout](#repository-layout)
- [Operational limits](#operational-limits)

## Purpose and operating model

This repository publishes a continuously refreshed text subscription assembled from public Telegram channel previews. It is intentionally **stateless between scheduled runs**: each run rebuilds the candidate set from a bounded message-age window instead of accumulating every configuration ever observed.

The pipeline is implemented as Python scripts and a GitHub Actions workflow. It does not require a continuously running bot or application server. The published output is a newline-delimited collection of supported proxy share URIs.

**Published subscription:**

~~~text
https://raw.githubusercontent.com/alirezaseza/Public/main/sub/all.txt
~~~

## Pipeline architecture

~~~mermaid
flowchart TD
    CFG["channels.txt"] --> SCRAPE["collect_configs.py"]
    TG["Telegram public previews"] --> SCRAPE
    SCRAPE --> EXTRACT["Message parsing / URI extraction"]
    EXTRACT --> VALIDATE["validate_subscription.check"]
    VALIDATE --> DEDUP["Canonical deduplication"]
    DEDUP --> TCP["TCP reachability prefilter"]
    TCP --> CONVERT["URI → sing-box outbound"]
    CONVERT --> BATCH["Temporary sing-box batches"]
    BATCH --> LAT["HTTPS latency probe"]
    LAT --> DL["Bounded throughput test"]
    DL --> SORT["Stable speed ordering"]
    SORT --> OUTPUT["sub/all.txt"]
    OUTPUT --> COMMIT["GitHub Actions commit"]
~~~

### Components

| Component | Responsibility |
|---|---|
| channels.txt | Source channel list; names and Telegram preview URLs are normalized before use. |
| collect_configs.py | Orchestrates scraping, extraction, deduplication, reachability checks and output generation. |
| validate_subscription.py | Parses supported URI formats and builds protocol-aware identity keys. |
| speedtest.py | Converts share links into sing-box outbounds and tests them through temporary local inbounds. |
| .github/workflows/collect-configs.yml | Installs sing-box, runs the pipeline and commits changed subscription output. |
| sub/all.txt | Published subscription artifact consumed by clients. |

## Collection algorithm

### Source traversal

Each channel is fetched independently from Telegram's public preview endpoint. Up to six channels are processed concurrently. Within one channel, the collector follows older preview pages with a bounded page count and stops when the configured freshness boundary is reached.

The parser extracts message identifiers, timestamps and link candidates from the message text. It deliberately avoids quoted-reply preview text. A monotonic message-ID check prevents repeated pages from causing an infinite traversal.

HTTP failures are retried. Telegram rate limiting uses the Retry-After header when available. A first-page fetch failure marks a channel as unreachable; a later-page failure ends that channel's traversal without automatically classifying the whole run as unavailable.

### Freshness and statelessness

The workflow currently runs with a 25-hour age window. Messages older than the cutoff are not included. Since every run reconstructs the output, a configuration disappears when its source message ages out unless it is reposted.

The candidate order starts as newest-first. Later stable sorting preserves that order for equal benchmark speeds.

## Validation and canonical identity

The validator accepts VLESS, VMess, Trojan and Shadowsocks URI schemes. It checks required authority/credential fields, supported transport names and selected protocol-specific requirements such as a REALITY public key. Shadowsocks plugin links are rejected by the current validator.

A canonical identity tuple is built from material connection properties rather than the raw URI string. For example, the key includes endpoint, credentials, transport, path, TLS/REALITY metadata and relevant VMess settings. Formatting differences that do not alter the outbound should not create duplicate entries.

This identity is a deterministic deduplication key. It is not a cryptographic identity and does not prove that two endpoints belong to the same operator.

Unsupported or malformed candidates are dropped before benchmarking. The validator is also used by the KestrelVPN subscription import workflow, so it acts as a compatibility filter for that client.

## Reachability and benchmark stages

### TCP prefilter

The collector extracts unique host/port pairs and tests each pair once, even when multiple share links refer to the same endpoint. The current prefilter uses up to 128 worker threads and retries failed socket attempts.

Literal private, loopback, link-local, reserved, multicast and unspecified addresses are rejected. If more than 95% of extracted endpoints fail, the pipeline treats the result as a possible runner/network incident and relaxes the reachability verdict for public candidates rather than discarding almost the entire subscription. Local/private destinations remain excluded.

A TCP success only proves that a socket accepted a connection. It is not a proxy handshake, TLS identity validation, tunnel test or security assessment.

### sing-box conversion and batch topology

speedtest.py converts supported links into sing-box outbound objects. The current converter supports the transports implemented in the script: TCP, WebSocket, gRPC, HTTPUpgrade and HTTP/H2 forms. Unsupported transports or malformed links are skipped by the converter.

Up to 100 outbounds are grouped into one temporary sing-box process. Each outbound is paired with a distinct loopback mixed inbound and a routing rule that directs that inbound to its corresponding outbound.

~~~mermaid
flowchart LR
    subgraph PROCESS["One temporary sing-box process"]
        I0["127.0.0.1:21000"] --> O0["outbound 0"]
        I1["127.0.0.1:21001"] --> O1["outbound 1"]
        IN["... inbound N"] --> ON["outbound N"]
    end
    I0 --> TEST["HTTP(S) test client"]
    I1 --> TEST
    IN --> TEST
~~~

If sing-box reports a specific invalid outbound, the corresponding candidate is removed and the batch is retried. If the startup error cannot be attributed to one entry, the batch is recursively bisected to isolate the problematic configuration.

### Latency and throughput

The pipeline first sends an HTTPS request through each local inbound to a lightweight 204 endpoint. The current latency phase uses up to 32 workers. Candidates above the configured latency ceiling are excluded from throughput testing.

Throughput testing then runs with up to eight workers to reduce bandwidth contention between simultaneous downloads. The tester tries several download hosts and measures bytes received during a bounded interval. A candidate must meet the configured minimum Mbit/s threshold.

The default workflow uses a 900-second total speed-test budget. Candidates are processed newest-first in batches of 100; if the budget expires, older untested candidates are not included in the speed-ranked result. Results are ordered by measured speed, with stable ordering for ties.

## Publication and failure safety

The workflow is scheduled at minute 7 and minute 37 of every hour and can also be started manually. It runs on ubuntu-latest, installs the latest sing-box release asset matching the workflow's Linux amd64 selection, then executes the collector.

Several guards prevent an obvious upstream or runner outage from replacing a usable published file with an empty result:

- If more than half of configured channels are unreachable, the collector exits without replacing the artifact.
- If the candidate set is empty, the existing output is left untouched.
- If the speed-test stage returns no passing candidates, the stage's result is ignored rather than interpreting the entire pool as dead.
- If sing-box is not installed when running locally, the speed-test helper warns and returns the input list unchanged. In that case the output is **not speed-verified**.

GitHub Actions commits only when the generated subscription changes. The workflow has a concurrency group to avoid overlapping scheduled collection jobs.

## Run locally

### Requirements

- Python 3.10+
- Network access to Telegram public previews and benchmark endpoints
- sing-box on PATH for actual proxy benchmark testing

### Commands

~~~bash
git clone https://github.com/alirezaseza/Public.git
cd Public

python scripts/collect_configs.py \
  --channels channels.txt \
  --output sub/all.txt \
  --max-age 25 \
  --speed-budget 900
~~~

Validate a local subscription file:

~~~bash
python scripts/validate_subscription.py input.txt -o cleaned.txt
~~~

Skip the optional benchmark stages:

~~~bash
python scripts/collect_configs.py --no-ping --no-speed
~~~

Useful options:

| Option | Default | Meaning |
|---|---:|---|
| --channels | channels.txt | Source list |
| --output | sub/all.txt | Output file |
| --max-age | 25 hours | Source message freshness window |
| --max | 3000 | Maximum published links; 0 means no cap |
| --no-ping | false | Skip TCP reachability filtering |
| --no-speed | false | Skip sing-box benchmark |
| --min-mbps | 0.5 | Minimum accepted throughput |
| --max-ms | 4000 | Maximum accepted latency |
| --speed-budget | 2400 sec | Maximum benchmark wall-clock budget |

The scheduled workflow overrides the speed budget to 900 seconds.

## Automation

The active workflow is [collect-configs.yml](.github/workflows/collect-configs.yml). GitHub Actions only discovers workflow definitions under .github/workflows/. The root-level ci.yml is a repository file, not an active workflow at that location.

The workflow installs sing-box from the latest matching GitHub release asset at runtime. This keeps the benchmark core current, but it means two runs are not guaranteed to use the same sing-box version. For reproducible benchmarking, pin a release version and verify its checksum before installation.

## Repository layout

~~~text
Public/
├── .github/
│   └── workflows/
│       └── collect-configs.yml
├── channels.txt
├── scripts/
│   ├── collect_configs.py
│   ├── validate_subscription.py
│   └── speedtest.py
├── sub/
│   └── all.txt
├── ci.yml
└── README.md
~~~

## Operational limits

- Telegram public preview markup can change and may affect extraction.
- A public channel may disable or restrict preview access.
- TCP reachability is only a coarse prefilter.
- sing-box support is limited to the outbound and transport fields implemented by speedtest.py.
- A successful benchmark is a measurement from the GitHub Actions runner's network path, not a guarantee of availability from a subscriber's ISP.
- The pipeline does not establish trustworthiness, anonymity or end-to-end security of third-party proxy operators.
- Since the workflow uses the latest matching sing-box release, benchmark behavior can change between runs.
