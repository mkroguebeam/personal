# Seeker radar: splitting the product from the simulated world and aircraft

Proposal, 2026-12-14. Splits today's single-VCK190 radar demo into two chips — the **seeker radar
product** and a **world + customer-aircraft simulator** — specifying the simulator board, the
physical ADC/DAC sample link, the 1–2 register product/sim switch, the Aircraft ↔ Seeker protocol,
and the two-port display collector.

## In one minute

- **Two boards, not three (intuition confirmed).** Putting the simulated customer aircraft on its
  own third FPGA board is overkill: the guidance and airframe dynamics (`common/dock.h`) take
  ~20 µs per 9.58 ms look (<0.2% of one CPU core) and must share ownship pose with `scene_gen` on
  every 2.7–3.7 ms CPI. Keep **World (scene generation)** and **Aircraft (customer payload)** as
  two strictly separated software modules on **one simulator chip**, talking to the product chip
  over the exact real Aircraft ↔ Seeker wire protocol. When the customer later brings their own
  flight computer, we flip one mode flag on the simulator and plug their box in — zero changes to
  the product chip.
- **Recommended simulator board: AMD `ZCU102` (`XCZU9EG-2FFVB1156E`, ~$3.2k).** `scene_gen` needs
  148 BRAM36 (which rules out Kria KR260/KV260, ZUBoard 1CG, and Arty Z7) and ≥16 Gb/s of high-speed
  transceivers (which rules out ZCU104). ZCU102 has **912 BRAM36 (18% used)**, **4× SFP+ cages**
  that plug straight into our VCK190's QSFP28 cage with a single **$60 passive QSFP+ to 4× SFP+
  DAC breakout cable**, and uses the **exact same `ZU9EG` silicon** selected as our baseline product
  FPGA (`radar-processor-part-selection.md`).
- **Physical sample link: 4-lane Aurora 64B/66B @ 10.3125 Gb/s/lane (40.0 Gb/s net).** Our four
  125 MS/s `cint16` receive quadrants need **16.0 Gb/s peak (14.16 Gb/s avg)** and transmit needs
  **4.0 Gb/s peak (0.39 Gb/s avg)**. Four lanes at 10.3125 Gb/s give **40.0 Gb/s** — literally 1:1
  with our PL's 128-bit × 312.5 MHz stream — carrying TX pulses + in-band dwell/beam metadata one
  way and the four synthesized quadrants back, with ~1 µs round-trip wire latency.
- **One register write switches Product between real RF and simulator** (two if loading real panel
  calibration weights). A small `fe_mux` PL block sits between `pulse_gen`/`combiner` and the
  front end: `FE_MUX.CTRL.SIM_MODE = 0` routes to the real ADC/DAC (JESD204B or RFDC) and real
  `daisy_master` panel; `SIM_MODE = 1` routes to the Aurora Sim Link. Same bitstream, same firmware.
- **Clean Customer Aircraft ↔ Seeker protocol.** Four versioned, CRC-32C-protected binary messages
  over dedicated Ethernet (or RS-422/CAN-FD): Aircraft → Seeker sends `AC_NAV_STATE` (INS velocity,
  attitude, rates, accel, AGL altitude @ 100–200 Hz) and `AC_SEEKER_CMD` (mode, search volume,
  RF-inhibit interlock, cue/lock); Seeker → Aircraft returns `SK_STATUS` and `SK_TRACK_REPORT`
  (locked + confirmed tracks with inertial LOS rates and timestamps @ 104.4 Hz). No raw I/Q, clutter
  tables, or PL registers cross the customer boundary.
- **Display stays intact via a small GbE switch and a two-port collector.** Product sends radar
  telemetry (`LOOK`, `DETS`, `PLOTS`, `TRACKS`, `RTI`, `RDMAP`, `BEAM`, `SETTINGS`, `STATS`) to UDP
  `:5005`; Sim sends world truth and scoring (`SCENE`, `TRUTH`, world pose, `rp_seeker`) to UDP
  `:5006`. `host/radar_display.py` joins both halves by `look` number into the existing `Frame`
  object (**zero changes to `host/web/`**) and splits viewer commands to the right board.

## Today

Today's VCK190 (`radar-processor/device/system.cfg`, `device/ps/main.cpp`) puts the product radar,
the simulated environment, and the customer aircraft's guidance law on **one VC1902 chip**:

| Piece today | Where it runs | Belongs to | Why it must move / change |
| --- | --- | --- | --- |
| `pulse_gen` | PL (1.9k LUT, 1 BRAM, 2 DSP) | **Product** | Stays; adds beam index `(az, el)` to dwell slot so PL owns panel/sim beam timing |
| `scene_gen` | PL (20.6k LUT, 148 BRAM, 280 DSP) | **World Sim** | Moves off product; frees 148 BRAM & 280 DSP on product FPGA |
| `combiner` → `mf` → `corner_turn` → `doppler` → `stap` → `cfar` | PL (127.7k LUT, 238 BRAM, 925 DSP) | **Product** | Stays unchanged; fed via `fe_mux` |
| `plots`, `monopulse`, `unfold`, `tracker`, `tk_lock_*`, `beam`, `cl_centre_plan` | PS (`device/ps/main.cpp`) | **Product** | Stays, but decoupled from `scenario.h` (takes ownship INS from Aircraft protocol) |
| `scn_next_cpi_rx`, `cl_emu_plan`, `sg_write_slot`, `TRUTH` | PS (`device/ps/main.cpp`) | **World Sim** | Moves to Sim board (`sim/world/`) |
| `dock_guide`, `scn_live` kinematics, `dock_score`, `dock_report` | PS (`common/dock.h`) | **Aircraft Sim** (scoring in World Sim) | Moves to Sim board (`sim/aircraft/` + `sim/world/scoring.h`) |
| `chk_start` / `chk_step` self-check | PS (`device/ps/main.cpp`) | **Product** | Currently recomputes `scene_pulse()` from `in.quad`; replaced by BIT pulse in `fe_mux` |
| Telemetry & control | GEM0 direct cable (`10.0.0.2` ↔ `10.0.0.1:5005`) | **Both** | Needs a GbE switch, unique MAC/IP per board, and two-port join in `radar_display.py` |

Two subtle couplings in `device/ps/main.cpp` today are worth flagging up front:

1. **Clutter centring and STAP (`write_centre`, lines 408–433)** currently read `in.own` and
   `def.plat` from `scenario.h`. In reality, the radar only needs **ownship INS state** (horizontal
   speed, climb rate, AGL altitude, pitch/attitude) from the aircraft, plus its own mount angle and
   receiver noise floor.
2. **Track attitude de-rotation (`common/dock.h`, lines 219–226)** currently mutates `tk.t[i]`
   inside `dock_guide()`! In the split system, **Product** owns `tk.t[]` and de-rotates active
   tracks using the attitude/heading deltas from `AC_NAV_STATE` — the customer aircraft never reaches
   into the radar's internal Kalman filter state.

## Two boards, not three

**Verdict: confirm your intuition — use two boards (Product + World/Aircraft Sim), not three.**

Why a dedicated third board for the simulated aircraft is overkill:

