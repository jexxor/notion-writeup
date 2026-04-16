# NOTION Protocol Implementation Reality in This Codebase

This document explains how NOTION is actually implemented in this repository, what is fully implemented, what is conditional, and what should be described carefully.

## 0. Executive View (High-Level)

### What NOTION is in this repo

NOTION is a composite transport/security implementation with two concrete paths and one shared core.

- Path A: NOTION-TLS over TCP.
- Path B: NOTION-QUIC over UDP with HTTP/3-like mimic upgrade behavior.
- Shared Core: config validation, fingerprint policy/rotation, destination pool, cert cache, replay cache, behavioral shaping math.

### What is actually implemented end-to-end

- Weighted client-side transport selection between TCP and UDP.
- Server-side dual listener (TCP + UDP) on the same port.
- Browser-profile-oriented mimic parameters (Chrome/Firefox) via uTLS + QUIC profile mapping.
- Destination health checks and temporary destination exclusion.
- Replay protection for upgrade tokens with optional Bloom-assisted fast path.
- Traffic shaping primitives for padding and timing behaviors.

### What should be stated carefully

- "Deep L7 mimicry" should be phrased as HTTP/3-like framing/header/settings mimicry, not full browser-equivalent HTTP/3 semantics.

## 0.1 Architecture Schemas

### System decomposition

```mermaid
flowchart TB
  A[NOTION transport security config] --> B[Shared Core notion package]
  B --> B1[Config validation]
  B --> B2[Fingerprint pool + epoch rotation]
  B --> B3[Dest pool + health monitor]
  B --> B4[Cert cache + synthetic certs]
  B --> B5[Replay cache + optional Bloom]
  B --> B6[Behavioral shaping math]

  C[NOTION-TLS notiontls] --> C1[TCP dial or listen]
  C --> C2[uTLS handshake]
  C --> C3[Inner auth or splice fallback]

  D[NOTION-QUIC notionquic] --> D1[UDP + QUIC handshake]
  D --> D2[HTTP3-like mimic upgrade]
  D --> D3[Optional 0-RTT or 1-RTT replay checks]
  D --> D4[Framed data and padding pipeline]

  E[NOTION composite notiontransport] --> E1[Client weighted selection TCP or UDP]
  E --> E2[Server starts both listeners]

  B --> C
  B --> D
  C --> E
  D --> E
```

### Client-side flow

```mermaid
sequenceDiagram
  participant APP as Outbound App
  participant NT as notiontransport dialer
  participant NTL as notiontls dialer
  participant NQ as notionquic dialer
  participant REM as Remote NOTION endpoint

  APP->>NT: Dial destination
  NT->>NT: Pick TCP or UDP by transportWeights (CSPRNG)

  alt TCP selected
    NT->>NTL: Dial NOTION-TLS
    NTL->>REM: TCP + uTLS handshake
    NTL->>REM: Inner session (or fallback behavior)
  else UDP selected
    NT->>NQ: Dial NOTION-QUIC
    NQ->>REM: UDP + QUIC handshake
    NQ->>REM: Send mimic SETTINGS/HEADERS
    NQ->>REM: Upgrade with bearer and optional nonce
  end
```

### Server-side flow

```mermaid
flowchart TD
  A[Incoming connection on NOTION port] --> B{Transport type}
  B -->|TCP| C[notiontls listener]
  B -->|UDP/QUIC| D[notionquic listener]

  C --> C1[BuildNotionHandler]
  C1 --> C2[Probe hint check]
  C2 -->|valid| C3[TLS path + inner auth]
  C2 -->|invalid| C4[Redirect or splice masquerade path]

  D --> D1[Accept QUIC stream]
  D1 --> D2[Parse mimic HEADERS]
  D2 --> D3[Validate path method auth]
  D3 -->|ok| D4[200 + duplex upgrade stream]
  D3 -->|fail| D5[Masquerade or forwarded GET]
```

### Control loops (health, epoch, replay)

```mermaid
flowchart LR
  A[Fingerprint epoch timer] --> B[Rotate profile]
  B --> C[Flush cert cache]

  D[Health monitor loop per destination] --> E[Probe destination]
  E -->|success| F[Mark success + refresh cert cache]
  E -->|failure| G[Increment failure counter]
  G --> H{Above threshold?}
  H -->|yes| I[Temporarily unavailable]
  H -->|no| D
  I --> J[Retry with backoff range]
  J --> D

  K[Upgrade request with nonce] --> L[Replay cache]
  L -->|seen| M[Reject replay]
  L -->|new| N[Mark and continue auth]
```

