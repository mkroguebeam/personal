# Radar processor: FPGA and RF front-end part selection

Proposal, 2026-12-14. Selects the FPGA and RF front-end architecture for the Ku-band radar
processor board, weighing three shortlisted parts — **ZU9EG**, **RFSoC ZU43DR**, and **Versal RF
XCVR1652** — plus drop-in and alternative options.

## In one minute

- **The operating radar fits in ~153k LUTs, 343 BRAM36, and 1,230 DSP48E2** (~1,107 Versal
  DSP58). That covers four monopulse channels (Σ, ΔAz, ΔEl, ΔDiag), airborne STAP, short terminal
  pulse support, beam steering (`daisy_master`), housekeeping, and front-end glue. Scene
  generation lives on a separate board and is not counted here.
- **Default pick (lowest cost, lowest board risk, clean upgrade path): `XCZU9EG-1FFVC900I` +
  discrete 14-bit IF ADCs/DAC (or a single-chip 4R1T transceiver/MxFE) + modular Ku-band
  up/downconverter.** Baseline uses **56% LUT, 38% BRAM, 49% DSP** at a quoted **$572 / $372**
  (1–1k / >1k), and the exact same `FFVC900` footprint accepts **`ZU15EG`** (341k LUT, 3,528 DSP)
  with zero board respin if STAP or beam count grows.
- **Strong runner-up (simplest digital-to-RF interface, huge timing margin, pending quote):
  `RFSoC ZU43DR` (`FFVE1156`) + single-conversion Ku-band ↔ high-IF (2–4 GHz) up/downconverter.**
  Uses only **36% LUT, 32% BRAM, 29% DSP**, eliminates external ADCs/DACs and JESD204B entirely,
  and lets single-stage Ku-band conversion use a high IF where image rejection is easy. It still
  requires the Ku-band mixer/LO front end (ZU43DR tops out at 6 GHz), has zero spare ADCs beyond
  the four quadrants (though `ZU47DR` is pin-compatible with 8 ADCs), and its silicon cost is
  unquoted (estimated ~3–4× ZU9EG).
- **Do not pick `Versal RF XCVR1652` unless direct Ku-band eliminates a hard SWaP wall and AMD
  proves 16 GHz dynamic range, price, and supply.** Direct 16 GHz sampling removes mixers and LOs,
  but trades them for 18 GHz BGA launch engineering on a 0.92 mm lidless 1,596-ball package,
  mandatory **DDR5/LPDDR5X** (no DDR4), only **22 HDIO** (level shifters needed for `daisy_master`),
  paying for 126 unused AI Engines and 28 hard FFTs, early-lifecycle silicon risk, and a
  surprisingly tight 16 GHz clock-jitter / phase-noise budget. If Versal RF stays on the table,
  the package-compatible **`VR1602`** (12 × 8 GSPS, 18 GHz BW) deserves equal footing with `VR1652`.
- **Gate before PCB layout:** get distributor quotes and lead times for `ZU43DR`, `ZU47DR`,
  `ZU15EG`, `VR1652`, and `VR1602`. If `ZU43DR` quotes near ~$1,000–$1,200 in volume, it becomes
  competitive with `ZU9EG` + external converters; at ~$1,800–$2,400+, `ZU9EG` wins clearly.

## Radar requirements and scope

The processor drives a **16 GHz Ku-band** (λ = 18.75 mm) airborne monopulse radar
(`radar-processor/common/radar_params.toml`, `dataflow.md`):

- **Waveform:** 100 MHz LFM chirp (512-sample main pulse, plus a 64-sample short terminal pulse
  for close-range lock), digitized to **125 MS/s complex** baseband (4,608 range bins per pulse).
- **Coherent processing:** 64-pulse CPIs cycled across three PRFs (17.25, 20, and 24 kHz; shortest
  CPI = **2.67 ms**, one 3-CPI look = **9.58 ms**).
- **Channels and clutter cancellation:** **4 panel quadrants** (A, B, C, D) combined into 3 (Σ,
  ΔAz, ΔEl) or 4 (+ ΔDiag) monopulse lanes, with real-time floating-point **STAP** (3 lanes × 3
  Doppler bins) to cancel smeared airborne ground clutter, plus 2-D CFAR and **beam steering**
  (`daisy_master`, 8 FEM chains).
- **Separate test board:** Built-in scene generation (`scene_gen`) is hosted on its own board, so
  this FPGA carries only the operating radar chain.
- **Selection goals:** Comfortable headroom for near-term and future algorithm growth, clean
  timing closure without fighting congestion, manageable PCB and RF front-end risk, and no
  overpaying for unused silicon.

## The picture

The carrier is **16 GHz (Ku-band)** while the radar only needs **100 MHz** of instantaneous
bandwidth. That single fact separates the three candidate architectures:

```
Option A: ZU9EG + external converters / transceiver + Ku-band converter
  [4x Quad + TX, 16 GHz] <-> [Ku <-> IF/Sub-6G Mixer + Shared LO + BPF]
                         <-> [Quad 14b ADC + DAC  OR  4R1T Transceiver (JESD204B)]
                         <-> [ZU9EG (FFVC900, DDR4, 48 HDIO)]

Option B: RFSoC ZU43DR + Ku-band converter (high-IF, no external ADCs/DACs/JESD)
  [4x Quad + TX, 16 GHz] <-> [Ku <-> 2–4 GHz IF Mixer + Shared ~13 GHz LO + BPF]
                         <-> [ZU43DR: 4x 5 GSPS RF-ADC + 4x 9.85 GSPS RF-DAC, hard DDC/DUC]
                             (FFVE1156, DDR4, 48 HDIO)

Option C: Versal RF XCVR1652 (direct Ku-band sampling, no mixers/LO)
  [4x Quad + TX, 16 GHz] <-> [Ku BPF + LNA/PA + STC + 18 GHz Baluns]
                         <-> [VR1652: 4x 32 GSPS RF-ADC + 8x 16 GSPS RF-DAC (18 GHz BW)]
                             (VSVG1596 0.92 mm lidless, DDR5/LPDDR5X only, 22 HDIO)
```

How frequency conversion and data conversion split across the three options:

- On **ZU9EG**, you need **both** Ku-band frequency conversion (16 GHz ↔ IF/sub-6 GHz) **and**
  data conversion (ADCs/DACs or a sub-6 GHz RF transceiver IC over JESD204B/LVDS).
- On **ZU43DR**, the data converters, DDCs/DUCs, and NCOs are **already inside the FPGA**; you
  only need the **Ku-band ↔ high-IF (2–4 GHz) RF frequency converter** (mixers, shared LO,
  filters, LNAs/PA). Putting a separate baseband transceiver IC like ADRV9009 in front of a
  ZU43DR would duplicate silicon you already paid for.
- On **VR1652**, both frequency conversion and data conversion move on-chip — at the cost of
  routing 16 GHz RF straight into the FPGA's BGA package.

## FPGA resource budget

Kernel counts are measured out of context on a ZU6EG (`xczu6eg-ffvc900-1-e`, 250 MHz,
2026-11-30, all meeting timing), with the 64-sample short terminal pulse's second `8192 × 32b`
matched-filter spectrum ROM (`+8 BRAM36`, commit `c04f8cf`) included. `daisy_master` is the
routed ZU1CG array-board build (8 chains of 12 FEMs, 2026-11-10). Scene generation sits on a
separate board and is excluded.

| Block | Copies | LUT | BRAM36 | DSP48E2 | Notes |
| --- | --- | ---: | ---: | ---: | --- |
| Pulse generator (`pulse_gen`) | 1 | 1.8k | 1 | 2 | Transmit chirp & T/R timing |
| Combiner | 1 | 1.4k | 0 | 16 | 4 quadrants → Σ, ΔAz, ΔEl (, ΔDiag) |
| Matched filter (`mf`) | 3 lanes | 24.5k | 193 | 498 | Two 8K FFTs/lane + main & short-pulse ROMs |
| Corner turn | 3 lanes | 1.8k | 11 | 1 | Transpose through DDR |
| Doppler FFT | 3 lanes | 4.8k | 4 | 86 | 64-pt FFT + airborne clutter centring |
| STAP | 1 | 79.0k | 19 | 416 | 3 lanes × 3 Doppler bins (35k LUTs are LUTRAM) |
| CFAR | 1 | 5.5k | 13 | 9 | 2-D detector on Σ, carries all lanes |
| Beam steering (`daisy_master`) | 1 | 6.7k | 19 | 4 | 8 FEM chains (omit if kept on panel ZU1CG) |
| I2C / SPI / housekeeping (est.) | 1 | ~2.0k | ~2 | 0 | Board, clock, RF front-end control |
| Front-end links & glue (est.) | 1 | ~15.0k | ~16 | 0 | JESD204B/SFP+ & interconnect (smaller on RFSoC/VR) |
| **Total, 3 channels** | | **142.5k** | **278** | **1,032** | |
| 4th channel, ΔDiag (est.) | +1 lane | +10.0k | +65 | +198 | MF, corner turn, Doppler; STAP stays 3-lane |
| **Baseline: 4 channels** | | **152.5k** | **343** | **1,230** | **~1,107 DSP58 on Versal (0.9× measured)** |

*On-chip RF glue credit:* on ZU43DR and VR1652, hardened RF-ADC/RF-DAC tiles with built-in DDC/DUC
replace JESD204B PHY/transport and soft DDCs, trimming the ~15k LUT / 16 BRAM glue row to roughly
~5k LUT / 6 BRAM (−10k LUT, −10 BRAM). The comparison table below uses the full 152.5k / 343 /
1,230 baseline across every part so the sizing stays conservative and apples-to-apples.

### Growth scenarios to size against

"Room to grow without timing fights" needs concrete numbers. These are the realistic additions on
the radar roadmap:

| Growth step | Added LUT | Added BRAM | Added DSP48 | Cumulative (from 4-ch baseline) |
| --- | ---: | ---: | ---: | --- |
| **Near-term:** 20-bit post-MF pipeline + STAP 2nd filter path | +13k | +4 | +98 | **165.5k LUT, 347 BRAM, 1,328 DSP** (~1,195 DSP58) |
| **Heavy:** above + 4-lane STAP (est. 12×12 vs 9×9 solver) | +40–50k | +10 | +160–250 | **~206k LUT, ~357 BRAM, ~1,488 DSP** (~1,339 DSP58) |
| **Alternative heavy:** 5th receive lane (sidelobe guard, `NOTES.md`) | +10k | +65 | +198 | **175.5k LUT, 412 BRAM, 1,526 DSP** (needs 5th ADC!) |
| **Full dual-beam (B1 + B2, rough scale)** | ~+130k | ~+250 | ~+1,000 | **~295k LUT, ~600 BRAM, ~2,300 DSP** |

Micro-Doppler (the CPU reads target range bins out of a 3–4 slot DDR corner-turn ring, adding
1–2 MB of DDR and running the spectrogram/classifier on a spare core or host) adds **~0 PL
resources** and does not affect FPGA sizing.

## Part sizing and timing margin

Device capacities are verified from Vivado 2026.1.1 (ZU+ MPSoC), **AMD DS889 v1.14** (RFSoC), and
**AMD DS950 v2.13 (2026-12-01) / XMP508 v1.6** (Versal RF). Versal DSP shares apply the measured
0.9× DSP58-to-DSP48E2 factor from VCK190.

Rule of thumb for clean timing closure on a linked design: **<65% green** (comfortable routing &
growth), **65–80% yellow** (works, but high-fanout/STAP LUTRAM routes start fighting back),
**>80% red** (timing risk or no growth room).