| Factor | 2 boards (Product + World/Aircraft Sim) | 3 boards (Product + World Sim + Aircraft Sim) |
| --- | --- | --- |
| **Aircraft compute load** | `dock_guide()` + 6-DoF kinematics is ~20 µs per 9.58 ms look (<0.2% of one A53/A72 core). Fits effortlessly beside `sim/world/` (or on its own A53 core). | An entire third board running at 0.2% CPU and 0% PL. |
| **Ownship state sync to `scene_gen`** | `sim/world/` reads exact `ownship(t)` for every 2.7 ms CPI with zero network jitter, so ground clutter (`cl_emu_plan`) and target geometry stay deterministic and repeatable. | Requires a *second* real-time link (Aircraft → World) with timestamp alignment and jitter handling, just to feed ownship pose back into `scene_gen`. |
| **Lab bench complexity** | 2 JTAG cables, 2 UARTs, 2 power outlets, 1 sample cable, 1 control cable, 1 GbE switch. Fits cleanly as one bench kind in `benches.toml` (`ci-infra-team-of-50.md`). | +50% cables, power, boot orchestration, JTAG/UART bring-up, and failure modes. |
| **Fidelity of Customer ↔ Seeker test** | **Identical to 3 boards:** `sim/aircraft/` talks to Product over the *real* wire protocol (`AC_NAV_STATE`, `AC_SEEKER_CMD`, `SK_STATUS`, `SK_TRACK_REPORT`) on the physical control port. Product cannot tell whether Aircraft lives on Chip B or on a real flight computer. | Same wire protocol. |

**How this still supports a real 3-box setup later for free:** inside Chip B's firmware,
`sim/aircraft/` and `sim/world/` communicate only through a tiny C struct/queue (`sim_ownship_t`).
When a customer brings their real flight computer (or we run PX4/Simulink on a Linux PC as a 3rd
box), we set `sim_mode = EXTERNAL_AIRCRAFT` on Chip B:

- The customer's flight computer plugs directly into Product's Customer port (speaking the exact same
  protocol) and streams its simulated/recorded pose to Chip B's `sim/world/` over UDP.
- **Zero changes to Chip A (Product).**

## The picture

```
 +--------------------------- BOARD A: PRODUCT (Seeker Radar) ----------------------------+
 |  VCK190 today; custom ZU9EG (or RFSoC ZU43DR) tomorrow                                 |
 |                                                                                        |
 |  PL:  pulse_gen -----> [ fe_mux ] --(SIM_MODE=0: LIVE)--> DAC / JESD204B / RF-DAC      |
 |           |               |   ^   --(SIM_MODE=0: LIVE)<-- ADC / JESD204B / RF-ADC      |
 |      (beam az,el)         |   |                                                        |
 |           v         (SIM_MODE=1: SIM, 1 reg write)                                     |
 |     daisy_master          |   +-----> combiner -> mf -> corner_turn -> doppler         |
 |     (real panel)          |                                      -> stap -> cfar -> DDR|
 |                           v   ^                                                        |
 |                    [ Aurora 64B/66B 4-lane, 10.3125 Gb/s/lane ]                        |
 |                           |   ^                                                        |
 |  PS (A72/A53):  plots, monopulse, unfold, tracker, STT/reacq, beam sched,              |
 |                 cl_centre_plan (from AC_NAV_STATE), track de-rotation, telemetry       |
 |                 GEM0 (10.0.0.2)                      Control port (GEM1 / RS-422 / UDP)|
 +-------------------|--------------------------------------------|-----------------------+
                     |                                            |
        [1 GbE Switch]              QSFP+ <-> 4x SFP+             | Customer <-> Seeker
         |         |                passive DAC cable             | protocol (binary + CRC)
         |         |                (40 Gb/s bidirectional:       |  AC_NAV_STATE  (100-200 Hz)
         |         |                 TX pulse + dwell hdr ->      |  AC_SEEKER_CMD (cmd + 10 Hz)
         |         |                 <- 4x quadrant RX samples)   |  SK_STATUS     (104.4 Hz)
         |         |                      |   ^                   |  SK_TRACK_REPORT (104.4 Hz)
         |         |                      v   |                   |
 +-------|---------|----------------------|---|-------------------|-----------------------+
 |       |   PS (ZCU102 quad A53)         v   |                                           |
 |       |   GEM0 (10.0.0.3)      [ Aurora 64B/66B 4-lane ]                               |
 |       |                                |   ^                                           |
 |       |   +-----------------------+    |   |    +------------------------------------+ |
 |       |   | sim/aircraft/         |    |   |    | sim/world/                         | |
 |       |   | (Customer payload)    |----+---|--->| (Environment & radar reflection)   | |
 |       |   | - 3/6-DoF airframe    | ownship|    | - multi-leg target truth           | |
 |       |   | - PN+pursuit guidance | pose   |    | - beam pattern & monopulse phases  | |
 |       |   | - rail launch, G-lim  |        |    | - clutter model (cl_emu_plan)      | |
 |       |   | - INS nav generator   |        |    | - sg_write_slot() -> PL scene_gen  | |
 |       |   | - aircraft_link ICD   |        |    | - dock_score() -> TRUTH + SEEKER   | |
 |       |   +-----------------------+        |    +-----------------|------------------+ |
 |       |                                    v                      v AXI-Lite           |
 |       |   PL:                   [ TX hdr parser ] ---> [ scene_gen ] ---> RX packer    |
 |       |                                                                                |
 |       +-------------- BOARD B: WORLD + CUSTOMER AIRCRAFT SIM (ZCU102) -----------------+
 |
 v  (10.0.0.1)
 +-------------------------------- HOST PC COLLECTOR -------------------------------------+
 |  host/radar_display.py                                                                 |
 |    UDP :5005 <-- Product (10.0.0.2): LOOK, DETS, PLOTS, TRACKS, RTI, RDMAP, BEAM, ...  |
 |    UDP :5006 <-- Sim     (10.0.0.3): SCENE, TRUTH, world pose, rp_seeker               |
 |    PairedRadar joins by `look` number; routes scan/set -> :5005, scene/restart -> :5006|
 |    HTTP/WS :8080 --> browsers (host/web/ unchanged) & host/sweep.py                    |
 +----------------------------------------------------------------------------------------+
```

## Board selection for scene generation

### What the simulator board actually needs

From the linked VC1902 build (`dataflow.md` section 3, 2026-11-25) plus the inter-board link:

| Block on Sim PL | LUT | BRAM36 | DSP58 (Versal) | Est. DSP48E2 (ZU+, ÷0.9) | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| `scene_gen` (4 quads + moving clutter) | 20.6k | 148 | 280 | ~311 | Verified VC1902 linked (`dataflow.md`); OOC on ZU9EG to verify |
| Aurora 64B/66B (4-lane) + FIFOs + framing | ~10–14k | ~12–16 | 0 | 0 | Estimate; includes TX dwell-header FIFO & width/clock converters |
| AXI-Lite interconnect / housekeeping | ~3k | ~2 | 0 | 0 | PS ↔ `scene_gen` + `sim_link` CSRs |
| **Total Sim PL** | **~34–38k** | **~162–166** | **280** | **~311** | **BRAM36 is the binding resource** |

Other hard requirements for the Sim board:
- **High-speed transceivers:** ≥2 lanes (4 preferred) of ≥10.3125 Gb/s GTH/GTY on board-edge cages
  (SFP+/SFP28/QSFP28) to carry the 16.0 Gb/s peak / 14.16 Gb/s avg four-quadrant RX stream.
- **PS + DDR4 + Ethernet:** Arm Cortex-A53 or A72, ≥512 MB DDR4 (`scene_gen` itself uses **zero**
  DDR), ≥1× 1 GbE RJ45, USB-UART, JTAG.
- **Native Vivado/Vitis 2026.1 board support** so it builds cleanly inside our existing Bazel flow.

