<p align="center">
  <img src="docs/assets/nexus-3d-hero.svg" alt="Nexus-Price-Bus 3D Isometric ZeroMQ PUB/SUB Hero" width="100%" />
</p>

<h1 align="center">Nexus-Price-Bus</h1>

<p align="center">
  <strong>Low-latency ZeroMQ PUB/SUB multi-source market data aggregator with crash-safe atomic JSON fallback.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ZMQ%20Loopback-109%2C241%20msg%2Fs-0284c7?style=for-the-badge&logo=zeromq&logoColor=white" alt="109,241 msg/s ZeroMQ Loopback" />
  <img src="https://img.shields.io/badge/Atomic%20Write-os.replace()%201.88ms-059669?style=for-the-badge" alt="Atomic os.replace" />
  <img src="https://img.shields.io/badge/Pytest-5%20%2F%205%20Passing-15803d?style=for-the-badge&logo=pytest&logoColor=white" alt="5/5 Pytest Passing" />
  <img src="https://img.shields.io/badge/Codebase-1%2C518%20LOC%20Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="1518 LOC Python" />
</p>

---

## Engineering Overview

Multi-process trading architectures break when every scanner and dashboard polls external APIs independently or reads partially flushed files. **Nexus-Price-Bus** centralizes market ingestion behind a dual-transport IPC layer:

- **Unified Multi-Source Feeds (`nexus_price_bus.py`, `price_service.py`):** Normalizes NSE equities (`yfinance` 1-second batch polling), Binance crypto pairs (WebSocket stream), and custom Python feed callables with `pytz` IST timestamps.
- **Topic-Filtered ZeroMQ Fan-Out (`ipc_bus.py`):** Publishes `equity`, `crypto`, `commodity`, and merged `all` topics over `tcp://127.0.0.1:28081` using `SNDHWM` backpressure bounds and `LINGER=0` teardown guarantees.
- **Lock-Safe Atomic JSON Fallback (`_AtomicJsonWriter`):** Serializes snapshots to `<path>.tmp` and swaps via POSIX/NT atomic `os.replace()`, preventing torn reads even under 50+ concurrent writer threads.
- **Delta Deduplication:** Suppresses no-op ticks where `abs(new_price - prev_price) < 1e-9` before dispatching across sockets or disks.

---

## Verified Local Transport Telemetry

<p align="center">
  <a href="docs/screenshots/01_zmq_telemetry_benchmark.png">
    <img src="docs/screenshots/01_zmq_telemetry_benchmark.png" alt="Nexus-Price-Bus ZeroMQ Loopback and Atomic Write Telemetry" width="100%" />
  </a>
</p>

*Measured locally on Windows Python 3.13 (`2,000/2,000` ZMQ `PUB/SUB` messages delivered on `127.0.0.1` in `18.31 ms` = `109,241 ticks/s`; `200` `_AtomicJsonWriter` snapshots flushed in `375.21 ms`; `5/5` tests passing in `4.23s`).*

---

## 3D Dual-Transport IPC Architecture

<p align="center">
  <img src="docs/assets/zmq-architecture-3d.svg" alt="Nexus-Price-Bus 3D Isometric Dual-Transport Architecture" width="100%" />
</p>

## 3D ZMQ Backpressure &amp; Crash-Safe Recovery Flow

<p align="center">
  <img src="docs/assets/zmq-framing-recovery-3d.svg" alt="Nexus-Price-Bus 3D ZMQ HWM Framing and os.replace Atomic Persistence" width="100%" />
</p>

### Skills Applied &amp; Engineering Learnings

| Skill Area | Implemented Techniques &amp; Modules | Key Engineering Takeaway |
| :--- | :--- | :--- |
| **Low-Latency IPC** | ZeroMQ `PUB/SUB` (`pyzmq`), Topic framing (`equity`, `crypto`, `all`), `SNDHWM`, `LINGER=0`, `SNDTIMEO` (`ipc_bus.py`, `nexus_price_bus.py`) | Setting explicit send high-water marks and zero linger prevents a slow UI consumer from blocking upstream publishers or hanging process shutdown (`109,241 msg/s` verified on loopback). |
| **Crash-Safe Storage** | `threading.Lock` + temp-file write + `os.replace()` atomic rename (`_AtomicJsonWriter`) | Direct `open(..., "w")` overwrites expose readers to partial/corrupt JSON under concurrency; temp-write followed by OS-level atomic rename guarantees valid snapshots even under 50 concurrent writer threads. |
| **Real-Time Data Ingestion** | `yfinance` 1s batch equity polling, Binance WebSockets, custom feed adapters, `1e-9` delta suppression | Centralizing external market polling into a single daemon eliminates duplicate API rate-limit pressure across downstream scanners and suppresses redundant unchanged ticks. |
| **Verification Discipline** | Standalone `pytest` concurrency &amp; round-trip suite (`test_nexus_price_bus.py`, `5/5` passing) | Stress-testing 50 concurrent threads writing/reading `_AtomicJsonWriter` validates thread safety and POSIX/NT rename semantics empirically. |

---

## Program Structure

```text
Nexus-Price-Bus/
├── nexus_price_bus.py       # PriceBus & PriceSubscriber + _AtomicJsonWriter + delta dedup (580 lines)
├── ipc_bus.py               # Low-level ZeroMQ / Redis abstraction layer (496 lines)
├── price_service.py         # Background exchange polling & multi-source normalization service (322 lines)
├── example_publisher.py     # Minimal runnable ZMQ tick publisher example (49 lines)
├── test_nexus_price_bus.py  # 5 unit & concurrency tests (50-thread atomic writes + bus lifecycle) (71 lines)
├── requirements.txt         # pyzmq, yfinance, websocket-client, pytz
└── docs/
    ├── assets/              # Animated 3D isometric SVGs (nexus-3d-hero.svg, zmq-architecture-3d.svg, zmq-framing-recovery-3d.svg)
    └── screenshots/         # Measured loopback & durability capture (01_zmq_telemetry_benchmark.png)
```

---

## Quick Start & Testing

```bash
pip install -r requirements.txt
pytest test_nexus_price_bus.py -v    # 5 / 5 passing
python example_publisher.py
```