### Reading guide

If you only need an architecture summary, read sections 0 and 1.
If you need implementation evidence and exact file references, continue to sections 2-6.

## 1. High-Level Architecture

NOTION is implemented as a layered transport/security system with shared core logic.

- Shared core package (configuration, validation, fingerprinting, destination pool, cert cache, replay cache, behavioral math):
  - [transport/internet/notion/config.go](transport/internet/notion/config.go)
  - [transport/internet/notion/fingerprint.go](transport/internet/notion/fingerprint.go)
  - [transport/internet/notion/destpool.go](transport/internet/notion/destpool.go)
  - [transport/internet/notion/replay/replay.go](transport/internet/notion/replay/replay.go)
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go)

- TCP path (NOTION-TLS):
  - Dialer: [transport/internet/notiontls/dialer.go](transport/internet/notiontls/dialer.go)
  - Listener: [transport/internet/notiontls/hub_server.go](transport/internet/notiontls/hub_server.go)
  - Server state and orchestration: [transport/internet/notion/server_impl.go](transport/internet/notion/server_impl.go)
  - TLS handling and fallback logic: [transport/internet/notion/tls.go](transport/internet/notion/tls.go)

- UDP path (NOTION-QUIC):
  - Dialer and HTTP/3 mimic upgrade flow: [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go)
  - Listener and upgrade validation: [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go)
  - QUIC profile builder: [transport/internet/notion/quic.go](transport/internet/notion/quic.go)

- Weighted composite transport (notiontls + notionquic):
  - Client-side weighted selection: [transport/internet/notiontransport/dialer.go](transport/internet/notiontransport/dialer.go)
  - Server-side dual listener on same port: [transport/internet/notiontransport/hub_server.go](transport/internet/notiontransport/hub_server.go)

- Config integration (JSON to notion.Config mapping):
  - [infra/conf/transport_internet.go](infra/conf/transport_internet.go#L1724)

## 2. Real Feature Status

### 2.1 Memory Pooling

Status: Implemented in hot paths, not as a single global pool for all NOTION logic.

- TCP shaping path uses bytespool allocation/free:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L38)
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L140)

- QUIC path uses both bytespool and sync.Pool:
  - padding frame buffer sync.Pool: [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L24)
  - pool get/put: [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L106)
  - pool return helper: [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L119)
  - writer allocations with bytespool: [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L499)
  - writer free: [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L637)

Honest wording guidance:

- Correct: memory pooling and buffer reuse implemented in critical NOTION-TLS/NOTION-QUIC write paths to reduce allocations and GC pressure.
- Needs evidence before claiming: exact throughput multiplier such as 4x.

### 2.1.1 Explicit Upload-Path Optimizations

This section lists concrete, code-visible optimizations that directly target write/upload processing efficiency.

- bytespool-backed queue storage in both TCP and QUIC shaping paths to reduce per-chunk allocations:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L38)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L499)

- sync.Pool reuse for QUIC padding-frame buffers to avoid repeated large temporary allocations:
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L24)
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L106)

- batch queue drain under one lock (O(1) per chunk), reducing lock pressure in scheduler loops:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L48)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L526)

- atomic first-write fast path (mutex avoided on hot first-send decision):
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L68)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L551)

- bounded first-write bypass to reduce startup latency before queued pacing takes over:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L77)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L661)

- controlled chunk splitting with capped inter-burst delay budget so large writes do not stall scheduler progress:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go#L93)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L576)

- frame construction outside the writer lock, with lock held only around the single underlying write:
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L45)
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L84)

- reusable frame header buffer in reader path to avoid per-frame header allocation:
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go#L143)

- raw-target path for queued raw padding frames to avoid redundant processing and double-padding in the shaped pipeline:
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L277)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L544)

Scope note:

- These are implementation-level optimizations. They justify reduced allocation/lock overhead claims, but not a fixed numeric throughput multiplier without dedicated benchmark data.

### 2.2 Hybrid Stack (uTLS + QUIC)

Status: Implemented.