### Candidate boards compared

Board parts and connectors below are verified from `/opt/Xilinx/2026.1/data/xhub/boards/.../board.xml`
(and AMD board manuals for SFP+ cages on ZCU102). Prices are rough list/distributor estimates —
confirm current quotes before purchase.

| Board | FPGA (`part_name`) | LUT / BRAM36 / DSP | Sim PL share (LUT / BRAM / DSP) | High-speed I/O | PS / Eth | Rough price | Verdict |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| **AMD `ZCU102`** *(recommended)* | `xczu9eg-ffvb1156-2-e` | 274k / 912 / 2,520 | **14 / 18 / 12%** | **4× SFP+** (4× 12.5G GTH) + **2× FMC HPC** (16 GTH) | 4× A53, 4 GB DDR4, 1× RJ45 GbE, CAN, 2× PMOD | ~$3.2k | **Pick.** Direct QSFP↔4×SFP+ cable to VCK190; same `ZU9EG` silicon as our product board pick |
| **AMD `ZCU106`** | `xczu7ev-ffvc1156-2-e` | 230k / 312 / 1,728 | 16 / 53 / 18% | **2× SFP+** (2× 12.5G GTH) + 2× FMC HPC | 4× A53, 4 GB DDR4, 1× RJ45 GbE, PMOD | ~$3.0k | Runner-up. Nearly same price as ZCU102, half the SFP+ cages, 1/3 the BRAM, unused video codec |
| **2nd AMD `VCK190`** | `xcvc1902-vsva2197-2MP-e-S` | 900k / 967 / 1,968 | 4 / 17 / 14% | QSFP28 (4× 25G GTY, Bank 105) + SFP28 + 2× FMC+ | 2× A72, 8 GB DDR4, **2× RJ45 GbE** (`GEM0`+`GEM1`), CAN | ~$14k | Zero new platform work if already owned; **4× too expensive** to buy purely as a sim board |
| **AMD `ZCU208`** *(Phase 2 analog IF)* | `xczu48dr-fsvg1517-2-e` | 425k / 1,080 / 4,272 | 9 / 15 / 7% | **8× 5G RF-ADC + 8× 9.85G RF-DAC**, 4× SFP28, FMC+ | 4× A53, 4 GB DDR4, 1× RJ45 GbE | ~$14k | Overkill for digital-link HIL; best choice later *only* if we want coax analog-IF loopback into real ADCs |

**Why cheaper boards are ruled out:**
- **Kria `KR260` / `KV260` (`xck26`, ZU5EV):** only **144 BRAM36** — literally smaller than
  `scene_gen`'s 148 BRAM36 (and KR260 only has 1× 10G SFP+ cage, <14.2 Gb/s avg RX).
- **`ZUBoard 1CG` (`ZU1CG`) / `Arty Z7`:** no GTH transceivers and ≤140 BRAM36.
- **`ZCU104` (`xczu7ev`):** enough BRAM (312), but **no SFP+ cages** and only a single FMC **LPC**
  connector (1 GTH lane) — cannot carry the 16 Gb/s RX stream without a custom card.

### Why `ZCU102` is the clear default

1. **Zero custom cables to VCK190:** a single off-the-shelf passive **QSFP+ to 4× SFP+ DAC breakout
   cable** (1 m, ~$60, e.g. 40GBASE-CR4 breakout) connects VCK190 Bank 105 `qsfp1_connector`
   directly to ZCU102's 4× SFP+ cages.
2. **Dual-purpose lab asset:** `radar-processor-part-selection.md` selects **`ZU9EG`** as our
   baseline product FPGA. A ZCU102 on the bench lets us validate linked ZU9EG timing, A53 software
   performance, and ZU+ BSP/lwIP drivers *before* our custom ZU9EG PCB returns — and later lets a
   pair of ZCU102s (or ZCU102 + custom ZU9EG board) run full two-board HIL for CI benches
   (`ci-infra-team-of-50.md`) at ~$3.2k per sim slot instead of ~$14k.
3. **Clean upgrade path to analog IF:** ZCU102's two **FMC HPC** sites (16 GTH lanes + 68 LVDS
   pairs) accept an off-the-shelf FMC DAC/ADC card (e.g., ADI `AD9081-FMCA-EBZ`) if we later want
   analog IF loopback without replacing the sim board.
4. **One watch-out to plan around:** ZCU102 has **one** PS RJ45 Ethernet jack (`GEM3`), whereas
   VCK190 has two (`GEM0` + `GEM1`). For the Customer Aircraft ↔ Seeker link on ZCU102 we have three
   clean options (see protocol section below): (a) a separate UDP port on the same 1 GbE switch for
   bench bring-up (simplest, zero extra hardware), (b) a $30 PMOD RS-422/UART or CAN transceiver
   matching the flight-vehicle bus, or (c) an FMC/PMOD 2nd Ethernet PHY if the customer wants
   dedicated Ethernet.

## Physical sample connection and the 1–2 register switch

### Exact ADC/DAC stream bandwidths

| Direction | Stream boundary | Sample format | Real-time peak (125 MS/s) | Avg @ 24 kHz PRF (worst case) | Avg over 3-PRF look |
| --- | --- | --- | ---: | ---: | ---: |
| **TX** (Product → World) | `pulse_gen.out_r` → `scene_gen.in_r` | 1× `cint16` (32 b), 512 samp/pulse | **4.00 Gb/s** | **0.39 Gb/s** (49 MB/s) | 0.33 Gb/s |
| **TX metadata** (Product → World) | Dwell/pulse header (16 B/pulse) | CPI seq, look, PRF, beam `(az, el)`, short_pulse | negligible | **0.003 Gb/s** (0.38 MB/s) | 0.003 Gb/s |
| **RX** (World → Product) | `scene_gen.out_r` → `combiner.in_r` | 4× `cint16` (128 b), 4,608 samp/pulse | **16.00 Gb/s** | **14.16 Gb/s** (1.77 GB/s) | 11.82 Gb/s (~1.48 GB/s) |

### Phase 1 (default): Digital sample link over GTY/GTH (Aurora 64B/66B)

Connect the Product board and Sim board over **4× 10.3125 Gb/s serial lanes** using AMD's
royalty-free **Aurora 64B/66B** IP (156.25 MHz MGT reference clock, native on both VCK190 and
ZCU102):

- **Exact 1:1 rate match:** `4 × 10.3125 Gb/s × (64/66) = 40.00 Gb/s` raw payload (~39.2 Gb/s net
  after clock compensation). That is **128 bits × 312.5 MHz** — the exact native width and clock of
  our VCK190 PL streams! Average RX load is **36%** of link capacity (41% at 125 MS/s real-time
  peak); average TX load is **1.0%**.
- **On VCK190 ↔ ZCU102:** 1× passive **QSFP+ to 4× SFP+ DAC breakout cable** (~$60, 1 m).
- **On Custom ZU9EG Product Board ↔ ZCU102:** route 4 spare GTH lanes on the custom ZU9EG (it has 16
  GTH; discrete JESD204B converters use 4–8 lanes, leaving 8–12 free) to a board-edge **QSFP+ cage**
  or compact **Samtec FireFly / 4-lane test header** dedicated to factory/HIL simulation!
