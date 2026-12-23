# ZCU102 Radar Software: A72 → A53 Implications & Linux Core Partitioning

Study & Plan, 2026-12-23. Grounded in `radar-processor` branch `mak/product_scene_split`
(`HIL_SPLIT_PLAN.md`, `device/hil/zcu102/`).

## In one minute

- **Why A72 → A53 worked on the first try:** A Cortex-A53 core is roughly 2–3× slower per thread
  than a Cortex-A72 on branchy or floating-point code, *but* splitting the simulator onto the
  VCK190 removed the heaviest CPU work (`scene_gen` slot feeding, `cl_emu_plan`, target kinematics,
  autopilot, and the 244 ms self-check). One bare-metal A53 core already keeps up with the
  **9.58 ms look / 2.67 ms shortest CPI** budget with zero drops over a 510M-pulse overnight soak.
- **Today we are using 1 of 6 PS cores** (`psu_cortexa53_0`) on ZU9EG, with non-coherent DDR ports
  (`HP0..HP2`) and a single sequential polling loop. That leaves no safety wall between hard
  real-time radar deadlines and soft real-time UI telemetry.
- **Three things are marginal on a single A53:**
  1. **864 KB/look of dB-map cache invalidation + scalar byte scanning** (`rp_rti_add`,
     `rp_map_decimate`) that exists *only* to draw the operator UI.
  2. **~1,600 wasted `double` `sin`/`cos` calls per airborne CPI** inside `cl_setup()` that
     `cl_centre_plan()` never uses.
  3. **Head-of-line blocking** when a 256-detection burst, airborne clutter planning, and ~60 lwIP
     UDP packets (~45 Mb/s) all fight for the same core inside an ~11 ms elastic window.
- **Long-term Linux plan in two stages:**
  1. **Near term (`PREEMPT_RT` Linux on 4× A53):** One codebase, fast to bring up. Isolate
     **Cores 2–3** (`isolcpus`) for the real-time radar loop and tracker; keep Linux housekeeping
     on **Core 0** and UI telemetry/recording on **Core 1**.
  2. **Production (AMP: Linux on 4× A53 + Hard-RT on Cortex-R5F):** Move PL slot feeding,
     `AV_DWELL`/`AV_TRACK` timing, and RF/AESA safety interlocks onto **R5F-0** (running out of
     zero-wait-state 128 KB TCM). Linux can then log, upgrade, or even restart userspace without
     ever making a pulse late.
- **Two hardware tweaks unlock Linux cleanly:** move `cfar` and `doppler` AXI masters to
  **cache-coherent `HPC0`/`HPC1`** (keep `corner_turn` on non-coherent `HP0`), and wire a
  **PL-to-PS interrupt** on `cfar` CPI completion so the RT thread sleeps instead of spinning.

---

## Today: A72 vs A53 at a glance

Think of the two processors this way:
- **Cortex-A72 (VCK190)** is a **wide, out-of-order sports car** — it looks ahead in the
  instruction stream, hides cache misses, and chews through `double` math and branches effortlessly.
- **Cortex-A53 (ZCU102)** is a **narrow, in-order workhorse** — it executes instructions strictly
  in order, stalls whenever a cache line or `sin()`/`log10()` isn't ready, *but* ZU9EG gives you
  **four of them plus two Cortex-R5F real-time cores**.

| Property | VCK190 (`xcvc1902`) | ZCU102 (`xczu9eg`) | What it means for radar SW |
| --- | --- | --- | --- |
| Application cores | 2× Cortex-A72 (~1.3–1.4 GHz), 3-wide **out-of-order** | 4× Cortex-A53 (1.2 GHz, 1.33 GHz max), 2-wide **in-order** | ~2–3× lower single-thread IPC on branchy/FP code; much more sensitive to cache misses |
| Real-time cores | 2× Cortex-R5F | 2× Cortex-R5F (500 MHz, 128 KB TCM each) | Unused today; ideal hard-RT home for PL slot feeding & RF safety |
| L1 / L2 cache | 48 KB I / 32 KB D per core; 1 MB shared L2 | 32 KB I / 32 KB D per core; 1 MB shared L2 | All 4 A53s share **one** 1 MB L2 — bulk UI reads can evict tracker state |
| Cores used today | 1× A72 (bare-metal) | 1× A53 (`psu_cortexa53_0`, bare-metal) | 5 of 6 ZCU102 PS cores are idle |
| PL → DDR ports | Versal NoC (DDR4) | `HP0` (`corner_turn`), `HP1` (`doppler`), `HP2` (`cfar`) — **non-coherent** | A53 must flush/invalidate caches by hand every CPI |
| DDR4 bandwidth | High (NoC) | ~11–13 GB/s practical (64-bit DDR4-2133) | `corner_turn` uses **3.37 GB/s** peak CPI average (~25–30%); plenty of room |
| Simulator & self-check | On same A72 | **Moved off** to VCK190 (`DBG_EVERY = 0`) | Huge CPU relief; ZCU102 runs only real radar code |

