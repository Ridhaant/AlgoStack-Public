<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=timeGradient&height=120&section=header&text=AlgoStack%20Core%20Engine&fontSize=50&fontAlignY=40&desc=Institutional-Grade%20Trading%20Infrastructure&descAlignY=65" alt="AlgoStack Banner" width="100%" />

<br><br>

<a href="https://github.com/Ridhaant">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2563EB&center=true&vCenter=true&width=800&lines=>_INITIATING_ALGOSTACK_ENGINE...;>_LOADING_37%2C228_LOC...;>_SPAWNING_24_CONCURRENT_PROCESSES...;>_SYSTEMS_ONLINE" alt="Typing SVG" />
</a>

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Distributed_Systems-black?style=for-the-badge&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Concurrency-Multiprocessing-black?style=for-the-badge&logo=gnubash&logoColor=4EAA25" />
  <img src="https://img.shields.io/badge/HPC-CUDA_%7C_JIT-black?style=for-the-badge&logo=nvidia&logoColor=76B900" />
  <img src="https://img.shields.io/badge/Data_Bus-ZeroMQ_IPC-black?style=for-the-badge&logo=zeromq&logoColor=DF0000" />
</p>

### Sole-Authored & Architected by **[Ridhaant Thackur](https://ridhaant.github.io/portfolio/)**
*Computer Science & Engineering | High-Performance Computing | FinTech*

</div>

---

## ⚡ Engineering Prowess & System Architecture

**AlgoStack** is not a standard application—it is a **37,228-line distributed trading infrastructure** built from scratch to operate concurrently across the Indian Equities (NSE), Commodities (MCX), and Crypto (Binance) markets. 

Built with zero reliance on heavy frameworks, the engine demonstrates extreme programming principles, low-level memory management, and high-performance computing (HPC) techniques natively engineered in Python and C++.

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=Ridhaant&repo=AlgoStack-Public&theme=tokyonight&show_icons=true" />
</div>

<br>

### 🧠 1. Auto-Healing Process Topology
> **Problem:** Live trading systems cannot crash. Standard try/catch blocks are insufficient for kernel-level socket drops or memory faults.
> 
> **Solution:** Engineered a custom **Process Supervisor (`autohealer.py`)** that manages 24 distinct OS processes. It maps dependencies natively, monitors heartbeat signals via IPC, and executes targeted, dependency-ordered restarts in micro-seconds without dropping active positions.

### 🚄 2. Atomic ZeroMQ IPC Data Bus
> **Problem:** Database I/O is too slow for high-frequency tick data distribution across 24 processes.
> 
> **Solution:** Architected a **High-Water Mark (HWM) PUB/SUB messaging bus** using ZeroMQ. The bus handles thousands of atomic JSON writes per second, utilizing backpressure mechanisms to ensure flawless, non-blocking inter-process communication natively in memory.

### 🖥️ 3. GPU-Accelerated Parameter Sweeping
> **Problem:** Evaluating millions of algorithmic variants across full intraday price series is bottlenecked by the Python GIL.
> 
> **Solution:** Built `VectorSweep`, an auto-detecting compute fallback library. It attempts vectorized matrix evaluation on the GPU via **CuPy (CUDA 12)**. If GPU hardware is missing, it drops to **Numba JIT compilation**, and finally to **NumPy Broadcasting**. Result: **1.2M+ evaluations per tick** without Python `float64` step drift.

### 🌐 4. Custom RFC-6238 Authentication Stack
> **Problem:** Third-party auth providers introduce external latency and privacy risks.
> 
> **Solution:** Built `SentinelVault`, a self-hosted, 1,481 LOC authentication service fully compliant with **RFC-6238 for TOTP Two-Factor Authentication**, backed by Role-Based Access Control (RBAC), CSRF hardening, and tamper-evident audit logs.

<br>

---

## 📊 Developer Metrics & Analytics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Ridhaant&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" width="48%" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Ridhaant&theme=tokyonight&hide_border=true" width="48%" />
</div>
<br>
<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ridhaant&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true&layout=compact" />
</div>

---

## 🛡️ White-Label & Licensing

**Copyright (c) 2026 Ridhaant Thackur - AlgoStack Enterprise**
*All rights reserved. Unauthorized commercial use, direct duplication of proprietary trading algorithms, or resale is strictly prohibited.*

<div align="center">
  <br>
  <a href="https://ridhaant.github.io/portfolio/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=2000&color=10B981&center=true&vCenter=true&width=400&lines=View+Interactive+Portfolio+->;Contact+for+Enterprise+Access" alt="Portfolio Link" />
  </a>
</div>