- **Why Aurora 64B/66B instead of raw JESD204B or 40G Ethernet between boards:**
  - *Versus JESD204B:* JESD204B requires shared external SYSREF distribution, subclass-1 lane delay
    calibration, and separate TX/RX framing IP, and cannot carry arbitrary in-band dwell/beam
    headers cleanly. Aurora gives us a clean AXI4-Stream (`TVALID/TREADY/TLAST`) with ~0.4 µs
    one-way latency (~1 µs round trip, vs 41.7 µs shortest PRI) and zero external clock cables.
  - *Versus 40G Ethernet:* Aurora uses ~1/3 the LUTs, has no MAC/IP/UDP overhead, preserves exact
    pulse boundaries with `TLAST`, and supports deterministic low-jitter streaming.

### Solving cross-board dwell & beam synchronization cleanly

Today on one chip, the A72 writes `pulse_gen` slot `k % 4` and `scene_gen` slot `k % 4` together,
4 CPIs ahead. Across two chips, **Product chooses the beam `(az_idx, el_idx)`, PRF, and
`short_pulse`**, while **Sim must load `scene_gen` slot `k % 4` before CPI `k`'s pulses arrive.**

How we solve this with zero race conditions — and simultaneously build the real panel-steering
interface `dataflow.md` Stage 0 noted was missing:

1. **Extend `pulse_gen`'s dwell slot (`pulse_gen.rdl`) with one 32-bit `BEAM` word:**
   `[7:0] az_idx`, `[15:8] el_idx`, `[17:16] prf`, `[18] short_pulse`, `[19] tx_en`.
   - In **LIVE mode**, `pulse_gen` hands `(az_idx, el_idx)` directly to `daisy_master` at the dwell
     boundary — cycle-exact hardware beam switching!
   - In **SIM mode**, the moment Product's PS writes `SEQ = k + 1` into `pulse_gen` (4 CPIs ≈ 12 ms
     ahead of transmit), `fe_mux` emits a **16-byte `DWELL_PLAN` control frame** (`magic=0xD1`,
     `cpi_seq`, `look_seq`, `pri_cycles`, `BEAM` word) over the Aurora TX channel to Board B.
2. **Board B's PL deposits `DWELL_PLAN` into a small AXI-Lite FIFO** polled by `sim/world/` on
   ZCU102 Core 0. `sim/world/` reads `(cpi_seq, look_seq, prf, az_idx, el_idx, short_pulse)`,
   samples ownship pose from `sim/aircraft/`, runs `scn_next_cpi_rx` + `cl_emu_plan`, and writes
   `scene_gen` slot `cpi_seq % 4` — finishing in ~0.5–1 ms, **~10 ms before** CPI `k`'s first pulse
   arrives on the wire.
3. **Every TX pulse frame on Aurora carries a 16-byte `PULSE_HDR`** (`magic=0xA5`, `cpi_seq`,
   `pulse_idx`, `BEAM`) followed by the 512 `cint16` samples (`TLAST` on sample 511). Board B's PL
   checks `cpi_seq` against `scene_gen`'s current slot (counting any mismatch in a `SYNC_ERR` CSR),
   feeds the 512 samples into `scene_gen.in_r`, and packs `scene_gen.out_r`'s 4,608 × 128-bit
   quadrant samples back over Aurora (`RX_HDR` + 4,608 words, `TLAST` on word 4607).
4. **Real-ADC back-pressure fidelity:** real ADCs cannot be back-pressured. By default
   (`SIM_NFC = 0`), `fe_mux` drops RX samples and increments `RX_OVERFLOW` if `combiner` ever stalls
   — proving on the bench that our real-time PL pipeline keeps up with a non-back-pressured ADC
   (already true at 1.9× real time on VCK190). Setting `SIM_NFC = 1` turns on Aurora flow control for
   unpaced `RADAR_PACE=0` stress runs or single-step debugging.

### Phase 2 (optional later): Analog IF loopback into real ADCs/DAC

When we want to verify the **real physical ADCs, DAC, JESD204B/RFDC clocking, and STC/clipping**
(not just the digital pipeline), the same two-board architecture supports analog IF loopback:

- **Product (`FE_MUX.CTRL.SIM_MODE = 0`):** drives its real DAC (1× TX coax, 200–400 MHz IF on
  ZU9EG or 2–4 GHz IF on RFSoC ZU43DR) and digitizes its 4× real RX ADCs (4× RX coax).
- **Sim board:** either `ZCU208` (using 1 of its 8 RF-ADCs + 4 of its 8 RF-DACs) or `ZCU102` + an
  FMC 4T1R DAC/ADC card, clocked from a shared 10 MHz reference coax so transmit/receive carrier
  phase stays coherent.
- Notice: **the Product bitstream, firmware, `AC_NAV_STATE` protocol, and collector do not change at
  all** between Phase 1 digital sim, Phase 2 analog IF sim, and flight hardware!

### The 1–2 register writes that differentiate LIVE product from SIM

Add one small RTL block, `fe_mux` (`interfaces/registers/fe_mux.rdl`, ~1k LUTs), between
`pulse_gen` / `combiner` and the physical front ends:

```
  pulse_gen.out_r ---> [ fe_mux TX ] --(SIM_MODE=0)--> live_dac_tx   (+ beam -> daisy_master)
                                     --(SIM_MODE=1)--> aurora_sim_tx (TX + DWELL_PLAN + PULSE_HDR)

  live_adc_rx     --(SIM_MODE=0)--> [ fe_mux RX ] ---> combiner.in_r
  aurora_sim_rx   --(SIM_MODE=1)-->
```

| Register | Field | LIVE product | Simulated HIL | Purpose |
| --- | --- | ---: | ---: | --- |
| **`FE_MUX.CTRL`** *(Write 1 — required)* | `SIM_MODE` (`[0]`) | `0` | `1` | Routes TX/RX AXI-Streams and beam metadata between real converters/panel and Aurora Sim Link |
| | `SIM_NFC` (`[1]`) | `0` | `0` (or `1` unpaced) | `0`: non-back-pressured real-ADC semantics; `1`: Aurora flow control |
| | `BIT_INJECT` (`[2]`) | `0` (or `1` on BIT CPI) | `0` (or `1` on BIT CPI) | Injects a deterministic on-chip test echo every Nth CPI for online self-check (works in LIVE too!) |
| **`COMBINER.W[0..3]` + `CTRL.APPLY`** *(Write 2 — optional)* | Cal weights | Factory panel cal | `0x4000 + 0j` (reset default) | Real panel needs quadrant gain/phase cal; simulated quadrants are ideal (reset default is already unity) |

On the PS side, **zero compile-time `#ifdef SIM` branches** are needed in the product firmware:
- If the Sim board's `sim/aircraft/` module binds to the exact same Customer Flight Computer
  IP/port (or serial port) as the real customer aircraft, Product PS runs the **identical ELF binary**
  in LIVE and SIM modes — literally **one register write** (`FE_MUX.CTRL = 1`) at boot (from a DIP
  switch, boot-arg, or engineering command) flips Product into HIL simulation!
- **Online self-check without `scene_gen`:** Today `chk_start()` on the A72 recomputes `scene_pulse`
  every 256th CPI. With `scene_gen` moved off Chip A, `fe_mux`'s `BIT_INJECT` mode can inject a
  built-in synthetic point-target CPI (or a known noise+tone sequence) during a periodic BIT slot,
  giving the **real fielded product** a hardware-verified end-to-end self-check (`combiner` → `mf` →
  `corner_turn` → `doppler` → `stap` → `cfar`) with no dependency on `scene_gen`.

## Organizing the simulator chip (Aircraft vs. World)