---

## The real-time budget (why 11 ms is the cliff)

Every radar **look** is 3 CPIs at three PRFs (`common/radar_params.toml`):

```
|<---------------------------- 1 look = 9.58 ms (104.4 Hz) ---------------------------->|
|    CPI 0 (17.25 kHz)    |   CPI 1 (20 kHz)   |  CPI 2 (24 kHz)  |
|        3.71 ms          |       3.20 ms      |     2.67 ms      |
+-------------------------+--------------------+------------------+
                                                   ^
                                                   |-- Shortest CPI: 2.67 ms
                                                   |-- PL STAP takes 2.40-2.54 ms

PL mailbox depth = 4 slots (PG_NSLOT = DP_NSLOT = SP_NSLOT = CF_NSLOT = 4)
  => Elastic buffer between PS and PL = ~11 to 12 ms total.

If A53 Core 0 stalls for > ~11 ms (for ANY reason: UART, ARP, burst of detections,
clutter plan, Ethernet back-pressure), pulse_gen runs dry -> LATE pulse!
```

That ~11 ms elastic buffer is the single number that governs software architecture. Everything
comfortable stays far below it; everything marginal eats into it.

---

## What is comfortable vs. what is marginal

### Comfortable (large margin on A53)
- **Detection unpacking, monopulse, unfolding, Kalman tracker** (`plots_from_dets`, `uf_unfold`,
  `tk_step`, `tk_lock_update` in `device/hil/zcu102/ps/main.cpp`): Bounded by `CF_MAXDET = 256`,
  `PL_MAX = 64`, `TK_MAX = 32`. In nominal scenes (tens of detections, <10 tracks) this takes well
  under 1 ms per look.
- **Control-plane & avionics messages** (`AV_INS`, `AV_DWELL`, `AV_TRACK`, PL CSR writes): Small
  packets (<150 B) and a handful of AXI-Lite writes per CPI.
- **DDR4 memory bandwidth:** `corner_turn` (3.37 GB/s) + `cfar` (~110 MB/s) + A53 traffic sits
  well under ZCU102's ~11–13 GB/s DDR4 ceiling.

### Marginal (tight today, or breaks as features are added)

| Hotspot | Where in code | Why it hurts an in-order A53 | Fix |
| --- | --- | --- | --- |
| **1. UI dB-map scan & cache invalidation** | `main.cpp:608,659,661`, `common/radar_tx.h:263–299` | Every CPI, A53 invalidates `g_db[slot]` (**288 KB**, or **864 KB/look**) and `rp_rti_add()` walks every byte in scalar C; CPI 2 walks another 288 KB in `rp_map_decimate()`. This is the biggest per-look CPU consumer and exists **only for the display** (`RP_RTI`, `RP_RDMAP`). | Decimate RTI/map in PL (`cfar` already streams `g_db`), or NEON-vectorize (`vmaxq_u8`), or decimate/send `RP_RDMAP` at 20–30 Hz instead of 104 Hz. |
| **2. Wasted trig work in `cl_setup()`** | `main.cpp:247`, `common/clutter.h:105–122` | Every airborne CPI, `write_centre()` calls `cl_setup()`, which computes `sin`/`cos` for ~400–600 bearing cells (**~1,600 `double` trig calls**). **`cl_centre_plan()` never reads those arrays** — they are only for the simulator's `cl_emu_plan()`. | Add a lightweight `cl_centre_setup()` that skips the bearing-cell table. Instant win on the critical path before `pg_write_slot()`. |
| **3. Single-core head-of-line blocking** | `main.cpp:588–762`, `net_radar.c:163–177` | PL slot feeding, clutter planning, tracking, and ~60 UDP datagrams (~45 Mb/s, mostly 48 fragments of `RP_RDMAP`) share **one** sequential loop. `send_on()` can spin up to 500 `net_radar_poll()` iterations if TX descriptors/pbufs back up. A worst-case 256-detection CPI + airborne clutter plan + network hiccup can eat most of the 11 ms slack. | Separate hard-RT radar control from soft-RT telemetry across cores (below). |
| **4. Zero headroom for product features** | `mk_app.py` (single bare-metal core) | No room on Core 0 for BIT/health, flight-data recording, PTP time sync, auth/encryption, multi-target MHT/IMM tracking, or waveform management without risking `LATE` pulses. | Move to multi-core Linux + isolated RT core(s). |
| **5. Non-coherent `HP0..HP2` under Linux** | `build_zcu102_radar.tcl:162–170` | Explicit `Xil_DCacheInvalidateRange` works in bare-metal, but under Linux manual cache maintenance on 864 KB/look adds syscall/DMA-sync overhead and bugs. | Move `cfar` + `doppler` to `HPC0`/`HPC1` (CCI-400 coherent); keep `corner_turn` on `HP0` (CPU never touches the 8 MB cube). |