| Part | Package (mm, pitch) | RF Converters (14-bit unless noted) | CPU | LUT / BRAM / DSP capacity | Baseline 4-ch (LUT / BRAM / DSP) | Near-term growth (LUT / BRAM / DSP) | Heavy 4-lane STAP (LUT / BRAM / DSP) | Silicon price: 1–1k / >1k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **ZU9EG** *(shortlist, pick)* | FFVC900 (31×31, 1.0) | None (16 GTH) | 4× A53 | 274k / 912 / 2,520 | **56 / 38 / 49%** | **60 / 38 / 53%** | 75 / 39 / 59% | **$572 / $372** *(quoted)* |
| **RFSoC ZU43DR** *(shortlist)* | FFVE1156 (35×35, 1.0) | 4× 5G ADC, 4× 9.85G DAC (≤6 GHz) | 4× A53 | 425k / 1,080+80U / 4,272 | **36 / 32 / 29%** | **39 / 32 / 31%** | **48 / 33 / 35%** | **~$1.8–2.4k / ~$1.2–1.6k** *(est., unquoted)* |
| **Versal RF VR1652** *(shortlist)* | VSVG1596 (37.5×37.5, 0.92) | 4× 32G ADC, 8× 16G DAC (≤18 GHz) | 2× A72 | 551k / 1,109+357U / 2,256* | **28 / 31 / 49%** | **30 / 31 / 53%** | **37 / 32 / 59%** | **Unquoted** *(est. $3–7k+?)* |
| **ZU15EG** *(ZU9EG drop-in)* | FFVC900 (31×31, 1.0) | None (16 GTH) | 4× A53 | 341k / 744+112U / 3,528 | **45 / 46 / 35%** | **49 / 47 / 38%** | **60 / 48 / 42%** | Unquoted *(est. ~$800–1k / ~$550–700)* |
| **ZU6EG** *(ZU9EG drop-down)* | FFVC900 (31×31, 1.0) | None (16 GTH) | 4× A53 | 215k / 714 / 1,973 | 71 / 48 / 62% | 77 / 49 / 67% | 96 / 50 / 75% | **$473 / $307** *(quoted)* |
| **RFSoC ZU47DR** *(ZU43DR drop-in)* | FFVE1156 (35×35, 1.0) | 8× 5G ADC, 8× 9.85G DAC (≤6 GHz) | 4× A53 | 425k / 1,080+80U / 4,272 | **36 / 32 / 29%** | **39 / 32 / 31%** | **48 / 33 / 35%** | ~$2,940 / ~$1,960 *(DK×15/10%)* |
| **RFSoC ZU42DR** *(smaller Gen 3)* | FFVE1156 (35×35, 1.0) | 8× 2.5G + 2× 5G ADC, 8× DAC (≤6 GHz) | 4× A53 | 224k / 648+160U / 1,872 | 68 / 53 / 66% | 74 / 54 / 71% | 92 / 55 / 80% | ~$1,950 / ~$1,300 *(DK×15/10%)* |
| **RFSoC ZU25DR** *(Gen 1 alt)* | FFVE1156 (35×35, 1.0) | 8× 12-bit 4.1G ADC, 8× 6.55G DAC (≤4 GHz) | 4× A53 | 310k / 792+48U / 3,145 | **49 / 43 / 39%** | **53 / 44 / 42%** | 66 / 45 / 47% | Unquoted *(Gen 1; ask dist.)* |
| **Versal RF VR1602** *(VR1652 drop-in)* | VSVG1596 (37.5×37.5, 0.92) | 12× 8G ADC, 8× 16G DAC (≤18 GHz) | 2× A72 | 551k / 1,109+357U / 2,256* | **28 / 31 / 49%** | **30 / 31 / 53%** | **37 / 32 / 59%** | Unquoted *(not at Digi-Key)* |
| **Versal RF VR1302** *(small VR)* | SSVA924 (27×23, 0.8) | 4× 8G ADC, 4× 16G DAC (≤18 GHz) | 2× A72 | 289k / 476+48U / 852* | 53 / 72 / **130%** | — | — | Unquoted *(added DS950 Dec 2026)* |

*\*Versal RF DSPs: `VR1652`/`VR1602` also carry **126 AI Engine tiles** and **28 hard FFT/iFFT
blocks** (up to 4096-pt) not counted in the PL percentages above. `VR1302` carries **5 hard
FFT/iFFT blocks** and **5 Poly blocks** (no AIE); offloading MF onto hard FFT blocks would bring
its PL DSPs down to ~60%, at the cost of rewriting `mf` to ≤4096-pt overlap-save.*

## Deep dive: the three shortlisted parts

### 1. ZU9EG (`XCZU9EG-1FFVC900I`) — lowest cost, lowest board risk, modular RF

**Sizing and timing:**
- The 4-channel baseline lands at **56% LUT, 38% BRAM, 49% DSP** — well inside the green zone.
  Adding the 20-bit pipeline and STAP's second filter path brings it to **60% LUT, 38% BRAM, 53%
  DSP**, still comfortable for 250 MHz timing closure on a `-1` part.
- **STAP speed note:** On ZU+ `-1` at 250 MHz, STAP takes ~2.5 ms against the 2.67 ms shortest
  CPI. There is plenty of headroom to either clock STAP's domain at ~280 MHz (its OOC slack at
  250 MHz was +0.49 ns), add STAP's second filter path (~+90 DSPs, <4% of ZU9EG), or bump to a
  `-2` speed grade.