Inside the Sim board's firmware (`device/sim_ps/`, sharing pure-math headers from `common/`), enforce
a hard module boundary so **customer aircraft code** and **world/reflection code** never tangle:

```
device/sim_ps/
├── main.cpp                    # Boot, link init, Core 0 (world) + Core 1 (aircraft) dispatch
├── sim_bus.h                   # ONLY interface between aircraft and world: sim_ownship_t, sim_reset_t
├── aircraft/                   # === CUSTOMER PAYLOAD EMULATION (replaceable by real flight computer) ===
│   ├── airframe.h              # 3-DoF / extensible 6-DoF dynamics (speed, heading, climb, pitch/roll, G-limits, rail launch)
│   ├── ins_model.h             # Generates AC_NAV_STATE from true airframe state (+ optional INS noise/bias/latency)
│   ├── guidance.h              # PN + pursuit guidance law (extracted from common/dock.h), mode & lock policy
│   └── aircraft_link.h         # Customer <-> Seeker wire protocol client (UDP / RS-422 / CAN-FD transport)
└── world/                      # === WORLD ENVIRONMENT & RADAR REFLECTION GENERATOR ===
    ├── targets.h               # Multi-leg maneuvering target kinematics (extracted from common/scenario.h)
    ├── environment.h           # Beam pattern (bm_quad_gain), radar equation, ground/weather clutter (cl_emu_plan)
    ├── sg_driver.h             # Polls PL DWELL_PLAN FIFO, builds sc_config[4], writes scene_gen PL slots
    ├── scoring.h               # Engagement scoring (dock_score: CPA, intercept, miss reason, false-alarm check)
    └── sim_telemetry.h         # Sends RP_SCENE, RP_TRUTH, world pose, rp_seeker to collector :5006; takes RP_SCENEDEF
```

Key organization rules:

1. **`aircraft/` never sees `targets.h` or `TRUTH`.** The simulated customer aircraft flies *solely*
   from `SK_TRACK_REPORT` and `SK_STATUS` arriving over the Customer ↔ Seeker protocol — never from
   scenario truth! (Even on rail-launch or ground-speed gating, it uses only its own INS + radar
   tracks.)
2. **`world/` never runs guidance.** It reads ownship's true kinematic pose `(x, y, z, vx, vy, vz,
   heading, pitch, roll, alt)` from `sim_bus.h` (or from an external-aircraft UDP pose feed in 3-box
   mode), computes target geometry + clutter for each `DWELL_PLAN` CPI that Product requests, and
   scores capture/miss against target truth in `scoring.h`.
3. **Host simulator mirrors the exact same split (`host/host_sim.cpp`):** `host_sim` instantiates
   the same three objects (`radar_product`, `sim_aircraft`, `sim_world`) connected via in-process
   copies of the exact same `AC_*`/`SK_*` messages and `DWELL_PLAN` structs. Every CI regression test
   (`//host:score_*`) then tests the **actual split interfaces** on every pull request in seconds,
   without needing hardware.
4. **Core split on ZCU102 (quad Cortex-A53):**
   - **Core 0 (`sim/world/`):** real-time CPI loop polling `DWELL_PLAN` FIFO, computing
     `scn_next_cpi_rx` + `cl_emu_plan`, writing `scene_gen` PL slots (every 2.67–3.71 ms), and
     emitting `:5006` sim telemetry once per look (9.58 ms).
   - **Core 1 (`sim/aircraft/`, or a 104 Hz tick on Core 0 at first):** ingests `SK_TRACK_REPORT`
     from Product, steps `guidance.h` + `airframe.h` (~20 µs), publishes `sim_ownship_t` to
     `sim_bus.h`, and transmits `AC_NAV_STATE` + `AC_SEEKER_CMD` back to Product. Starting single-core
     on Core 0 is simpler to bring up and avoids AMP cache-sync until measured load demands Core 1.

## Customer Aircraft ↔ Seeker Radar protocol

### Transport & framing

- **Primary physical transport:** Dedicated **100/1000BASE-T Ethernet (UDP)** point-to-point between
  Product and Customer Flight Computer (on VCK190: `GEM1`; on custom ZU9EG: dedicated PS GEM or
  PL-MAC; on ZCU102 bench bring-up: separate UDP port `:5010` over the GbE switch, or an FMC/PMOD
  2nd Ethernet/RS-422 port).
- **Optional flight-vehicle serial transport:** **RS-422 UART (≥921.6 kbps, 2 Mbps preferred)** or
  **CAN-FD** carrying the exact same binary payload inside a COBS/SLIP frame — bandwidth is tiny:
  - Aircraft → Seeker: `~80 B × 200 Hz` + `~64 B × 10 Hz` ≈ **17 KB/s (~140 kbps)**.
  - Seeker → Aircraft: `(~56 B + ~1,040 B) × 104.4 Hz` ≈ **114 KB/s (~0.91 Mbps)** (or **~120 kbps**
    when sending only the locked track + top 2 confirmed tracks).
- **Common packet header (16 bytes, little-endian, packed):**

```c
struct __attribute__((packed)) sk_hdr {
    uint32_t magic;        // 0x524B5352 ("RSKR": RogueBeam Seeker)
    uint16_t version;      // 0x0100 (major 1, minor 0; receiver refuses major mismatch)
    uint16_t type;         // AC_NAV_STATE=1, AC_SEEKER_CMD=2, SK_STATUS=16, SK_TRACK_REPORT=17
    uint32_t seq;          // monotonic per-direction sequence number (detects drops/reorders)
    uint32_t time_us;      // sender monotonic microseconds (wraps ~71 min; 64-bit option if needed)
    uint16_t pay_len;      // payload bytes following this header
    uint16_t flags;        // reserved / ack bits
};
// Followed by payload[pay_len] and trailing uint32_t crc32c (Castagnoli) over header + payload.
```

### Messages: Aircraft → Seeker

#### 1. `AC_NAV_STATE` (type `1`, 64 bytes, 100–200 Hz)
Everything the seeker needs for **clutter centring (`cl_centre_plan`)**, **STAP nadir splitting
(`ALT_ROW`)**, **airborne stationary-target rejection (`lock_vmin`)**, **tracker maneuver noise
(`tk.p.accel`)**, and **inertial LOS de-rotation (`-dpsi`, `-dpitch`)**:

| Field | Type | Units / Frame | How Product uses it |
| --- | --- | --- | --- |
| `nav_time_us` | `uint64` | µs (aircraft clock) | Interpolates attitude/velocity to each CPI's midpoint |
| `valid_flags` | `uint32` | bitmask | `0`: vel valid, `1`: attitude valid, `2`: AGL valid, `3`: accel valid, `4`: airborne (weight-off-wheels) |
| `vn_mps, ve_mps, vd_mps` | `float[3]` | m/s, NED | Horizontal speed `sqrt(vn²+ve²)` and climb `-vd` → `cl_centre_plan`, `tk_lock_update` |
| `yaw_deg, pitch_deg, roll_deg` | `float[3]` | deg, NED → body (3-2-1 Euler) | Exact body-frame rotation for track de-rotation and strapdown panel pitch |
| `p_dps, q_dps, r_dps` | `float[3]` | deg/s, body rates | Instantaneous turn/pitch rate for low-latency de-rotation between nav packets |
| `ax_mps2, ay_mps2, az_mps2` | `float[3]` | m/s², body accel | `|a|` added to `tk.p.accel` process noise during hard maneuvers / rail boost |
| `alt_agl_m` | `float` | m above ground | `cl_centre_plan` grazing angle, `STAP ALT_ROW` nadir split, nadir-echo lock rejection |