---

## The picture: how to partition the cores with Linux

If Linux is in the long-term plan (for networking, PTP, SSH, logging, storage, secure updates, and
customer avionics middleware), the key rule is:

> **Never let Linux housekeeping, storage, or UI telemetry share a core—or a critical path—with
> the 2.67 ms PL slot feeder.**

Zynq UltraScale+ gives two clean ways to do this. Treat them as **Stage 1 (fast to ship)** and
**Stage 2 (fielded production)**.

### Stage 1 (Interim / Fastest Path): Single-OS `PREEMPT_RT` Linux on 4× A53

One C++ codebase, one Bazel/Linux toolchain, no cross-core firmware split yet.

```
+-------------------------------------------------------------------------+
|                    Zynq UltraScale+ PS (4x Cortex-A53)                  |
|                        Linux with PREEMPT_RT                            |
+--------------------+--------------------+---------------+---------------+
|      A53 Core 0    |     A53 Core 1     |  A53 Core 2   |  A53 Core 3   |
|  Linux General     |  Telemetry & UI    |  isolcpus     |  isolcpus     |
|  (Housekeeping)    |  (Soft RT)         |  SCHED_FIFO   |  (Headroom)   |
+--------------------+--------------------+---------------+---------------+
| • Kernel & IRQs    | • rp_rti_add /     | • PL slot     | • Async       |
| • GEM3 softirqs    |   rp_map_decimate  |   refill      |   cl_centre   |
| • PTP / NTP / SSH  |   (NEON, 20-30 Hz) | • plots /     |   planning    |
| • Config & updates | • UDP TX to UI     |   monopulse / | • Future:     |
| • Flight recorder  |   (allowed to drop |   unfold /    |   MHT / IMM / |
|   (eMMC / NVMe)    |   frames under     |   tracker     |   waveform    |
|                    |   congestion)      | • AV_INS /    |   manager /   |
|                    |                    |   AV_DWELL /  |   online BIT  |
|                    |                    |   AV_TRACK    |               |
+--------------------+--------------------+---------------+---------------+
         \                    |                   ^
          \___________________v___________________/
                     Shared 1 MB L2 Cache  <-- watch UI dB-map thrashing!
```

*Boot args:* `isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0,1`.

### Stage 2 (Production Target): AMP — Linux on 4× A53 + Hard-RT on Cortex-R5F

Move the hard real-time PL/RF boundary off the APU completely onto **Cortex-R5F** running out of
private, zero-wait-state **128 KB TCM**.

```
+------------------------------------------------------------------+   +-------------------------+
|             APU: 4x Cortex-A53 (Linux SMP + RT)                  |   |  RPU: 2x Cortex-R5F     |
+------------------+-------------------+-------------+-------------+   |  (Bare-metal/FreeRTOS)  |
|   A53 Core 0-1   |    A53 Core 2     | A53 Core 3  |             |   +-------------------------+
|  Linux General   |  Radar Data Proc  |  Headroom   |             |   | R5F-0 (or Lockstep):    |
|  • Networking    |  (isolcpus, FIFO) | • Advanced  |  OpenAMP /  |   | • PL slot feeder        |
|  • UI Telemetry  |  • cl_centre_plan |   tracking  |  Shared DDR |   |   (pg/mf/dp/sp/cf)      |
|  • Recording     |  • Monopulse      | • Waveform  |<----------->|   | • PL cfar IRQ + cf_ack  |
|  • SSH / Updates |  • Unfold/Tracker |   scheduler |  (104/313Hz)|   | • AV_DWELL / AV_TRACK   |
|  • Health / BIT  |  • Track aiming   | • ECCM/BIT  |             |   | • RF / AESA T/R safety  |
+------------------+-------------------+-------------+-------------+   | • Hardware watchdog     |
                                                                       +-------------------------+
                                                                         Runs in 128 KB TCM:
                                                                         zero L2 cache contention,
                                                                         survives Linux hiccups!
```

### Why the R5F split is so clean (and why L2 cache matters)
- **Private TCM vs. shared 1 MB L2:** All four A53 cores share a single **1 MB L2 cache**. Even
  with `isolcpus`, if Linux on Core 1 reads 288 KB of `g_db` every 3 ms, it continuously evicts
  Core 2's cache lines. R5F has its own 128 KB TCM and never competes with Linux for L2.
- **Fault isolation:** In Stage 2, a Linux userspace crash, heavy flight-data flush to eMMC, or
  Ethernet flood cannot stall `pulse_gen` or trip RF/AESA timing safety.