- **Pin-compatible growth insurance:** `FFVC900` shares an exact footprint with `ZU6EG`, `ZU9CG`,
  `ZU9EG`, and **`ZU15EG`** (341k LUT, 744 BRAM + 112 URAM, 3,528 DSP). If requirements later
  jump to 4-lane STAP or a 5th guard channel, populating `ZU15EG` takes **no PCB respin** (verify
  unbonded power/URAM pins in AMD's FFVC900 migration file before layout).

**RF front-end architecture (two ways to bridge 16 GHz → ZU9EG):**
Because ZU9EG has no integrated converters, the board needs a Ku-band frequency converter **plus**
an analog-to-digital / digital-to-analog stage:

1. **Discrete 14-bit IF ADCs + DAC + Ku-band ↔ low-IF (200–400 MHz) converter (recommended for
   radar):** One quad 14-bit 250–500 MSPS ADC (e.g., TI `ADC34J45` or dual ADI `AD9680`/`AD9695`)
   and one 14/16-bit dual DAC over JESD204B (3–9 of ZU9EG's 16 GTH @ ≤12.5 Gb/s) or LVDS (~76 of
   156 HP pins), fed by a shared-LO Ku-band down/upconverter (e.g., ADI `ADMV1014`/`ADMV1013` or
   discrete MMIC mixers + `LMX2820`/`ADF4372`).
   - *Why it fits radar well:* One shared LO and one quad ADC clock keep all four quadrants
     phase-locked — critical for monopulse Δ/Σ accuracy. Real IF sampling at ≥250 MS/s avoids
     analog I/Q gain/phase mismatch and DC offset (a small soft DDC in PL costs ~2–4k LUTs and
     ~16–32 DSPs). Lowest AFE BOM (~$150–300 for converters + clock cleaner, plus the Ku-band
     stage).
   - *Watch-out:* At a low IF (e.g. 250 MHz), the mixer image is only 500 MHz away from 16 GHz, so
     either the Ku-band downconverter needs an I/Q image-reject mixer (like `ADMV1014`, which
     supports I/Q or IF output) or a two-stage / higher-IF plan.
2. **Integrated sub-6 GHz RF transceiver / MxFE + Ku-band ↔ 1–4 GHz converter:** A single-chip
   4R1T+ part (e.g., ADI `ADRV9026` or wideband MxFE `AD9081` / TI `AFE7950`) sitting behind a
   single-stage Ku-band ↔ 2–4 GHz converter.
   - *Pro:* High IF makes Ku-band image filtering trivial; transceiver provides hard DDC/DUC,
     filtering, and gain control.
   - *Watch-out:* **Avoid splitting 4 receive quadrants across two separate dual-channel chips**
     (e.g., 2× `ADRV9009`) unless you explicitly design in multi-chip phase-sync / RF calibration
     loops; independent synthesizer phase drift between chips directly corrupts monopulse angle.
     Also brings heavy vendor API/driver bring-up plus JESD204B/C subclass-1 deterministic latency
     and SYSREF routing.

**Board difficulty (easiest digital board, cleanest mechanical split):**
- `FFVC900` is 31×31 mm at **1.0 mm ball pitch** — standard 10–12 layer FR-4/mid-loss PCB,
  standard **DDR4**, standard TI `TPS6508640` PMIC, **48 HDIO** (fits `daisy_master`'s 29 pins +
  I2C with room to spare).
- **Big practical advantage:** you can put the Ku-band (16 GHz) up/downconverter on a **separate
  RF front-end board or shielded mezzanine** (small Rogers/high-frequency PCB) connected by coax
  or board-to-board IF connectors to the digital ZU9EG board. You never have to build a huge
  high-layer-count hybrid RF/digital motherboard under a 900-ball BGA.

**Cost:**
- **Quoted FPGA (2026-12-02, -1 industrial grade):** **$572.35** (1–1k) / **$372.03** (>1k).
- **Digital BOM (DDR4, eMMC, QSPI, PMIC, GbE, LMK04828):** ~$432 qty 1 / ~$346 volume at
  Digi-Key (itemized below; lower with direct distributor pricing).
- **External converters/transceiver (est.):** ~$150–$350 depending on discrete quad ADC/DAC vs
  4R1T transceiver/MxFE. (Ku-band mixer/LO/LNA/PA/BPF cost is shared with ZU43DR.)

---

### 2. RFSoC ZU43DR (`XCZU43DR-1FFVE1156I` / `-2`) — huge headroom, no JESD204B, cleaner Ku-band IF

**Sizing and timing (best raw PL margin of the three):**
- Verified from `DS889`: **425,280 LUTs, 1,080 BRAM36 (+ 80 URAM), 4,272 DSP48E2**, quad-core
  Cortex-A53 — the exact same massive fabric as `ZU47DR`/`ZU48DR`.
- Baseline 4-ch lands at **36% LUT, 32% BRAM, 29% DSP** (closer to ~33% LUT once hardened DDC/DUC
  replaces JESD204B/link glue). Even heavy **4-lane STAP** stays under **48% LUT / 35% DSP**, and
  full **dual-beam (B1 + B2)** fits on the same chip!
- At <40% utilization, timing closure is nearly effortless. Ordering `-2` speed grade (standard on
  Gen 3 RFSoC) also pushes STAP well past 300 MHz, removing any CPI speed crunch without needing
  a second STAP filter path.

**RF front-end architecture:**
- `ZU43DR` integrates **4 × 14-bit RF-ADCs at up to 5.0 GSPS** (2 DDCs each, **6.0 GHz max analog
  input**) and **4 × 14-bit RF-DACs at up to 9.85 GSPS** (up to 6–7.125 GHz output).
- **Why you still need a Ku-band RF converter:** 6 GHz analog bandwidth cannot sample 16 GHz
  directly. You still build a **Ku-band (16 GHz) ↔ high-IF (2–4 GHz) up/downconverter** (mixers,
  shared ~13 GHz coherent LO, filters, LNA/PA/STC).
- **Why this front end is much nicer than ZU9EG's:**
  - **Zero external ADCs/DACs and zero JESD204B.** No SerDes lane alignment, no subclass-1
    deterministic-latency debugging, no external transceiver SPI bring-up.
  - **High-IF single-stage conversion:** With a 3 GHz IF and a 13 GHz LO, the unwanted image sits
    at **10 GHz** — 6 GHz away from the 16 GHz desired band! A simple Ku-band bandpass filter
    rejects the image by >60 dB without needing I/Q image-reject mixers.
  - **Built-in Multi-Tile Sync (MTS):** Sub-sample phase alignment across all four quadrants on
    chip, paired with one shared 13 GHz LO on the front end — very clean monopulse phase stability.
  - **Built-in 14-bit oversampling gain:** Sampling a 100 MHz chirp at ~4 GSPS and decimating 32×
    in the hard DDC adds **+13 dB** of wideband quantization-noise processing gain while feeding
    our exact 16-bit (or 20-bit) baseband pipeline.
- **Channel-count catch:** `ZU43DR` has **exactly 4 RF-ADCs** — zero spare ADC if panel pattern
  measurements later show we need a **5th sidelobe guard channel** (`NOTES.md`). Mitigation:
  `ZU47DR` (8 × 5 GSPS ADCs, 8 × 9.85 GSPS DACs) is **pin-compatible on the same `FFVE1156`
  footprint** (DS889 Table 3), though you would need to route the 5th ADC's balun/connector on the
  PCB up front if you want that option.

**Board difficulty (medium — well-understood RFSoC patterns):**
- `FFVE1156` is **35×35 mm, 1.0 mm pitch** (standard BGA escape), supports **DDR4**, and has
  **48 HDIO + 104 HPIO + 8 GTY** (`daisy_master` fits on HDIO with zero level shifters).
- Harder than ZU9EG digitally because you must route **4 differential RX + 1–4 TX RF traces at
  2–4 GHz** (baluns, 50 Ω controlled impedance, analog/RF isolation, low-noise LDO rails for
  `VADC_AVCC`/`VDAC_AVCC`, and an `LMK04828` + `LMX2594` RF-PLL/SYSREF clock tree). Still far
  easier than 16 GHz PCB design, with mature AMD reference layouts (`ZCU208`/`ZCU216`).
- Like ZU9EG, the **16 GHz Ku-band stage** can still live on a separate shielded RF module
  connected at 2–4 GHz IF, keeping 16 GHz laminates off the main digital PCB.

**Cost (the big question mark):**
- **Unquoted.** `ZU47DR` (same 425k-LUT die, 8T8R) was $19,597 at Digi-Key (~$2,940 / ~$1,960
  est. at 15%/10%). `ZU43DR` (same die, 4T4R) typically prices below `ZU47DR` — roughly **$1,800–
  $2,400** (1–1k) / **$1,200–$1,600** (>1k) estimated, **must quote**.
- Relative to ZU9EG, ZU43DR saves the external converters/transceiver (~$150–$350), **not** the
  Ku-band up/downconverter. Unless AMD quotes ZU43DR aggressively, expect a **~$700–$1,200+/unit
  net BOM premium** over ZU9EG + discrete IF converters.

---

### 3. Versal RF `XCVR1652` (VR1652) — direct Ku-band sampling, highest board & program risk

**Sizing and timing:**
- Verified from `DS950 v2.13` (2026-12-01) and `XMP508 v1.6`:
  - **4 × 14-bit RF-ADCs @ up to 32 GSPS** (4 single time-interleaved tiles), **up to 18 GHz
    analog input frequency**.
  - **8 × 14-bit RF-DACs @ up to 16 GSPS** (2 quad tiles), **up to 18 GHz output frequency**
    (1st/2nd/3rd Nyquist, mix-mode).
  - **551,040 LUTs, 1,109 BRAM36 (+ 357 URAM), 2,256 DSP58 engines**, monolithic die (no SLR
    crossings), dual-core **Arm Cortex-A72** (same CPU already measured on VCK190, ~2× faster per
    core than A53) + dual-core R5F.
  - Also includes **126 AI Engine tiles** (32 Mb SRAM), **28 hard FFT/iFFT blocks** (up to
    4096-pt @ 500 MHz), **56 channelizer blocks**, and **4 LDPC decoders** — none of which our
    current PL RTL uses.
- Baseline 4-ch lands at **28% LUT, 31% BRAM, 49% DSP** (53% DSP near-term, 59% DSP with 4-lane
  STAP). Notice the counter-intuitive fact: **VR1652 actually has fewer PL DSPs (2,256) than
  ZU43DR (4,272) and ZU9EG (2,520)!** Its massive growth headroom only unlocks if you later
  rewrite blocks to use the AI Engines or the hard 4096-pt FFTs.
- **Timing:** Effortless 312.5 MHz closure (identical fabric generation to VCK190, where STAP
  already runs in 2.03 ms vs 2.67 ms CPI with zero need for a second STAP path).

**RF front-end architecture — what direct 16 GHz sampling buys, and what it hides:**
- *What goes away:* **All analog mixers, the Ku-band LO synthesizer and LO distribution splitter,
  IF amplifiers, and image-reject filters.** Per quadrant, the analog path shrinks to: panel LNA →
  Ku-band anti-alias BPF → VGA/STC/limiter → 18 GHz balun → VR1652 RF-ADC pins. Transmit shrinks
  to: RF-DAC → 18 GHz balun → Ku-band Nyquist BPF → driver/PA.
- *Four real-world 16 GHz direct-sampling traps to verify before ever picking VR1652:*
  1. **Do not clock the ADC at 32 GSPS (or the DAC at 16 GSPS) for a 16 GHz carrier.** At 32
     GSPS, $f_s / 2 = 16.0\text{ GHz}$ — our 16 GHz ± 50 MHz chirp straddles Nyquist and aliases
     onto itself! You must back off the sample rate, e.g., **24.0 GSPS** (places 16 GHz in 2nd
     Nyquist at 8.0 GHz alias, 4.0 GHz clear of both Nyquist edges) or **21.33 GSPS** (dead center
     of 2nd Nyquist, 5.33 GHz margin). Likewise, the 16 GSPS DAC has a null/clock feedthrough at
     16 GHz, so TX clocks around ~12–13 GSPS in 2nd/3rd Nyquist mix-mode.
  2. **16 GHz aperture jitter and close-in phase noise:** Jitter-limited SNR scales as
     $-20\log_{10}(2\pi f_{\text{in}} t_j)$. At $f_{\text{in}} = 16\text{ GHz}$, even an
     extraordinary **30–50 fs rms** total jitter caps single-sample SNR at **46.0–50.4 dB**
     (vs **62.1–66.5 dB** at a 2.5 GHz IF on ZU43DR, or **82.1–86.5 dB** at 250 MHz IF on ZU9EG).
     - Wideband white jitter noise *does* average down in the DDC (**+20.8 dB** processing gain
       from 24 GSPS down to 100 MHz), restoring thermal dynamic range.
     - **Close-in phase noise** (within ±12 kHz of 16 GHz — inside our Doppler span) does **not**
       decimate away and raises the clutter floor directly, limiting STAP's sub-clutter
       visibility. Direct sampling removes the analog Ku-band LO, **but** you still need an
       equally quiet microwave sampling clock!
  3. **Interleaving spurs and high-frequency ENOB:** Each 32 GSPS tile time-interleaves four 8 GSPS
     cores (with foreground/background calibration per DS950). At 16 GHz, real-world ENOB, SFDR,
     and interleaving spurs must be checked against AMD's Versal RF AC switching datasheet (not
     yet public on `docs.amd.com`) for our 65 dB close-range target dynamic range.
  4. **Zero spare ADCs:** Like ZU43DR, VR1652 has exactly 4 ADCs — no 5th sidelobe guard channel.