*(Optional `AC_WORLD_POSE` debug extension is NOT sent to Product — world `(x, y, z)` goes only from
`sim/aircraft/` to `sim/world/` and collector `:5006`. A real radar does not need absolute Earth
position to track and guide.)*

#### 2. `AC_SEEKER_CMD` (type `2`, 48 bytes, on change + 10 Hz heartbeat)
Customer mission control and safety interlocks:

| Field | Type | Meaning |
| --- | --- | --- |
| `cmd_id` | `uint32` | Echoed in `SK_STATUS.last_cmd_id` for command acknowledgement |
| `mode` | `uint8` | `0=STANDBY`, `1=SEARCH`, `2=CUED_ACQ`, `3=STT_AUTO`, `4=STT_TRACK_ID`, `5=BIT` |
| `rf_tx_enable` | `uint8` | **Safety interlock:** `0` forces `pulse_gen` silent (RF inhibit on ground/deck); `1` allows TX |
| `clutter_proc` | `uint8` | `0=FIXED`, `1=CENTRE`, `2=STAP` (default `2`) |
| `short_pulse_mode` | `uint8` | `0=OFF`, `1=AUTO` (650 m/750 m hysteresis), `2=FORCE_SHORT` |
| `az_center_deg, az_sector_deg` | `int16[2]` | Search volume in panel frame (replaces `scene_scan()` reading `def.plat`) |
| `el_center_deg, el_sector_deg` | `int16[2]` | Search elevation volume in panel frame |
| `lock_track_id` | `uint16` | Explicit track ID when `mode=STT_TRACK_ID`; `0` = seeker picks best qualifying track |
| `cmd_flags` | `uint16` | Bit `0`: `RESET_TRACKS` (clear tracker & lock — used on scene restart!), Bit `1`: `BREAK_LOCK` |
| `lock_vmin_mps, lock_rmax_m` | `float[2]` | Airborne lock discrimination guards (from `scn_dock` today) |
| `cue_r_m, cue_az_deg, cue_el_deg, cue_v_mps` | `float[4]` | Optional external target cue when `mode=CUED_ACQ` (0 = unused) |

### Messages: Seeker → Aircraft

#### 3. `SK_STATUS` (type `16`, 44 bytes, every look = 104.4 Hz)

| Field | Type | Meaning |
| --- | --- | --- |
| `look` | `uint32` | Seeker look counter (also matches display telemetry `look`) |
| `meas_time_us` | `uint64` | Timestamp of the look's midpoint (in seeker clock; plus `echo_nav_time_us` for latency calibration) |
| `echo_nav_time_us` | `uint32` | Low 32 bits of last `AC_NAV_STATE.nav_time_us` applied to this look |
| `last_cmd_id` | `uint32` | Last `AC_SEEKER_CMD.cmd_id` accepted |
| `mode` | `uint8` | Active seeker state: `STANDBY`, `SEARCH`, `STT_LOCKED`, `STT_REACQ`, `BIT`, `FAULT` |
| `flags` | `uint8` | Bit `0`: `RF_TX_ACTIVE`, Bit `1`: `SHORT_PULSE_ACTIVE`, Bit `2`: `LOCK_FRESH` (hit this look), Bit `3`: `NAV_STALE` (>50 ms without `AC_NAV_STATE`) |
| `locked_track_id` | `uint16` | Currently locked track ID (`0` = unlocked) |
| `beam_az_deg, beam_el_deg` | `float[2]` | Current beam pointing in panel frame |
| `fault_bits` | `uint32` | Hardware/BIT health: `sync_err`, `late_pulse`, `rx_overflow`, `adc_clip`, `bit_fail`, `panel_fault` |
| `n_tracks, n_confirmed` | `uint16[2]` | Active and confirmed track counts |

#### 4. `SK_TRACK_REPORT` (type `17`, 16-byte header + `N × 60` bytes, every look = 104.4 Hz)
Carries the locked track (always index 0 if locked) plus up to `N ≤ 16` confirmed tracks. Each
60-byte entry mirrors `rp_track` (`interfaces/telemetry/radar_proto.h`) so conversion is trivial:

- `id` (`u16`), `status` (`u8`: `1=TENTATIVE`, `2=CONFIRMED`, `3=LOCKED`), `flags` (`u8`: monopulse
  az/el valid, short-pulse measurement).
- `range_m`, `vel_mps` (radial, negative = closing), `snr_db`, `sigma_r`, `sigma_v`.
- `az_deg`, `el_deg` (body/panel frame), **`az_rate_dps`, `el_rate_dps` (inertial LOS rates,
  already de-rotated by Product using `AC_NAV_STATE`!)**, `sigma_az`, `sigma_el`.
- `age`, `misses`, `looks_since_hit`.

### Closed-loop timing, safety, and product boundary

- **End-to-end closed-loop latency:** ~5–7 ms radar pipeline (measured on VCK190) + <0.5 ms link +
  ~0.02 ms guidance + up to 1 look (9.58 ms) before the next CPI uses the updated pose = **~15–17 ms
  (~1.6 looks)** — comfortably fast for airframe guidance loops (typically 5–10 Hz bandwidth).
- **Stale-NAV behavior:** if `AC_NAV_STATE` stops arriving for >50 ms, Product sets `NAV_STALE` in
  `SK_STATUS`, freezes clutter centring at the last valid velocity (or falls back to fixed notch
  after 200 ms), and never crashes or stalls the PL.