- **Memory port split:**
  - `corner_turn` → **`HP0`** (non-coherent, 8 MB cube, CPU never reads it).
  - `doppler` (`g_dp_table`) + `cfar` (`g_status`, `g_recs`, `g_db`) → **`HPC0` / `HPC1`**
    (CCI-400 hardware cache-coherent with A53, eliminating per-CPI cache invalidation calls).

---

## Steps

### 1. Immediate bare-metal cleanups (1–2 days, no OS change)
- Split `cl_setup()` in `common/clutter.h` so `cl_centre_plan()` skips the ~1,600 unused bearing
  `sin`/`cos` calls.
- Measure worst-case A53 per-stage timing (`plan`, `rti`, `map`, `track`, `net`) under a synthetic
  high-detection (256-det) airborne STAP stress scene and log `max` alongside average.
- Make `RP_RDMAP` transmission rate configurable (e.g., every Nth look = 25–30 Hz) while keeping
  `AV_TRACK` and `RP_TRACKS` at full 104 Hz.

### 2. PL prep for Linux (small RTL/BD changes)
- Wire a PL-to-PS interrupt from `cfar` (`CPIS_DONE` / status write complete) into `zynq_ultra_ps_e_0`.
- Switch `m_axi_dp` and `m_axi_cf` in `device/hil/zcu102/build_zcu102_radar.tcl` from `HP1`/`HP2`
  to `HPC0`/`HPC1` (keep `m_axi_ct` on `HP0`).
- Optional (high payoff): add a tiny RTI + 6:1 dB-map decimator in `cfar` so PS only ever reads
  ~48 KB/look instead of 864 KB/look.

### 3. Bring up Stage 1 (`PREEMPT_RT` Linux on 4× A53)
- Boot PetaLinux / Yocto with `PREEMPT_RT` and `isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3`.
- Port the radar loop (`main.cpp`) into a Linux `SCHED_FIFO` process pinned to Core 2 using
  UIO/VFIO (or a thin platform driver) for CSRs and DMA buffers, and move `send_radar_look()` onto
  Core 1 via a lock-free ring buffer.
- Soak overnight under heavy synthetic Linux load (`stress-ng` on Cores 0–1 + continuous disk write
  + Ethernet traffic) and verify `pg_late() == 0` and `sync_errors == 0`.

### 4. Graduate to Stage 2 (AMP with R5F-0) when productizing
- Move the PL slot feeder, `cfar` interrupt handler, hardware watchdog, and AESA/RF control onto
  R5F-0 (FreeRTOS or bare-metal in TCM), communicating with the A53 tracker over OpenAMP (`rpmsg`
  + shared DDR rings).

---

## What is proven, and what isn't

| Item | Status | Evidence |
| --- | --- | --- |
| 1× bare-metal A53 keeps up in nominal terrestrial + airborne STAP seeker scenes | **Proven** | Overnight soak: 510.5M chirps, 2.65M looks, `104.42 fps`, `0` drops, `0` sync errors, seeker intercept `0.37 m RMS` (`HIL_SPLIT_PLAN.md`) |
| 7-kernel radar PL fits ZU9EG at 250 MHz with margin | **Proven** | `WNS = +0.380 ns`, 43.6% LUT, 40.8% DSP, 26.4% BRAM (`HIL_SPLIT_PLAN.md`) |
| ZCU102 DDR4 handles `corner_turn` + `cfar` + A53 concurrently | **Proven** | Same overnight soak (`3.37 GB/s` peak CPI average vs ~11–13 GB/s practical) |
| Worst-case 256-detection burst + airborne `cl_centre_plan` + network back-pressure on 1× A53 | **Not measured** | Only nominal scenes soaked so far; need a stress test logging `max` per-stage µs |
| `HPC0`/`HPC1` coherency throughput & Linux `PREEMPT_RT` worst-case jitter on ZCU102 | **Not measured** | Needs Stage 1 bring-up + `cyclictest` / overnight soak under `stress-ng` |
| Whether `RP_RDMAP` decimation should live in PL vs NEON on A53 Core 1 | **Open** | Depends on whether UI map stays at 104 Hz or drops to 25–30 Hz |

---

## Decisions for you

1. **Do we need `RP_RDMAP` at 104 Hz in the product, or is 20–30 Hz enough?** Dropping the UI map
   to ~25 Hz (or decimating it in PL) immediately eliminates the biggest memory/cache bottleneck on
   A53.
2. **Linux timeline:** Do you want to jump straight to **Stage 1 (`PREEMPT_RT` on 4× A53)** as the
   next software milestone, or stay bare-metal until the real RF front-end / AESA panel interface
   settles?
3. **Safety / certification boundary:** If RF/T-R safety interlocks or customer flight-safety
   requirements apply, plan for **Stage 2 (R5F lockstep)** early so the PL/AESA register interface
   is designed for R5F ownership from the start.