**Board, power, and schedule difficulty (highest of all options by a wide margin):**
- **16 GHz launch into a 0.92 mm pitch, 1,596-ball lidless BGA (`VSVG1596`, 37.5×37.5 mm):**
  Requires hybrid low-loss microwave laminates (Rogers / Megtron 7/8), microvias/back-drilling,
  3-D EM simulation (HFSS/CST) of the BGA ball-to-trace transitions, broadband 18 GHz baluns, and
  machined RF shielding cavities to keep the 16 GHz TX DAC output from coupling into the 16 GHz RX
  ADCs on the same package.
- **DDR5 / LPDDR5X mandatory (verified DS950 Table 26):** Versal RF uses `DDRMC5E` on `X5IO` —
  **DDR4 is not supported.** That increases memory BOM, layout complexity, and bring-up risk
  compared to DDR4 on ZU9EG/ZU43DR.
- **Only 22 HDIO pins (1.8–3.3 V) on every Versal RF package (DS950 Table 18/25):**
  `daisy_master` (29 LVCMOS pins) + I2C (~6 pins) overflows HDIO and forces external **1.2 V
  `X5IO` level shifters**.
- **Power & thermals:** Lidless package with stiffener ring, high-current multi-phase core rails
  plus clean RF rails, significantly higher power dissipation than ZU9EG (important on a flying
  radar!).