- **RF safety:** Product boots in `STANDBY` (`rf_tx_enable = 0`) until commanded to radiate (or a
  bench auto-start flag is set on the Sim board's `sim/aircraft/` at boot).
- **Sealed boundary:** Matching `phased-array-delivery-plan.md`, the Customer protocol exposes only
  calibrated tracks, seeker status, and high-level mode commands — never raw I/Q, PL registers,
  calibration weights, or STAP internals.

## Display, switch, and two-port collector

### Network wiring

Add one small **5- or 8-port unmanaged Gigabit Ethernet switch** ($25–$50 on a desk bench; or a
bench VLAN on the managed lab switch from `ci-infra-team-of-50.md`) so the host PC reaches both
boards over its single lab NIC:

| Node | IP (`10.0.0.0/24`) | MAC | UDP telemetry port | Notes |
| --- | --- | --- | --- | --- |
| **Host PC (`radar_display.py`)** | `10.0.0.1` | host NIC | Listens on `:5005` (Product) & `:5006` (Sim) | Sends radar cmds from `:5005`, sim cmds from `:5006` |
| **Board A — Product (VCK190 / ZU9EG)** | `10.0.0.2` | `00:0a:35:00:01:02` | Sends to `10.0.0.1:5005` | `NET_BOARD_IP` & MAC configurable per build/board (fixes `NOTES.md` one-board limit!) |
| **Board B — Sim (ZCU102)** | `10.0.0.3` | `00:0a:35:00:01:03` | Sends to `10.0.0.1:5006` | Same lwIP bare-metal UDP pattern as `device/ps/net.c` |

Total switch bandwidth: ~45–58 Mb/s (Product) + <1 Mb/s (Sim truth + Aircraft protocol) = **<6% of
1 GbE**. Keep `XEMACPS_NWCFG_BCASTDI_MASK` (drop broadcasts after ARP) and the 1 Hz unicast ARP
keepalive from `device/ps/net.c` on both boards so `hw_server` TCF broadcasts never disturb lwIP.

### Telemetry split across `interfaces/telemetry/radar_proto.h`

Every existing `rp_type` message stays **wire-compatible** (`RP_MAGIC = "RDR3"`), split cleanly by
which board owns the truth:

| `rp_type` | Sent by | Port | Notes |
| --- | --- | ---: | --- |
| `RP_LOOK`, `RP_DETS`, `RP_DETANG`, `RP_PLOTS`, `RP_TRACKS`, `RP_RTI`, `RP_RDMAP`, `RP_BEAM`, `RP_SETTINGS`, `RP_STATS` | **Product (Board A)** | `:5005` | 100% real product telemetry; `RP_STATS` ends the radar half of `look` |
| `RP_OWNSHIP` (radar view) | **Product (Board A)** | `:5005` | Carries `vx/vy/vz`, `heading`, `alt_m`, `mount_az`, `proc`, `notch`, and `own_v[RP_OWN_NROW]` expected clutter curve (world `x, y, z = 0` on Product) |
| `RP_SCENE`, `RP_TRUTH` | **Sim (Board B)** | `:5006` | Scene name, upload ID, target names, and exact ground truth at the map CPI of `look` |
| `RP_SIM_STATE` *(new, type `16`, ~96 B)* | **Sim (Board B)** | `:5006` | World pose `(x_m, y_m, z_m)` + `rp_seeker` engagement score (`end_reason`, `cpa_m`, `r_lock_m`, `track_rms_m`) + sim `look` end marker |

### Two-port collector (`host/radar_display.py`)

Minimal, backwards-compatible changes to `host/radar_display.py`:

1. **Two UDP sockets:** `--port 5005` (existing default, Product telemetry) and `--sim-port 5006`
   (optional, default `5006`, Sim telemetry). Existing single-board VCK190 or `host_sim` runs that
   send everything to `:5005` keep working identically with zero flags!
2. **Pairing Product + Sim:** `--pair 10.0.0.2=10.0.0.3` (or auto-pair when exactly one radar on
   `:5005` and one sim on `:5006` are live). Both halves stamp the **exact same `look` number**
   (because Product's `DWELL_PLAN` gives `look_seq` to Sim!).
3. **Look-aligned frame joiner (`PairedRadar`):**
   - Keeps a tiny 4-look staging buffer keyed by `look`.
   - When Product's `RP_STATS(look)` arrives: if Sim's `RP_SIM_STATE(look)` is already staged, merge
     (`scene`, `target_names`, `truth`, world `x/y/z`, `rp_seeker`) and publish immediately; else
     wait up to **10 ms** (one look) for Sim's tiny datagrams (~500 B), then publish with or without
     Sim so a disconnected or rebooting Sim board never stalls the live radar display!
   - When Product runs alone on a **real antenna / flight test** (no Sim paired), `PairedRadar`
     publishes Product frames straight away with `scene = None`, `truth = []` — the browser's Scene
     drawer hides/disables automatically while 3D view, R-D map, waterfall, and tracks render
     unchanged.
4. **Command routing:**
   - Viewer `scan`, `set`, `defaults` → sent from `:5005` to **Product (`10.0.0.2`)**.
   - Viewer `scene`, `scene_def` (`RP_SCENEDEF`), `restart`, `hold` → sent from `:5006` to **Sim
     (`10.0.0.3`)**. When Sim loads a new scene or restarts, `sim/aircraft/` sends `AC_SEEKER_CMD`
     with `RESET_TRACKS` and the scene's elevation scan volume to Product over the Customer protocol!
5. **`host/web/` and `host/sweep.py`:** **zero changes required** to the browser UI, 3D view, video
   renderer, or `sweep.py` (which talks to the collector's WebSocket API).

## Steps

Each step stands alone and has a short test. Steps 1 and 2 need no second board and run in CI.

### 1. Decouple Product, Aircraft, and World in software (`common/` and `host_sim`)

- Extract `common/aircraft_proto.h` (`AC_NAV_STATE`, `AC_SEEKER_CMD`, `SK_STATUS`, `SK_TRACK_REPORT`
  + CRC-32C) and `common/dwell_plan.h`.
- Remove all `#include "scenario.h"` and `dock.h` references from Product logic:
  - `cl_centre_plan()` takes an ownship-nav struct (`speed, climb, alt, pitch, mount_az`) instead of
    `scn_platform`.
  - Move track attitude de-rotation out of `dock_guide()` into `tk_derotate()` in `common/tracker.h`
    driven by `AC_NAV_STATE`.
- Organize `sim/aircraft/` and `sim/world/` cleanly; wire `host/host_sim.cpp` to run all three
  (Product, Aircraft, World) over in-process queues of the real wire messages.
- **Done when:** `bazel test //...` and all 10 seeker engagement scenes (`//host:score_*`) pass
  with identical intercept/miss scores, and `grep scenario.h` inside the Product module returns zero
  matches.

### 2. Two-port collector and split-process host test (`host/radar_display.py`)

- Add `--sim-port 5006` and `--pair` look-aligned joiner + command routing to `radar_display.py`,
  plus `RP_SIM_STATE` in `interfaces/telemetry/radar_proto.h` and `host/proto.py`.
- Add a `--role product|sim` mode to `host_sim` (connected over local loopback UDP/TCP sockets) so
  the full two-board split — including the two-port collector and browser display — is testable on
  any developer laptop without hardware!
- **Done when:** running `host_sim --role product` (`:5005`) + `host_sim --role sim` (`:5006`) into
  `radar_display.py` renders all 10 seeker scenes in the browser identically to today, `host/sweep.py`
  passes, and stopping the sim process leaves the product display live with no stalls.

### 3. Build `fe_mux` and `pulse_gen` beam slot in PL + Questa benches

- Add `BEAM` word to `interfaces/registers/pulse_gen.rdl` and `pulse_gen.sv`.
- Write `fe_mux.sv` + `interfaces/registers/fe_mux.rdl` (`CTRL.SIM_MODE`, `CTRL.SIM_NFC`,
  `CTRL.BIT_INJECT`, `DWELL_PLAN` tap, `PULSE_HDR` framer, `RX_OVERFLOW` / `SYNC_ERR` counters) and
  the matching `sim_link.sv` on the Sim side.
- Verify in Questa (`//device/pl/tb:fe_mux_smoke`, `//device/pl/tb:regress`) with random stalls,
  non-back-pressured RX overflow checks, and `SIM_MODE` toggling.
- Run `bazel run //device:ooc_report --//device:ooc_part=xczu9eg-ffvb1156-2-e --//device:ooc_period=4.0`
  on `scene_gen` + `sim_link` to confirm exact ZCU102 LUT/BRAM/DSP and 250 MHz timing closure.
- **Done when:** all Questa benches pass (`bazel test --config=hpc //device/pl/tb:quick`), and ZCU102
  OOC closes timing with positive slack.

### 4. Procure ZCU102 + cables + switch and bring up the Aurora sample link

- Order **1× `ZCU102`**, **1× passive QSFP+ to 4× SFP+ DAC breakout cable (1 m)**, and **1× 5/8-port
  GbE switch** (plus 3× Cat6 patch cables).
- Build two separate Bazel device images:
  - `//device/product:boot_bin` (VCK190: `pulse_gen` + `fe_mux` + `combiner`..`cfar` + Aurora 4-lane
    on Bank 105 QSFP28; **no `scene_gen`**).
  - `//device/sim:boot_bin` (ZCU102: `sim_link` + `scene_gen` + Aurora 4-lane on 4× SFP+).
- First hardware smoke test: loopback a known chirp & 4-quadrant test pattern over the QSFP↔4×SFP+
  cable at full 40 Gb/s line rate for 10⁶ pulses with 0 framing errors and 0 dropped words.
- **Done when:** 10⁶ pulses round-trip bit-exactly between VCK190 and ZCU102 at real-time 24 kHz PRF.

### 5. Full two-board closed-loop seeker HIL + CI bench entry

- Run Product on VCK190 (`10.0.0.2`, `FE_MUX.CTRL = 1`), World+Aircraft Sim on ZCU102 (`10.0.0.3`),
  both plugged into the GbE switch alongside the host PC (`10.0.0.1`).
- Verify all 10 seeker scenes (`01_head_on.toml` .. `10_lim_late_miss.toml`), `pd_vs_velocity`
  sweep, and live scene upload/restart from the browser.
- Measure ZCU102 A53 `cl_emu_plan` + `sg_write_slot` time per look, end-to-end closed-loop latency,
  and confirm `0` late pulses, `0` RX overflows, `0` sync errors over a 30-minute soak.
- Register the paired bench (`vck190-zcu102-1`, kind `radar-hil-split`) in `infra/lab/benches.toml`
  (`ci-infra-team-of-50.md`).
- **Done when:** `01_head_on` and `02_look_down` intercept inside `capture_m` on two physical boards
  with `FE_MUX.CTRL.SIM_MODE = 1`, `pd_vs_velocity` hits Pd ≥ 0.99, and toggling `SIM_MODE = 0`
  cleanly detaches the simulator without recompiling the bitstream or ELF.

## What is proven, and what isn't

**Measured / verified:**
- All per-kernel VCK190 PL resource counts (`scene_gen` = 20.6k LUT, 148 BRAM36, 280 DSP58; product
  chain without `scene_gen` = 129.6k LUT, 239 BRAM36, 927 DSP58; `dataflow.md` 2026-11-25).
- Real-time stream bandwidths from `common/radar_params.toml` (TX 0.39 Gb/s avg / 4.0 Gb/s peak; RX
  14.16 Gb/s avg / 16.0 Gb/s peak) and 4 × 10.3125 Gb/s Aurora 64B/66B = 40.0 Gb/s net.
- VCK190 (`3.4`) Bank 105 `qsfp1_connector` 4-lane GTY, dual PS Ethernet (`ENET0` + `ENET1`), and
  ZCU102 (`3.4`, `xczu9eg-ffvb1156-2-e`) / ZCU106 (`2.6`, `xczu7ev`) / KR260 (`xck26`) parts and
  capacities from Vivado 2026.1 board files.
- Existing VCK190 real-time look rate (104.4 looks/s, 3.8 ms A72 work/look, 5–7 ms latency, 45–58
  Mb/s UDP telemetry).

**Not proven yet (verify in Steps 3–5):**
1. **ZCU102 `scene_gen` linked timing and A53 `cl_emu_plan` + `sg_write_slot` speed.** `scene_gen`
   takes 2,048 AXI-Lite writes per airborne CPI for moving clutter (`MC`). On A53 (~0.5× A72
   single-core speed), measure `cl_emu_plan` + `sg_write_slot` time in Step 4; if AXI-Lite PIO takes
   >1 ms/CPI, switch `MC` writes to a small PS CDMA burst or put `sim/aircraft/` on Core 1.
2. **Aurora 64B/66B cross-family interoperability (Versal GTY ↔ ZU+ GTH)** at 10.3125 Gb/s over a
   passive copper QSFP+ to 4× SFP+ breakout cable. Both follow standard 64B/66B line coding and
   156.25 MHz refclk, but exact Versal GT Wizard + Aurora IP settings (`LITTLE_ENDIAN`, `UFC`/`NFC`,
   channel bonding) must be checked in Step 4's loopback test.
3. **VCK190 `GEM1` vs shared-switch control link.** VCK190's `preset.xml` enables `PS_ENET1`, while
   ZCU102 has only one PS RJ45 jack. Confirm whether Phase-1 bench runs `AC_*`/`SK_*` over a second
   UDP port on the shared GbE switch (simplest) or adds a PMOD/FMC interface on ZCU102.
4. **Online BIT pulse design.** Replacing the old `scene_pulse()` self-check on Chip A with
   `fe_mux` `BIT_INJECT` needs a short design check so the BIT CPI doesn't create a false track in
   the tracker (either mask BIT CPIs from `tk_step`, or run BIT at boot / on `AC_SEEKER_CMD.BIT`).

## Cost

Rough bench hardware figures before quotes (assumes our existing VCK190 is Board A):

| Item | Purpose | Qty | Rough cost |
| --- | --- | ---: | ---: |
| **AMD `ZCU102` Evaluation Kit** (`XCZU9EG`) | Board B: World + Customer Aircraft simulator (also ZU9EG dev board) | 1 | ~$3,200 |
| **Passive QSFP+ to 4× SFP+ DAC breakout cable** (1 m, 40GBASE-CR4) | 40 Gb/s TX/RX ADC/DAC sample link (VCK190 ↔ ZCU102) | 1 | ~$60 |
| **8-port Gigabit Ethernet switch** (unmanaged desktop, metal) | Connects Host PC + Product (`10.0.0.2`) + Sim (`10.0.0.3`) | 1 | ~$35 |
| **Cat6 Ethernet patch cables** (1–2 m) | Board A, Board B, Host PC → switch | 3 | ~$15 |
| *(Optional)* PMOD RS-422 or CAN-FD adapters + cable | Dedicated non-Ethernet Aircraft ↔ Seeker link (if customer requires serial) | 2 | ~$60 |
| **Total (Phase 1 digital-link bench)** | | | **~$3,310** |

*(Phase 2 analog-IF loopback, if ever needed later, adds either an FMC 4T1R DAC/ADC card on ZCU102
for ~$1.5–$3k or a `ZCU208` RFSoC kit for ~$14k.)*

## Decisions for you

1. **Simulator board:** approve **`ZCU102` (`XCZU9EG`, ~$3.2k)** as the standard World + Aircraft
   simulator board (recommended: direct QSFP↔4×SFP+ link to VCK190 and doubles as our ZU9EG product
   bring-up board), or prefer a second `VCK190` (~$14k, zero new platform work)?
2. **Physical transport for the Customer Aircraft ↔ Seeker protocol on the Phase-1 bench:** run it
   over a dedicated UDP port (`:5010`) on the same 1 GbE switch for immediate ZCU102 bring-up
   (recommended for Phase 1, then move to dedicated Ethernet/RS-422 on the custom product board), or
   add a PMOD RS-422/CAN-FD link between VCK190 and ZCU102 from day one?
3. **Who owns the guidance law in our real product:** confirm our assumption that the **customer's
   flight computer** runs PN/pursuit guidance from `SK_TRACK_REPORT` (and we deliver tracks +
   inertial LOS rates), rather than our seeker outputting steering acceleration commands directly?
4. **Custom product board HIL connector:** when we lay out the custom `ZU9EG` (or `ZU43DR`) radar
   board (`radar-processor-part-selection.md`), reserve **4 spare GTH/GTY lanes on a board-edge
   QSFP+ or Samtec FireFly test connector** so the exact same ZCU102 simulator plugs straight into
   production boards for HIL and factory test (recommended: yes)?
5. **Analog IF loopback (`ZCU208` / FMC DAC-ADC):** defer to Phase 2 after the digital Aurora
   two-board bench is running in CI (recommended), or start evaluating analog IF hardware now?