- NOTION-TLS dialer enforces uTLS-based client behavior:
  - [transport/internet/notiontls/dialer.go](transport/internet/notiontls/dialer.go#L16)
  - [transport/internet/notiontls/dialer.go](transport/internet/notiontls/dialer.go#L41)

- QUIC config supports profile-dependent behavior and uTLS ClientHello ID:
  - [transport/internet/notion/quic.go](transport/internet/notion/quic.go#L29)
  - [transport/internet/notion/quic.go](transport/internet/notion/quic.go#L93)

- Profile-to-uTLS mapping:
  - [transport/internet/notion/fingerprint.go](transport/internet/notion/fingerprint.go#L30)

### 2.3 Browser Fingerprint Mimicry and L7 Mimicry

Status: Implemented with clear scope boundaries.

- Fingerprint pool, epoch rotation, and profile policy:
  - [transport/internet/notion/fingerprint.go](transport/internet/notion/fingerprint.go)

- HTTP/3-like mimic flow via quic-go http3 mimic APIs:
  - client mimic connection and SETTINGS/HEADERS: [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L152)
  - server-side mimic handling: [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L100)

- Important scope note in code:
  - the client file explicitly states this is frame-level mimicry, not a full real HTTP/3 stack:
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L2)

Honest wording guidance:

- Correct: HTTP/3-like framing and header/settings mimicry for camouflage.
- Use care with: deep L7 mimicry claims that imply complete browser-equivalent HTTP/3 semantics.

### 2.4 Destination Pool, Health Checks, and Certificate Lifecycle

Status: Implemented.

- Weighted destination selection and failure tracking:
  - [transport/internet/notion/destpool.go](transport/internet/notion/destpool.go#L31)

- Health monitor probes with separate intervals for available and unavailable destinations:
  - [transport/internet/notion/destpool.go](transport/internet/notion/destpool.go#L461)

- Certificate cache with bounded capacity and max-age:
  - [transport/internet/notion/destpool.go](transport/internet/notion/destpool.go#L261)

- Epoch coordinator flushes cert cache when fingerprint epoch rotates:
  - [transport/internet/notion/server_impl.go](transport/internet/notion/server_impl.go#L203)
  - [transport/internet/notion/server_impl.go](transport/internet/notion/server_impl.go#L217)

Honest wording guidance:

- Correct: destination pool with health checks, failure-based temporary exclusion, cert cache refresh on epoch rotation.
- Use care with: automatic certificate rotation phrasing that implies NOTION rotates ownership certificates itself; code primarily fetches/rebuilds synthetic certs based on upstream destination cert state and cache policy.

### 2.5 Replay Protection, 0-RTT, and Bloom Filter

Status: Implemented and configurable.

- Replay cache with exact map as authoritative source and optional Bloom optimization:
  - [transport/internet/notion/replay/replay.go](transport/internet/notion/replay/replay.go)

- 0-RTT and 1-RTT replay paths in NOTION-QUIC server upgrade validation:
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L218)

- 0-RTT bearer construction in client upgrade path:
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L81)

Honest wording guidance:

- Correct: optional 0-RTT with nonce-based replay protection and configurable replay cache, Bloom filter optional.

### 2.5.1 Refined Mechanics: 0-RTT vs 1-RTT in NOTION-QUIC

This section describes the exact behavior in current code, not generic QUIC theory.

#### What these modes protect

Both modes protect NOTION-QUIC upgrade authorization from token replay.

- Scope of protection: upgrade Bearer credential reuse.
- Not scope: generic replay protection for all post-upgrade application payload bytes.

#### Shared infrastructure

- One replay cache is created when either mode is enabled:
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L489)
- Replay cache internals:
  - authoritative exact nonce map with TTL and max size,
  - optional Bloom filter as fast pre-check.
  - [transport/internet/notion/replay/replay.go](transport/internet/notion/replay/replay.go)

#### Client-side Bearer construction

Mode selection is in buildUpgradeBearer.

- 0-RTT mode (Allow0RTT=true):
  - Bearer format: nonce(16) || token(16)
  - exact wire length expected by server branch: 32 bytes
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L81)

- 1-RTT replay protection mode (Enable1RTTReplayProtection=true):
  - Bearer format: nonce(16) || auth_token(variable length)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L97)

- Neither mode enabled:
  - Bearer format: raw auth token
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L108)

#### Server-side validation branches

In upgrade request handling, server extracts Bearer and selects branch by config and token length.

- 0-RTT branch:
  - condition: Allow0RTT && len(token)==32 && replayCache!=nil
  - server parses nonce(16) + token(16), rejects if nonce seen, otherwise validates token part.
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L235)

- 1-RTT replay branch:
  - condition: Enable1RTTReplayProtection && len(token)>=16 && replayCache!=nil
  - server parses nonce(16) + token(rest), rejects replayed nonce, validates remaining token.
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L244)

- Fallback branch:
  - validates raw token with no nonce replay check.
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L253)