- **Silicon maturity & supply:** Versal RF is early-lifecycle silicon (not listed at Digi-Key; not
  installed in our current Vivado 2026.1.1 image; `VR1302`/`1352`/`1382` were only added to DS950
  on 2026-12-01). Expect long/allocated lead times, scarce eval boards, NDA-gated AC datasheets,
  and high silicon cost (paying for 126 AIE tiles, 28 FFTs, 56 channelizers, 4 LDPCs, and 8 × 16
  GSPS DACs we do not use).

## Other parts worth considering

The three shortlisted parts are not the only good points in AMD's portfolio:

1. **`ZU15EG` (`XCZU15EG-1FFVC900I`) — Free growth insurance on the ZU9EG board.**
   - Exact same `FFVC900` footprint as `ZU9EG` (verified in Vivado 2026.1.1 `COMPATIBLE_PARTS`).
   - 341k LUTs, 744 BRAM + 112 URAM, 3,528 DSPs → baseline **45% LUT / 46% BRAM / 35% DSP**;
     heavy 4-lane STAP **60% LUT / 48% BRAM / 42% DSP**.
   - Lets us ship on `ZU9EG` ($572 / $372) today while guaranteeing zero PCB respin if the
     algorithm grows.
2. **`RFSoC ZU47DR` (`XCZU47DR-1FFVE1156I`) — Pin-compatible 8-ADC insurance on the ZU43DR board.**
   - Exact same `FFVE1156` footprint and fabric as `ZU43DR` (DS889 Table 3), doubling RF-ADCs from
     4 → 8. If we design a ZU43DR board, checking the ZU43DR-vs-ZU47DR quote gap and deciding
     whether to route a 5th ADC connector protects against needing a sidelobe guard channel.
3. **`Versal RF VR1602` (`VSVG1596`) — Better fit than `VR1652` *if* we ever go Versal RF.**
   - Same fabric and **exact same `VSVG1596` package** as `VR1652`, but swaps 4 × 32 GSPS
     interleaved ADCs for **12 × 8 GSPS ADCs** — still rated up to **18 GHz analog input**
     (DS950 p. 43)!
   - For a **100 MHz** chirp at 16 GHz, 32 GSPS is massive overkill. Clocking an 8 GSPS tile at
     **7.111 GSPS** bandpass-undersamples 16 GHz dead-center in the 5th Nyquist zone (alias at
     1.778 GHz, **1.78 GHz margin** to both 14.22 and 17.78 GHz edges; standard Ku-band BPF
     rejects all other zones easily), avoids 4× time-interleaving spurs, and gives **8 spare ADCs**
     (guard channel, dual-polarization, or 8–12 subarrays later).
4. **`Versal RF VR1302` (`SSVA924`, 27×23 mm) — Only small direct-Ku-band part (with a catch).**
   - Newly added to DS950 on 2026-12-01: **4 × 8 GSPS ADCs (18 GHz BW), 4 × 16 GSPS DACs**,
     289k LUT, 476 BRAM, **852 DSP58**, **5 hard FFT/iFFT blocks** (up to 4096-pt), **no AI
     Engines** — smaller than ZU9EG!
   - *Catch:* 852 DSP58s will **not** fit today's 8K-FFT matched filter (130% DSP). It only fits
     (~60% DSP) if we rewrite `mf` as a 2048- or 4096-point overlap-save filter running on the
     hard FFT blocks — plus it carries all the same early-silicon, DDR5, 22-HDIO, and 16 GHz BGA
     launch risks as `VR1652`. Worth watching for Gen-2 hardware, not for this board.
5. **`RFSoC ZU25DR` (Gen 1, `FFVE1156`) — Middle-sized RFSoC fabric, 12-bit trade-off.**
   - 310k LUT, 792 BRAM, 3,145 DSP (**49% LUT / 43% BRAM / 39% DSP**), 8 × 12-bit 4.096 GSPS
     ADCs (4 GHz BW) and 8 × 14-bit DACs on `FFVE1156`.
   - Worth asking the distributor for a quote only to see how much cheaper Gen 1 is than Gen 3
     `ZU43DR`. Oversampling 32× from 4 GSPS to 125 MS/s recovers ~+15 dB (+2.5 ENOB) against
     quantization noise, though single-sample SFDR/headroom and silicon longevity trail Gen 3
     14-bit `ZU43DR`.
6. **Why `ZU6EG` and `ZU42DR` / `ZU65DR` are ruled out:**
   - `ZU6EG` sits at **71% LUT** (77% near-term) for only $99 / $65 savings over `ZU9EG`.
   - `ZU42DR` (and DFE `ZU65DR`) sit at **68% LUT / 66% DSP** (74% / 71% near-term), drop HDIO to
     24 pins (overflowing `daisy_master`), and have non-migrating ADC pins (DS889 Table 3 note 1).
     Paying RFSoC prices to still be tight on LUTs/DSPs is the worst of both worlds.

