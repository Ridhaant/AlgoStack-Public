<p align="center">
  <img src="docs/assets/algostack-public-3d-hero.svg" alt="AlgoStack-Public 3D Isometric Systems Blueprint Hero" width="100%" />
</p>

<h1 align="center">AlgoStack Public — Architectural Overview &amp; Subsystem Index</h1>

<p align="center">
  <strong>Public systems blueprint &amp; white-label engineering summary for AlgoStack's multi-market execution, IPC, GPU sweeping, and cryptographic perimeter architecture.</strong>
</p>

<p align="center">
  <a href="https://github.com/Ridhaant/AlgoStack">
    <img src="https://img.shields.io/badge/Core%20Implementation-AlgoStack%20(62.9K%20LOC)-0284c7?style=for-the-badge&logo=github&logoColor=white" alt="AlgoStack Core Implementation" />
  </a>
  <img src="https://img.shields.io/badge/Architecture-Distributed%20Systems-0f766e?style=for-the-badge" alt="Distributed Systems" />
  <img src="https://img.shields.io/badge/HPC-CuPy%20CUDA%20%7C%20Numba%20JIT-65a30d?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA and Numba JIT" />
  <img src="https://img.shields.io/badge/IPC-ZeroMQ%20PUB%2FSUB-dc2626?style=for-the-badge&logo=zeromq&logoColor=white" alt="ZeroMQ IPC" />
</p>

---

## Companion Extracted Libraries

Four independent subsystems extracted out of the parent [AlgoStack](https://github.com/Ridhaant/AlgoStack) platform are maintained and tested in dedicated open repositories:

<p align="center">
  <img src="docs/assets/architecture-ecosystem-3d.svg" alt="AlgoStack Extracted Open-Source Libraries 3D Architecture" width="100%" />
</p>

| Component | Focus | Repository |
| :--- | :--- | :--- |
| **Compute Engine** | 3-tier CUDA / Numba JIT / NumPy parameter sweeping & `Decimal` step grids | [**Ridhaant/VectorSweep**](https://github.com/Ridhaant/VectorSweep) |
| **Market Data Bus** | Topic-routed ZeroMQ PUB/SUB + atomic `os.replace()` JSON fallback | [**Ridhaant/Nexus-Price-Bus**](https://github.com/Ridhaant/Nexus-Price-Bus) |
| **Financial NLP** | Indian RSS ingestion, 11-sector tagging, SHA-256 FIFO dedup & Dash UI | [**Ridhaant/SentiTrade**](https://github.com/Ridhaant/SentiTrade) |
| **Security & Auth** | AES-256-GCM AEAD, RFC 6238 TOTP, RBAC, Shamir shares & hash-chained audit | [**Ridhaant/SentinelVault**](https://github.com/Ridhaant/SentinelVault) |

---

## Core Architectural Pillars &amp; Skills Demonstrated

1. **Auto-Healing Process Supervision (`autohealer.py`):** Maps supervised trading, scanning, and monitoring workers with restart rate guards, market-calendar session boundaries, CPU affinity pinning, and captive-portal keepalive monitoring.
2. **ZeroMQ HWM IPC + Crash-Safe Snapshots (`ipc_bus.py`):** Isolates high-frequency quote fan-out from blocking disk I/O via `SNDHWM`/`LINGER=0` sockets backed by write-then-`os.replace()` JSON atomicity.
3. **Zero-Drift Vectorised Sweeping (`sweep_core.py`, `gpu_sweep.py`):** Evaluates full intraday target/stop-loss state matrices via GPU VRAM or `@njit(parallel=True)` LLVM loops using 28-digit `Decimal` grids.
4. **Zero-Trust Enterprise Security (`enterprise_auth.py`):** Self-hosted Argon2id/TOTP authentication with tamper-evident SHA-256 JSONL audit chaining.

| Recruiter Focus | Skills Demonstrated Across Linked Implementations | Where Verified Code Lives |
| :--- | :--- | :--- |
| **HPC &amp; Quant Engineering** | CUDA / CuPy, Numba `@njit`, SoA NumPy vectorisation, `Decimal(prec=28)` grids | [**Ridhaant/VectorSweep**](https://github.com/Ridhaant/VectorSweep) (`11/11` pytest) |
| **Distributed Systems &amp; IPC** | ZeroMQ `PUB/SUB`, `SNDHWM`/`LINGER=0`, POSIX/NT atomic `os.replace()` snapshots | [**Ridhaant/Nexus-Price-Bus**](https://github.com/Ridhaant/Nexus-Price-Bus) (`5/5` pytest) |
| **Applied NLP &amp; Streaming** | VADER + NSE/BSE lexicon scoring, SHA-256 `10K` FIFO dedup, Plotly Dash | [**Ridhaant/SentiTrade**](https://github.com/Ridhaant/SentiTrade) (`17/17` pytest) |
| **Security &amp; Production Suite** | AES-256-GCM AEAD, Argon2id, RFC 6238 TOTP, Hash Audit Logs, Multi-Market Watchdog | [**Ridhaant/SentinelVault**](https://github.com/Ridhaant/SentinelVault) &amp; [**Ridhaant/AlgoStack**](https://github.com/Ridhaant/AlgoStack) |

> **Honest Repository Scope:** This `AlgoStack-Public` repository holds the public directory layout (`0`-byte architectural placeholders) and visual documentation index; full executable Python modules (`62,987` LOC across `75` files) and live terminal screenshots are hosted in [**Ridhaant/AlgoStack**](https://github.com/Ridhaant/AlgoStack) and the 4 tested companion repositories linked above.