Validation flow schema:

```mermaid
flowchart TD
    A[Upgrade request with Bearer] --> B{Allow0RTT and len=32?}
    B -->|yes| C[nonce16 + token16]
    C --> D{SeenOrMark nonce}
    D -->|seen| X[Reject replay]
    D -->|new| E[Validate token16]

    B -->|no| F{Enable1RTTReplayProtection and len>=16?}
    F -->|yes| G[nonce16 + tokenRest]
    G --> H{SeenOrMark nonce}
    H -->|seen| X
    H -->|new| I[Validate tokenRest]

    F -->|no| J[Validate raw token]
```

#### QUIC-level 0-RTT settings

When Allow0RTT is enabled, listener and dialer also enable QUIC 0-RTT-related settings.

- server enables session tickets and quic Allow0RTT:
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go#L480)
- client enables quic Allow0RTT:
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go#L146)

Implementation note:

- In current code, replay enforcement is tied to upgrade Bearer parsing/validation branches on the request stream.
- So practical security gain is application-auth replay resistance for upgrade requests, using nonce cache semantics.

#### Why 1-RTT replay protection is still useful

Even if transport is fully established (1-RTT), bearer credentials can still be replayed if leaked or captured from endpoints/logging layers.
Adding nonce+cache prevents reusing the same authorization material within cache TTL/max-size window.

#### Operational caveats

- 0-RTT branch requires exact 32-byte bearer in this implementation.
- 1-RTT replay protection supports variable token length after the nonce.
- Bloom filter does not make accept/reject decisions alone; exact cache is authoritative.
  - [transport/internet/notion/replay/replay.go](transport/internet/notion/replay/replay.go)

### 2.6 Traffic Shaping and Statistical Sampling

Status: Implemented.

- Gaussian sampling for padding lengths:
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go#L12)

- Exponential inter-arrival for heartbeat and burst interval scheduling:
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go#L101)
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go#L143)

- TCP write pacing implementation:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go)

- QUIC framed padding and shaping write pipeline:
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go)
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go)

Honest wording guidance:

- Correct: Gaussian for padding size; Poisson-style process via exponential inter-arrival for timing events.

### 2.6.1 Behavioral Block: Motivation and How It Works

Status: Implemented as an optional behavior layer for NOTION-TLS and NOTION-QUIC.

#### Motivation

The behavioral block exists to make traffic less rigid and less fingerprintable while preserving protocol correctness.

- Reduce deterministic timing artifacts (for example very tight 0-1 ms burst patterns in TCP writes).
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go)
- Add controlled variability in packet and padding behavior (size and interval distributions).
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go)
- Preserve inner-stream correctness when adding padding on QUIC upgrade streams.
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go)
  - [transport/internet/notionquic/framing_test.go](transport/internet/notionquic/framing_test.go)

#### Design model

Behavioral mode is policy-driven through BehavioralConfig, then resolved per connection into sampled runtime parameters.

- Config surface and knobs:
  - [transport/internet/notion/config.go](transport/internet/notion/config.go)
- Per-connection parameter resolution:
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go)

High-level component model:

```mermaid
flowchart LR
    A[BehavioralConfig] --> B[ResolveBehavioralParams per connection]
    B --> C[PaddingSampler Gaussian size]
    B --> D[BurstShaper exponential interval]
    B --> E[HeartbeatScheduler exponential interval]

    C --> F[Per-write padding]
    C --> G[Idle padding]
    D --> H[Write pacing and chunk release]
    E --> I[Idle tick timing]
```

#### Runtime behavior by transport

1. NOTION-TLS path (TCP)