## Converter width, pipeline, CPU, and digital BOM

These system-level sizing results apply regardless of which FPGA is chosen:

- **14-bit ADC width and 14/16-bit DAC:** Four 14-bit quadrants sum cleanly into our 16-bit
  combiner datapath with `SHIFT = 0`, giving ~63 dB single-sample headroom over noise (assuming
  noise at 4 LSB rms on I and Q; a 0.1 m² drone clips only inside 33 m, nearer than the ~40 m
  minimum eclipsed range). On transmit, `pulse_gen`'s 1,024-entry NCO table limits phase spurs to
  about −60 dBc, so a 14-bit DAC is sufficient (16-bit avoids repacking). Every shortlisted
  architecture provides 14-bit ADCs and DACs.
- **Widen the post-MF pipeline from 16 to 20 bits:** Measured against the golden model
  (`radar_ref.h`, 24 runs per setting, 2026-12-03), real 14-bit ADC noise (~−75 dBFS vs the
  simulator's −37.9 dBFS) causes today's shifts (`17 / 5`) to lose **6.9 dB** of sensitivity,
  while lowering shifts on 16-bit words saturates a 0.1 m² drone inside 360–730 m (corrupting
  monopulse angle and STAP). Widening to 20 bits cuts sensitivity loss to ~0.2 dB and holds
  saturation inside ~90 m for **~2–4k LUTs and 6–10 DSPs** (<1.5% of ZU9EG), with zero extra DDR
  traffic for 3 lanes (3 × 40 = 120 bits in one 128-bit beat). Note: 20-bit lanes and a 4th lane
  (ΔDiag) together are 160 bits and would double corner-turn DDR beats unless packed across beats.
- **CPU sizing (A53 vs A72):** Two Cortex-A53 cores run the radar within its 9.6 ms look (plots
  ~6 ms on core 0; tracker, Ethernet, and STAP's centring plan ~6 ms on core 1, scaled from
  VCK190 A72 measurements). Four A53 cores (`ZU9EG` and `ZU43DR`) give the background software
  self-check its own core and leave headroom for seeker guidance and micro-Doppler. Dual
  Cortex-A72 (`VR1652`) matches VCK190's measured ~2× per-core speed (~4.3 ms per look on one
  core).
- **Digital board baseline (excluding FPGA, RF front end, PCB, and assembly):** Reference Digi-Key
  pricing (opened 2026-11-10; expect lower direct/distributor pricing) for local digitization:

| Part | Example | Qty | Digi-Key qty 1 | Digi-Key volume break |
| --- | --- | ---: | ---: | ---: |
| DDR4, 8 Gb ×16 (2 GB, 32-bit) | Alliance MT40A512M16TD | 2 | $284.78 | $228.60 |
| eMMC, 8 GB | Macronix MX52LM08A11XVW | 1 | $69.38 | $57.99 |
| QSPI boot flash, 512 Mb | Winbond W25Q512NWEIQ | 1 | $21.18 | $18.10 |
| Power (PMIC) | TI TPS6508640 | 1 | $15.63 | $10.67 |
| Gigabit Ethernet PHY | Microchip KSZ9031RNX | 1 | $2.80 | $2.25 |
| Clock cleaner (10 MHz ref in) | TI LMK04828 | 1 | $38.49 | $28.24 |
| **Total digital baseline** | | | **$432** | **$346** |

*(For `VR1652`, DDR4 is replaced by DDR5/LPDDR5X and the PMIC scales up to a multi-phase power
tree. If digitization stayed on the panel over 4× 10G SFP+ links instead, add ~$212–$270 for
cages and optics.)*

## Side-by-side decision matrix

| Criterion | ZU9EG + IF converters + Ku conv. | RFSoC ZU43DR + Ku conv. | Versal RF VR1652 (direct Ku) |
| --- | --- | --- | --- |
| **4-ch baseline (LUT / BRAM / DSP)** | 56 / 38 / 49% | **36 / 32 / 29%** | 28 / 31 / 49% (+126 AIE, 28 FFT) |
| **Near-term growth (20-bit + STAP 2nd)** | 60 / 38 / 53% | **39 / 32 / 31%** | 30 / 31 / 53% |
| **Timing closure risk** | Low (medium only on STAP CPI speed at -1) | **Very low** | **Very low** (312.5 MHz proven) |
| **Drop-in growth on same PCB** | **Yes (`ZU15EG`, FFVC900)** | **Yes (`ZU47DR`, 8 ADCs, FFVE1156)** | Yes (`VR1602`, 12×8G ADCs, VSVG1596) |
| **Ku-band mixers & LO needed?** | Yes | Yes (easier high-IF, 2–4 GHz) | **No** |
| **External ADCs/DACs & JESD204B?** | Yes (or LVDS) | **No** | **No** |
| **Spare ADC for 5th guard channel?** | Easy (pick 6/8-ch ADC or 2nd chip) | No (4/4 used; `ZU47DR` adds 4) | No (4/4 used; `VR1602` adds 8) |
| **PCB / microwave difficulty** | **Low–Medium** (split digital/RF boards) | Medium (2–4 GHz RF into 1.0 mm BGA) | **Very High** (16 GHz into 0.92 mm lidless BGA) |
| **Memory & GPIO fit** | **DDR4, 48 HDIO (clean fit)** | **DDR4, 48 HDIO (clean fit)** | DDR5/LPDDR5X only, 22 HDIO (level shifters) |
| **Silicon maturity & supply** | **Mature, quoted** | Mature, needs quote | Early silicon, unquoted, long-lead risk |
| **FPGA + AFE silicon cost (1–1k / >1k)** | **~$720–920 / ~$520–670** *(ZU9 quoted + AFE est.)* | ~$1.8–2.4k / ~$1.2–1.6k *(est.)* | **Highest** *(est. $3–7k+?, unquoted)* |

