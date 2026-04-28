# ⚡ LAO: Latency Arbitrage Orchestrator

A latency-critical arbitrage engine implemented in modern C++, designed to exploit cross-exchange inefficiencies within microsecond-scale execution windows.

The system is built around deterministic computation, zero-allocation hot paths, cache-efficient data layouts, and lock-free communication, reflecting production-grade distributed infrastructure where predictability and performance are first-class constraints.

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                    STRATEGY ENGINE                          │
│  Opportunity detection • Signal generation • Risk controls  │
├────────────────────────────────────────────────────────────┤
│          ORDER MANAGEMENT & EXECUTION LAYER                 │
│  Order lifecycle • State transitions • Fill reconciliation  │
├───────────────────────┬────────────────────────────────────┤
│    EXCHANGE INTERFACE │       EXCHANGE INTERFACE            │
│  ┌──────────────┐     │     ┌──────────────┐               │
│  │ Market Data  │     │     │ Market Data  │               │
│  │ Ingestion    │     │     │ Ingestion    │               │
│  └──────────────┘     │     └──────────────┘               │
│  ┌──────────────┐     │     ┌──────────────┐               │
│  │ Execution    │     │     │ Execution    │               │
│  │ Gateway      │     │     │ Gateway      │               │
│  └──────────────┘     │     └──────────────┘               │
├───────────────────────┴────────────────────────────────────┤
│         LOW-LATENCY INFRASTRUCTURE LAYER                    │
│  Event loops • Efficient I/O • Network optimization         │
└────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
CELAE/
├── CMakeLists.txt                 # Build configuration (CMake 3.20+, C++20)
├── apps/
│   └── main.cpp                   # Entry point
├── include/arb/
│   ├── core/
│   │   ├── types.hpp              # Fundamental types: Price, Quantity, Timestamp, OrderId
│   │   ├── price_level.hpp        # L2 price level (price + quantity aggregate)
│   │   ├── order.hpp              # Order struct (aggregate for execution layer)
│   │   └── order_book.hpp         # Chunked-array order book (BookSide, OrderBook)
│   └── utils/
│       ├── clock.hpp              # High-resolution timing (steady_clock, ScopedTimer)
│       ├── ring_buffer.hpp        # Lock-free SPSC ring buffer for inter-thread comms
│       └── memory_pool.hpp        # Pre-allocated object pool (zero-alloc hot path)
├── tests/
│   └── test_order_book.cpp        # Unit tests for OrderBook (Google Test)
├── bench/
│   └── bench_order_book.cpp       # Latency benchmarks for OrderBook (Google Benchmark)
├── src/                           # C++ implementation files
└── docs/                          # Architecture & tuning docs
```

---

## 💎 Key Design Decisions

### 🔢 Fixed-Point Arithmetic
All monetary values are represented using **fixed-point integers (`int64_t`, scale = 1e8)** instead of floating point.

Floating-point arithmetic is inherently non-deterministic (`0.1 + 0.2 ≠ 0.3`), making it unsuitable for financial systems where **precision and reproducibility are mandatory**.

---

###  Strong Types
`Price`, `Quantity`, `Timestamp`, `OrderId`, and `Duration` are implemented as **distinct strong types** via a `StrongType<T, Tag>` wrapper.

This enforces **compile-time correctness**, preventing logical errors such as passing a quantity where a price is expected.

---
###  Lock-Free Communication
Inter-thread communication is implemented using a **Single-Producer, Single-Consumer (SPSC) ring buffer**:

- Power-of-2 capacity → bitwise indexing (no modulo overhead)  
- `alignas(64)` on atomic indices → eliminates false sharing  
- `memory_order_acquire` / `memory_order_release` → correct ordering without locks  

➡️ Ensures **predictable, low-latency communication under contention**

---

### Cache-Efficient Order Book
The order book is optimized for **cache locality and allocation-free execution**:

- Price space partitioned into fixed-size **chunks**  
  → O(1) lookup, bounded O(ChunkSize) updates  
- Flat, contiguous storage instead of pointer-heavy structures  
- Pre-allocated memory pool for order storage  
- O(1) access to best bid/ask  

➡️ Minimizes cache misses — the dominant cost in latency-critical systems

---

## 🛠️ Build

```bash
mkdir build && cd build
cmake ..
cmake --build . --config Release