- If shapeTiming is enabled, writes are queued and released by a scheduler instead of immediate pass-through.
- First write can bypass queue for lower startup latency, while subsequent writes are paced.
- Optional chunk splitting with inter-burst delay further smooths burst signatures.
- Core implementation:
  - [transport/internet/notiontls/tls_shaper.go](transport/internet/notiontls/tls_shaper.go)

2. NOTION-QUIC path (UDP)

- Writes can pass through a staged pipeline: framing, per-write padding, idle padding, and optional shaping queue.
- Padding is sent as dedicated padding frames, not mixed into application bytes.
- On receive side, frameReader discards padding frames and reconstructs the original data stream.
- Core implementation:
  - [transport/internet/notionquic/dialer.go](transport/internet/notionquic/dialer.go)
  - [transport/internet/notionquic/framing.go](transport/internet/notionquic/framing.go)

Pipeline schema (QUIC behavioral path):

```mermaid
flowchart LR
    A[App writes] --> B[upgradeStreamWriter data frames]
    B --> C[paddingWriter optional]
    C --> D[idlePaddingWriter optional]
    D --> E[shapedWriter optional]
    E --> F[QUIC stream]
    F --> G[Server frameReader]
    G --> H[Data frames to inner handler]
    G --> I[Padding frames dropped]
```

#### Statistical primitives used

- Gaussian-like sampling for padding length.
- Exponential inter-arrival sampling for burst and heartbeat timing.
- Range-based randomization for per-connection parameter diversity.
- Implementation:
  - [transport/internet/notion/behavioral.go](transport/internet/notion/behavioral.go)

#### Guardrails and correctness constraints

- QUIC framing is required to avoid data corruption when behavioral padding is active.
- Behavioral knobs are optional and environment-dependent; defaults apply when unset.
- 0-RTT logic is separate from behavioral logic and belongs to NOTION-QUIC replay/auth flow.
  - [transport/internet/notionquic/hub_server.go](transport/internet/notionquic/hub_server.go)

#### Practical interpretation for docs and resume

- Safe claim: implemented optional behavioral traffic shaping with padding/timing stochasticity and framed QUIC padding to preserve inner-stream correctness.

### 2.7 Probe Resistance and Redirect Behavior

Status: Implemented for session_id-based hint mode.

- Probe hint parsing and validation:
  - [transport/internet/notion/tls.go](transport/internet/notion/tls.go#L206)

- Server handler wiring for hint tags and redirect destination:
  - [transport/internet/notion/server_impl.go](transport/internet/notion/server_impl.go#L69)

- Redirect destination selection from fixed redirect or destination pool:
  - [transport/internet/notion/server_impl.go](transport/internet/notion/server_impl.go#L239)

### 2.8 Server Authentication and MITM Resistance

Status: Implemented.

- Ed25519-signed synthetic cert creation:
  - [transport/internet/notion/cert_server.go](transport/internet/notion/cert_server.go#L66)

- Client verification against server public key:
  - [transport/internet/notion/cert.go](transport/internet/notion/cert.go)

## 3. Weighted Transport Behavior: Client vs Server

This is important for accurate architecture description.

- Client side:
  - chooses TCP or UDP by CSPRNG-weighted selection from transportWeights:
  - [transport/internet/notiontransport/dialer.go](transport/internet/notiontransport/dialer.go)

- Server side:
  - starts both TCP and UDP listeners on the same port; transportWeights is not used to disable one side.
  - [transport/internet/notiontransport/hub_server.go](transport/internet/notiontransport/hub_server.go#L17)

## 4. Configuration Surface and Defaults

The JSON mapping for NOTION settings is integrated in infra/conf and mapped into notion.Config.

- NotionSettings structure and mapping:
  - [infra/conf/transport_internet.go](infra/conf/transport_internet.go#L1724)

- Includes settings for:
  - destination and cert cache policy
  - fingerprint policy and epoch
  - behavioral shaping
  - replay cache and 0-RTT / 1-RTT replay controls
  - probe hint and redirect behavior
  - transportWeights for weighted dialing

## 5. What Is Demonstrably True

Demonstrably implemented in code:

- memory pooling in hot data paths
- destination pool with health checks and temporary exclusion
- replay protection with optional Bloom optimization
- behavioral traffic shaping with statistical sampling
- weighted client-side transport selection and dual-protocol listener
- uTLS and profile-based QUIC/TLS mimic settings