*(Ku-band LNA/PA/BPF/STC hardware is needed on all three; Ku-band mixers + shared LO add roughly
~$200–$500 to ZU9EG and ZU43DR, offset by VR1652's 18 GHz baluns, microwave laminate, DDR5,
higher-power PMICs, and much higher FPGA cost.)*

## Steps

### 1. Get distributor quotes and lead times (this week)

Request matched industrial-grade quotes (1–1,000 and >1,000, plus current lead times and MOQ) to
put real numbers beside the 2026-12-02 `ZU9EG` quote:

- `XCZU15EG-1FFVC900I` (and `-2` for `ZU9EG` if we want STAP clock margin without a 2nd path)
- `XCZU43DR-1FFVE1156I` and `XCZU43DR-2FFVE1156I`
- `XCZU47DR-1FFVE1156I` (8-ADC drop-in check)
- `XCZU25DR-1FFVE1156I` (Gen 1 price sanity check)
- `XCVR1652` and `XCVR1602` in `VSVG1596` (plus availability of eval hardware and AC datasheet)

### 2. Verify linked timing on ZU9EG

Our ZU+ kernel figures are out-of-context per block. Run a linked (or top-level with
interconnect) Vivado build of the operating image on `xczu9eg-ffvc900-1-i` at 250 MHz (including
the short-pulse ROM and current STAP RTL) to confirm:
- linked WNS with STAP's 35k LUTRAM next to 3–4 matched-filter lanes;
- whether STAP closes at 280 MHz in a linked ZU9EG build, or whether we budget the ~90-DSP 2nd
  filter path (or `-2` speed grade).

### 3. Nail down the RF front-end partition

Decide with the RF/panel team:
- **Where does the 16 GHz ↔ IF conversion live?** If it lives on a small RF front-end module
  attached to the panel (delivering 4× IF + 1× TX coax to the processor board), both `ZU9EG` and
  `ZU43DR` become clean, low-risk PCBs and `VR1652`'s direct-sampling advantage shrinks further.
- **If `ZU9EG` wins:** pick between discrete quad 14-bit IF ADC + DAC (simpler, cheaper, easiest
  monopulse phase coherence) vs single-chip 4R1T transceiver/MxFE (`ADRV9026` / `AD9081` /
  `AFE7950`, higher IF).
- **If `VR1652` / `VR1602` stays in contention:** obtain AMD's Versal RF AC switching
  characteristics under NDA and check measured 16 GHz ENOB, SFDR, interleaving spurs, and total
  package power against our airborne SWaP and 65 dB close-range dynamic-range budget.

### 4. Lock the part on explicit thresholds

- **Pick `ZU9EG` (`FFVC900`, `ZU15EG`-compatible layout)** if `ZU43DR` quotes above **~$1,200**
  in volume (>1k) or above **~$1,600** at 1–1k, **and** our linked ZU9EG timing check closes
  cleanly.
- **Pick `RFSoC ZU43DR` (`FFVE1156`, `ZU47DR`-compatible layout)** if `ZU43DR` quotes near
  **~$1,000–$1,200** in volume (making the ~$500–$650 net delta over ZU9EG + external converters
  worth paying to eliminate JESD204B, simplify Ku-band IF filtering, and double FPGA headroom),
  **or** if dual-beam / 4-lane STAP becomes a day-one requirement.
- **Pick `Versal RF VR1652` (or `VR1602`)** only if a hard mechanical/SWaP requirement forbids an
  external Ku-band mixer/LO stage **and** AMD confirms 16 GHz SFDR/NSD, lead time, and acceptable
  price.

## What is proven, and what isn't

**Measured / verified:**
- Every ZU+ kernel resource count (2026-11-30 OOC on ZU6EG at 250 MHz, plus 2026-12-02 `mf` +8
  BRAM short-pulse ROM, commit `c04f8cf`) and `daisy_master` (2026-11-10 routed ZU1CG).
- `ZU6EG`/`ZU9EG`/`ZU15EG` capacities and `FFVC900` pin compatibility (Vivado 2026.1.1).
- `ZU43DR`/`ZU47DR`/`ZU42DR`/`ZU25DR` capacities, converter specs, and `FFVE1156` compatibility
  (`DS889 v1.14`).
- `VR1652`/`VR1602`/`VR1302` capacities, 18 GHz RF-ADC/DAC ratings, `DDRMC5E` DDR5/LPDDR5X-only
  requirement, and 22-HDIO limit (`DS950 v2.13`, 2026-12-01; `XMP508 v1.6`).
- `ZU6EG` and `ZU9EG` distributor quotes (2026-12-02).

**Not proven yet (estimates to replace before layout):**
- Distributor quotes and lead times for `ZU15EG`, `ZU43DR`, `ZU47DR`, `ZU25DR`, `VR1652`, and
  `VR1602`.
- Linked (not just OOC) ZU9EG timing closure at 250–280 MHz with STAP's LUTRAM and DDR4
  interconnect.
- Versal RF 16 GHz measured ENOB, SFDR, interleaving spurs, and power dissipation (NDA datasheet).
- Exact Ku-band up/downconverter BOM and whether the panel's measured sidelobe patterns require a
  5th guard channel.

## Decisions for you

1. **Confirm the decision rule:** proceed with `ZU9EG` (`FFVC900`) as the baseline unless the
   `ZU43DR` quote lands inside the ~$1,000–$1,200 volume threshold (or dual-beam moves to day one)?
2. **Board partition for the 16 GHz RF front end:** keep Ku-band up/downconversion on a separate
   RF board/mezzanine (recommended: avoids 16 GHz laminate under a big digital BGA), or integrate
   everything on one PCB?
3. **5th sidelobe guard channel:** reserve a 5th ADC path now (easy on `ZU9EG` discrete ADCs;
   requires `ZU47DR` or `VR1602` instead of `ZU43DR`/`VR1652`), or commit to 4 channels only?
4. **If `ZU9EG` wins, preferred AFE style:** discrete quad 14-bit IF ADC + DAC (lowest cost,
   simplest monopulse phase lock) or single-chip 4R1T transceiver/MxFE (higher IF, harder bring-up)?
5. **Keep `VR1652` / `VR1602` active for a quote + NDA AC datasheet check,** or drop Versal RF
   now given DDR5, 16 GHz BGA launch, and early-silicon risk?
