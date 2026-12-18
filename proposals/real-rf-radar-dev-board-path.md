# Getting a real RF radar running on dev boards

Proposal, 2026-12-18 (revised 2026-12-18: no-PA default for Phase 1–2, concrete 5.8 GHz antenna
picks, RF/hardware safety notes). Evaluates AMD/Xilinx and Avnet dev boards vs. a custom PCB,
specifies a phased Sub-6 GHz over-the-air RF front end (1-channel range-Doppler first, then
4-channel monopulse) for a lab/outdoor ground demo, and lays out the exact step-by-step path to run
`radar-processor` on real antennas with a clean upgrade path to 16 GHz Ku-band.

## In one minute

- **Target AMD `ZCU208` (`XCZU48DR`, $15,995) — do not build a custom board.** Building a custom
  FPGA/RFSoC PCB is months of multi-layer BGA/DDR4/PMIC/RF layout and bring-up, and you do not
  even need a custom RF front-end PCB for a ground demo. `ZCU208` ships with `CLK104` (RF clocking),
  `XM650` (coax-free loopback), and `XM655` (SMA breakout), eliminates external ADCs/DACs and
  JESD204B, and is already our chosen Product dev board in `seeker-radar-two-board-split.md`.
- **Skip Avnet RFSoC kits for this job.** Avnet's `XRF8`/`XRF16` Gen 3 SOMs ($22k–$25k) cost more
  than a full `ZCU208` kit *before* adding a carrier board; Avnet's older `ZCU111` kit is Gen 1
  12-bit with a 1.8 GHz LTE FDD card; and the `ZCU208 + Otava DTRX2` kit ($20k) is 24–40 GHz
  mmWave. `ZCU102` + an ADI FMC card (~$6k) is cheaper in hardware, but adds 3–6 weeks of
  JESD204B/transceiver driver bring-up.
- **Radiate at 5.8 GHz ISM (5.725–5.850 GHz) first using direct RFSoC sampling — zero mixers, zero
  LOs.** The 5.8 GHz ISM band is **125 MHz wide**, which fits `radar-processor`'s exact **100 MHz
  chirp** (`125 MS/s`, 1.2 m range bins) with zero waveform redesign. Clocking `ZCU208`'s RF-ADCs
  at **5.000 GSPS** (40× hard DDC decimation → exact `125.000 MS/s`) samples 5.8 GHz directly in
  the 3rd Nyquist zone (800 MHz alias, well clear of Nyquist edges).
- **Use separate TX and RX antennas (bistatic / quasi-monostatic) on a tripod — and skip the PA to
  start.** Putting a TX horn/patch and RX horn/patch side by side with an RF absorber strip gives
  ~35–50 dB of natural isolation and **eliminates the T/R switch, circulator, and T/R settling
  dead-time** on day one. Driving the TX antenna straight from `ZCU208`'s RF-DAC through a 5.8 GHz
  BPF (~−8 dBm peak) still detects walkers out to ~70 m and cars out to ~150 m (thanks to ~43 dB
  of pulse-compression + Doppler gain), eliminates PA blanking hardware, cannot fry the `ZCU208`
  ADC, and stays automatically inside unlicensed FCC Part 15.249 limits. Add a PA later only when
  you want 500 m+ range.
- **Start 1T1R (sum-only range-Doppler), then add 3 RX channels for 4-channel monopulse.**
  `XM655`'s on-board SMAs only have **2** baluns per frequency band — enough for 1T1R out of the
  box, while 4-channel monopulse uses 4 matched external connectorized baluns on the kit's included
  Carlisle CoreHC2 coax harnesses plus RFSoC Multi-Tile Sync (MTS).
- **Almost none of `radar-processor`'s PL or host display changes.** `combiner` → `mf` →
  `corner_turn` → `doppler` → `cfar`, the tracker, and the entire web UI (`host/radar_display.py` +
  `host/web/`) stay intact. You add one thin PL shim (`rf_bridge`, ~1–2k LUTs), port the platform
  from `VCK190` to `ZCU208`, lower the runtime PRF registers (e.g., 2.0 / 2.5 / 3.0 kHz) so 5.8 GHz
  velocity bins resolve walkers and cars (~0.6–0.8 m/s), and point the antennas outside.

## Today

Today `radar-processor` runs end-to-end on a single `VCK190` (`xcvc1902`), but `pulse_gen` feeds
`scene_gen` digitally in PL — there is no DAC, ADC, RF front end, or antenna (`NOTES.md`, "Known
gaps"). The operating product chain (`pulse_gen`, `combiner`, `mf`, `corner_turn`, `doppler`,
`stap`, `cfar`) takes **~142.5k LUTs, 278 BRAM36, and 1,032 DSP48E2** (3-lane monopulse; measured
OOC on ZU+ in `radar-processor-part-selection.md`).

On a `ZCU208` (`XCZU48DR`: 425k LUT, 1,080 BRAM36, 4,272 DSP48E2), the entire product radar uses
only **~34% LUT / 26% BRAM / 24% DSP**, leaving massive margin for `RFDC` glue, ILA debug probes,
and future growth.

## The picture

```
  PHASE 1 (1T1R range-Doppler, no PA)          PHASE 2 (+3 RX -> 4-ch monopulse)
  [ TX Horn/Patch 14 dBi ]                     [ TX Horn ]   [ 2x2 RX Patch / 4 Horns ]
           ^                                        ^          |    |    |    |
           |  (side-by-side on tripod,              |         (4x BPF -> LNA -> Atten)
           |   absorber baffle: ~35-50 dB isol.)    |          |    |    |    |
      [ 5.8 GHz BPF ]                               |         (4x matched SMA baluns on
           ^                                        |          XM655 CoreHC2 harnesses)
           |  (~-8 dBm peak; optional PA later)     |          v    v    v    v
           |  SMA (XM655 4.8-5.9 GHz balun)         +---[ XM655 Breakout Card ]---+
           |                                                   v                  |
  +--------+----------------------------------------------------------------------+---+
  |  AMD ZCU208 (XCZU48DR) + CLK104 (locked 125 MHz / 5.0 GSPS RF clock + SYSREF)     |
  |                                                                                   |
  |  RFDC:  RF-DAC (5 GSPS / 40x DUC, NCO=5.785 GHz) <--- [ rf_bridge ] <--- pulse_gen|
  |         RF-ADC (5 GSPS / 40x DDC, NCO=5.785 GHz) ---> [ (sample-clk ---> combiner |
  |         (Phase 1: 1 ADC; Phase 2: 4 ADCs w/ MTS)       PRI, gate,        -> mf    |
  |                                                        clip/ovf) ]       -> ct    |
  |                                                                    (PL DDR4)      |
  |                                                                          -> dopp  |
  |                                                                          -> stap  |
  |  PS (Quad A53): CLK104 + RFDC/MTS init, plots, unfold, tracker           -> cfar  |
  |                 GEM3 RJ45 (10.0.0.2) ---> UDP :5005 ---> host/radar_display.py    |
  +-----------------------------------------------------------------------------------+
                                                                    |
  [ RX Horn/Patch 14 dBi ]                                          v
           |                                            Existing web UI (R-D map,
      [ 5.8 GHz BPF ]  (rejects Wi-Fi / Nyquist images)   waterfall, tracks, 3D view)
           |
      [ 5.8 GHz LNA ]  (+20 to +35 dB gain; sets thermal noise to ~4-8 LSB rms)
           |
      [ Step Atten ]   (manual SMA pads / DSA; add PIN limiter if PA is added later)
           |
           +---> SMA (XM655 4.8-5.9 GHz balun -> RF-ADC)
```

## Dev board vs. custom board

### Why not a custom board?

You should **not** ask the board design team for a custom board — and you do not need to build one
yourself — to get a real radar running:

1. **A custom FPGA/RFSoC board is hard, not easy.** Even for our simpler `ZU9EG` baseline, a custom
   board means a 10–14 layer PCB, 900–1,517 ball BGA escape, DDR4 fly-by length matching, multi-rail
   PMIC sequencing, low-noise RF LDOs, `LMK04828`/`LMX2594` clock distribution, and controlled-
   impedance RF traces — easily 3–5 months of EE layout, fab, assembly, and hardware bring-up before
   you ever see a single radar echo.
2. **Even a custom RF front-end PCB is unnecessary for a ground demo.** Off-the-shelf connectorized
   SMA modules (Mini-Circuits, Qorvo, Pasternack, Fairview Microwave) bolted to a 12"×12" aluminum
   breadboard plate let you build, test, and tune the entire 5.8 GHz TX/RX chain in **a few days**.
   If an LNA oscillates, a filter has too much loss, or TX leakage clips the ADC, you unscrew a
   coax jumper and swap a $15 SMA attenuator pad in 30 seconds instead of spinning a PCB.
3. **The only tiny custom board you *might* ever want (optional, Phase 2+):** a simple 2-layer
   power/GPIO breakout board (~$100 at JLCPCB) that distributes +5 V / +12 V to the 4 LNAs and the
   PA and level-shifts `TX_PA_EN` from `ZCU208`'s PMOD/header to the PA's enable pin. Even that can
   start as a bench power supply + a single MOSFET/transistor on a protoboard.

### Comparing AMD/Xilinx and Avnet dev boards

Board specs and pricing verified from AMD product pages / `UG1410` / `XMP462` and Avnet SOM
brochures (confirm current distributor quotes and lead times before ordering; AMD RFSoC kits require
an End Use Statement at order entry):

| Option | Silicon | RF Converters | PL fit (3-ch radar) | Included RF I/O | Rough price | Verdict |
| --- | --- | --- | --- | --- | ---: | --- |
| **AMD `ZCU208`** *(recommended)* | `XCZU48DR-2` (Gen 3) | **8× 14-bit 5 GSPS ADC**, 8× 14-bit 10 GSPS DAC (≤6 GHz) | **34% LUT / 26% BRAM / 24% DSP** | `CLK104`, `XM650` loopback, `XM655` SMA breakout, 4× SFP28, PS+PL DDR4 | **$15,995** | **Pick.** Direct 5.8 GHz sampling, 14-bit, exact match to our `seeker-radar-two-board-split.md` Product board and `ZU43DR`/`ZU47DR` fabric |
| **AMD `ZCU216`** *(runner-up)* | `XCZU49DR-2` (Gen 3) | **16× 14-bit 2.5 GSPS ADC**, 16× 14-bit 9.85 GSPS DAC (≤6 GHz) | 34% / 26% / 24% | Same (`CLK104`, `XM650`, `XM655`, 4× SFP28) | **$16,995** | Only $1k more for 16T16R, but 2.5 GSPS ADCs fold 2.4–5.8 GHz through tighter Nyquist zones. Pick only if you want >8 RX channels later |
| **AMD `ZCU111`** | `XCZU28DR-2` (Gen 1) | 8× **12-bit** 4.096 GSPS ADC, 8× 14-bit 6.55 GSPS DAC (≤4 GHz) | 34% / 26% / 24% | `XM500` balun card (4 GHz max) | **$14,995** | **Skip.** Only $1k cheaper than `ZCU208`, but Gen 1 12-bit ADCs and 4 GHz max analog BW (cannot sample 5.8 GHz) |
| **Avnet `XRF8` / `XRF16` Gen 3 SOM** | `ZU47DR` / `ZU48DR` / `ZU49DR` | 8× 5G or 16× 2.5G ADC, 14-bit (≤6 GHz) | 34% / 26% / 24% | SOM only (needs Avnet carrier card) | **$22,995–$24,995** *(+ carrier)* | **Skip for ground demo.** Costs more than `ZCU208` before the carrier; only makes sense if you need a compact 4"×5" embedded SOM for flight |
| **Avnet `ZCU111` RFSoC Dev Kit** | `XCZU28DR` (Gen 1) | 8× 12-bit 4 GSPS ADC | 34% / 26% / 24% | Qorvo 2×2 **1.8 GHz LTE FDD** card | ~$9,495 *(historical)* | **Skip.** Wrong band, FDD cellular front end (not pulsed radar), Gen 1 12-bit |
| **Avnet `ZCU208 + Otava DTRX2`** | `XCZU48DR` (Gen 3) | 8× 5G ADC + 24–40 GHz mmWave card | 34% / 26% / 24% | `ZCU208` kit + Otava mmWave card | **$19,995** | **Skip.** DTRX2 is 24–40 GHz (wrong band for both Sub-6 GHz and 16 GHz Ku-band) |
| **RealDigital `RFSoC 4x2`** | `XCZU48DR` (Gen 3) | 4× 5G ADC, 2× 9.85G DAC | 34% / 26% / 24% | 4 ADC + 2 DAC SMAs (built-in baluns) | $2,499 *(academic only)*; commercial quote | **Check only if budget-capped.** Academic-only at $2.5k; commercial pricing is much higher and drops FMC+/8-ch expansion |
| **AMD `ZCU102` + ADI `AD9081-FMCA-EBZ`** | `XCZU9EG` + external MxFE | 4× 12-bit 4 GSPS ADC + 4× 16-bit 12 GSPS DAC (via JESD204B/C) | 52% LUT / 31% BRAM / 41% DSP | FMC card w/ SMA ports | **~$6,000–$6,500** *(est.)* | **Cheapest commercial path, highest bring-up tax.** Forces JESD204B/C subclass-1 + ADI SPI/API bring-up (~3–6 weeks extra) before first echo. Worth it *only* if ~$10k hardware savings outweighs schedule |

**Recommendation:** Buy **`ZCU208`** (`EK-U1-ZCU208-V1-G`). It gives you:
1. **Fastest time to real echoes** (hardened `RFDC` AXI-Stream IP, zero JESD204B, `CLK104` + `XM650` + `XM655` in the box).
2. **Double duty across our roadmap:** the exact same `ZCU208` serves as the **Product board** in our two-board HIL split (`seeker-radar-two-board-split.md`) AND as the direct-IF backend when we later bolt on a 16 GHz Ku-band up/downconverter!

## RF front-end architecture (Sub-6 GHz, phased)

### Band & RFSoC clocking: why 5.8 GHz ISM (5.725–5.850 GHz)

- **Bandwidth fit:** `radar-processor` transmits a **100 MHz LFM chirp** (`MF_CHIRP_BW = 0.8` at
  `125 MS/s`, giving 1.2 m range bins). The 2.4 GHz ISM band is only 83.5 MHz wide (forcing a
  narrower chirp and new matched-filter ROM), whereas **5.8 GHz ISM (5.725–5.850 GHz)** is **125 MHz
  wide** — our exact 100 MHz chirp centered at **5.785 GHz** (5.735–5.835 GHz) fits inside the band
  with 10–15 MHz guard on each side!
- **Exact RFSoC clock math (no fractional resampling):**
  - Gen 3 `RFDC` hard DDC/DUC decimation/interpolation factors are `{1, 2, 3, 4, 5, 6, 8, 10, 12,
    16, 20, 24, 40}` (`XMP462`).
  - **RF-ADC at `5.000 GSPS`, 40× hard DDC → exact `125.000 MS/s` `cint16`!** At 5.000 GSPS,
    5.785 GHz sits in the **3rd Nyquist zone** (5.0–7.5 GHz), aliasing to **785 MHz** — 785 MHz
    clear of the 5.0 GHz Nyquist boundary and 1.715 GHz clear of 7.5 GHz. The hard NCO mixes 785 MHz
    to DC and decimates 40× (+16 dB oversampling processing gain!).
  - **RF-DAC at `5.000 GSPS` (40× DUC, mix-mode)** — or **`10.000 GSPS`** (2× soft upsample in
    `rf_bridge` to 250 MS/s, then 40× DUC) to place 5.785 GHz directly in the **1st Nyquist zone**
    for higher DAC output power and easier output filtering. Verify 1st-Nyquist vs. mix-mode DAC
    output power on `XM655` in Step 1.
  - *(Fallback band for indoor/chamber testing: **3.5 GHz** at `5.000 GSPS` sits dead-center in the
    2nd Nyquist zone at 1.5 GHz alias — even easier filtering, if 5.8 GHz Wi-Fi interference is
    noisy indoors.)*

### Crucial `XM655` hardware catch (saves a surprise in Phase 2)

Per AMD `UG1410` Appendix C, the `XM655` breakout card included with `ZCU208` only populates **2**
compression-mount SMA channels per balun band (8 ADC + 8 DAC SMAs total across 4 different balun
types):
- 2× low-freq (`TCM2-33WX+`, 10 MHz–3 GHz)
- 2× mid-freq (`BD1631J50100AHF`, 1.6–3.1 GHz)
- 2× high-freq (`BD3150N50100AHF`, 3.1–5.0 GHz)
- **2× high-freq (`BD4859N50100AHF`, 4.8–5.9 GHz)** ← **use 1 DAC + 1 ADC here for Phase 1!**

For **Phase 2 (4-channel monopulse)**, `XM655` also breaks out 8 differential ADC pairs on
**Carlisle CoreHC2** headers (cables included in the kit). Attach **4 identical external
connectorized 4.8–5.9 GHz SMA baluns** (e.g., Marki `BAL-0006` / Mini-Circuits `NCS2-622+` eval
boards, ~$60–$120 each) to four CoreHC2 differential ADC pairs so all 4 quadrants have matched
amplitude/phase response — zero custom PCB required!

### Phase 1 RF chain (1 TX + 1 RX, bistatic, no PA, connectorized SMA)

Mount all modules on a small aluminum plate behind the tripod antennas (all antennas **linear /
vertical polarization**):

- **Antennas (connected in Step 3, bistatic):** Two identical 5.8 GHz linear-polarized antennas
  mounted side by side (~30–50 cm spacing) with a strip of microwave absorber foam between them
  (~35–50 dB TX-to-RX isolation):
  - *Budget / fast:* **2× 14 dBi flat-panel patches** (~35° beamwidth, e.g. L-com `HG5814P`,
    ~$65–$100 each).
  - *Lab-grade (lower sidelobes, better isolation):* **2× WR-159 15 dBi pyramidal horns** (e.g.
    A-INFO `LB-159-15-C-SF` or Pasternack `PE9860/SF-15`, ~$250–$500 each).
- **TX chain (`XM655` DAC SMA → TX antenna — no PA needed!):**
  1. **5.8 GHz Bandpass Filter** (5.725–5.850 GHz, e.g. Mini-Circuits `VBFZ-5500-S+` or cavity/SAW
     5.8 GHz BPF) — strips DAC Nyquist images and out-of-band spurs.
  2. *(Optional later for 500 m+ range):* Add a +20 to +30 dBm PA + fast RF blanking switch
     (e.g. `ZYSWA-2-50DR+` driven by `rf_bridge`'s `TX_PA_EN` GPIO) and a PIN-diode limiter on RX.
- **RX chain (RX antenna → `XM655` ADC SMA):**
  1. **5.8 GHz Bandpass Filter** (5.725–5.850 GHz) — rejects 2.4 GHz / 5.2 GHz Wi-Fi and out-of-band
     Nyquist aliases.
  2. **Low-Noise Amplifier(s)** (~25–35 dB total gain, NF ≤ 2 dB, e.g. 1–2× Mini-Circuits
     `ZX60-83LN12+` or `ZVA-183-S+`). **Still required even without a PA:** `ZCU208`'s bare RF-ADC
     has a ~20–25 dB noise figure; the LNA sets the system NF to ~3 dB and puts thermal noise at
     **~4–8 LSB rms** at the 14-bit ADC so `radar-processor`'s existing 16-bit pipeline runs at
     near-full sensitivity.
  3. **Manual SMA attenuators / digital step attenuator** (0–30 dB) to dial in gain in the field.
  4. *(Optional in no-PA mode, mandatory if a PA is added):* **PIN-Diode RF Limiter** (e.g.
     Mini-Circuits `VLM-63-2W+`) ahead of the LNA.

**Phase 2 RX antenna array (Step 4 — 2×2 monopulse):** Keep one Step 3 antenna for TX, and use **4×
compact identical RX antennas** in a 2×2 grid spaced ~1.3–1.7λ (**~7–9 cm** center-to-center, giving
±17°–22° unambiguous monopulse FOV — avoid large 20 cm Wi-Fi panels whose ~4λ spacing wraps phase
every ±7°):
- *Off-the-shelf patches:* 4× compact 8–9 dBi 5.8 GHz patches (~8×8 cm, e.g. L-com `HG5809P`), or
- *Off-the-shelf horns:* 4× WR-159 10 dBi horns (e.g. A-INFO `LB-159-10-C-SF`, ~7 cm spacing), or
- *Optional tiny PCB (~$50):* a 10×10 cm 2-layer Rogers 4350B board with 4 single microstrip patches
  at 0.6λ (3.1 cm) spacing and 4 rear SMA jacks.

### Quick link-budget sanity check (5.8 GHz ground demo, no PA vs. optional PA)

With **no PA (−8 dBm / 0.16 mW peak at TX antenna)**, **14 dBi TX & RX antennas**, **~43 dB**
coherent processing gain (512-sample chirp + 64-pulse CPI − window loss), and **3 dB RX NF**:

| Target | Assumed RCS | SNR @ 25 m | SNR @ 50 m | SNR @ 100 m | Max range (~15 dB SNR), no PA | With optional +20 dBm PA |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Car** | 10 m² | +46 dB | +34 dB | +22 dB | **~150 m** | **~750 m** |
| **Walking person** | 0.5 m² | +33 dB | +21 dB | +9 dB | **~70 m** | **~350 m** |
| **Small quadcopter** | 0.05 m² | +23 dB | +11 dB | — | **~40 m** | **~200 m** |

### Safety & regulatory notes

- **Human RF exposure (very safe):** At ~1% duty cycle (2–3 kHz PRF × 4.1 µs pulse) and −8 dBm peak
  (no PA), average EIRP is **~−14 dBm (0.04 mW)** — **25,000× lower** than a home Wi-Fi router.
  Even with an optional +20 dBm PA at 1% duty cycle, average EIRP is ~25 mW (~40× lower than Wi-Fi).
- **Hardware safety:** Without a PA, even an accidental TX-to-RX coax connection puts −8 dBm into
  `XM655`, which cannot damage the RF-ADC. If you later add a +20 to +30 dBm PA, always keep a PIN
  limiter on RX, start loopback tests with ≥30–40 dB of SMA attenuation, and never run the PA into
  an open/unterminated port.
- **FCC compliance:** Stay strictly inside **5.725–5.850 GHz** (never drift into 5.25–5.725 GHz
  DFS/weather-radar bands). With no PA, average EIRP (~−14 dBm) and peak EIRP (+6 dBm) sit well
  below unlicensed **FCC Part 15.249** limits (50 mV/m @ 3 m ≈ −1 dBm avg / +19 dBm peak). For an
  optional 1 W (+30 dBm) long-range outdoor test later, file an **FCC Part 5 Experimental License /
  STA**.

## What changes in `radar-processor`

Surprisingly little — the signal processing chain and display were already designed for real
`cint16` AXI-Streams (`dataflow.md`, section 2.10):

| Area | Files | What changes |
| --- | --- | --- |
| **1. `ZCU208` platform** | `device/platform/` (new `zcu208/` target alongside `vck190`) | Vivado BD for `xczu48dr-2fsvg1517-e`: ZU+ PS (`4× A53`, `GEM3` RJ45), PL DDR4 (`ddr4_sdram_c1`) for `corner_turn`/`doppler`/`cfar`, `usp_rf_data_converter` (`RFDC`) IP (125 MS/s `cint16` streams), `CLK104` I2C/SPI control. PL kernel clock stays 250 MHz or 312.5 MHz. |
| **2. `rf_bridge` PL shim** | New `device/pl/rtl/rf_bridge/` + `interfaces/registers/rf_bridge.rdl` (~1–2k LUTs) | Bridges bursty `pulse_gen` ↔ continuous 125 MS/s `RFDC` DAC stream (outputs zeros between pulses, drives `TX_PA_EN` GPIO with programmable pre/post guard) and continuous `RFDC` ADC stream ↔ `combiner.in_r` (waits `RX_DELAY` samples from TX start to align range bin 0 to cable/converter latency; captures `MF_NRX = 4,608` samples/pulse; counts `RX_OVERFLOW` and `ADC_CLIP`). **Crucial:** paces `PRI` on the `RFDC` 125 MHz sample clock so pulse-to-pulse carrier phase is 100% coherent. |
| **3. `fe_mux` (optional)** | Shared with `seeker-radar-two-board-split.md` | If we build `fe_mux` at the same time, `FE_MUX.CTRL.SIM_MODE = 0` selects `rf_bridge` (LIVE) and `SIM_MODE = 1` selects Aurora Sim Link (or internal loopback) in the same bitstream. |
| **4. Parameters** | `common/radar_params.toml` | Set `RADAR_LAMBDA_M = 0.0518` (5.785 GHz) for the Sub-6 GHz build (software-only parameter — no PL relink needed!). Lower runtime PRIs in `device/ps/main.cpp` to e.g. **2.0 / 2.5 / 3.0 kHz** (velocity bins = **0.81 / 1.01 / 1.21 m/s**, resolving walkers, cars, and drones cleanly; unambiguous range ≥ 50 km). |
| **5. PS firmware** | `device/ps/main.cpp` | Initialize `CLK104` and `RFDC` (NCO = 5.785 GHz, 40× DDC/DUC, MTS in Phase 2); disable `scene_gen` writes and `chk_start()`; set `clutter_proc = FIXED` (ground tripod is stationary, zero-Doppler notch removes buildings/trees/TX leakage); fix beam to `(0°, 0°)` for Phase 1–2. |
| **6. Host display** | `host/radar_display.py`, `host/web/` | **Zero changes required.** Live range-Doppler map, range-time waterfall, CFAR detections, and tracks render real-world echoes immediately on `:5005`. |

**Watch-outs specific to real RF (things `scene_gen` never had to deal with):**
- **TX-to-RX direct leakage at range bin 0:** Even with 40 dB bistatic antenna isolation, the direct
  path creates a huge stationary echo at range bin 0–5 (and its matched-filter range sidelobes). The
  zero-Doppler clutter notch removes the stationary bin-0 peak in Doppler, and setting `CF_RMIN` /
  `RADAR_RX_DEAD` skips the first few bins if needed.
- **Range-zero calibration (`RX_DELAY`):** DAC + DUC + coax + LNA + DDC + ADC adds ~50–150 samples
  (~60–180 m) of fixed pipeline latency. Measure it once in Step 1 (coax loopback) and write it into
  `RF_BRIDGE.RX_DELAY` so bin 0 = 0.0 m at the antenna face.
- **Coherent carrier phase across PRIs:** The `RFDC` DAC NCO and ADC NCO must stay free-running and
  phase-locked to the same `CLK104` reference (never reset the NCO between pulses, and keep `PRI` an
  exact integer number of 125 MHz sample clocks). Otherwise stationary clutter smears across Doppler.
- **DC offset / LO leakage:** Direct RF sampling with a digital NCO has **no analog I/Q imbalance or
  analog LO leakage** — a major advantage of `ZCU208` over an analog zero-IF transceiver!

## Steps

Each step stands alone and has a clear hardware check before moving on.

### 1. Order `ZCU208` + Phase 1 RF hardware, and run out-of-the-box `XM650` / `XM655` RF loopback

- Order **1× AMD `ZCU208`** (`EK-U1-ZCU208-V1-G`; submit AMD End Use Statement immediately — lead
  time is typically 4–8 weeks, or check Mouser/Newark/Avnet stock) and the Phase 1 connectorized
  5.8 GHz RF parts (2× BPF, LNA, SMA attenuator kit, 2× 5.8 GHz patches or horns, SMA cables,
  tripod — **no PA needed**). Keep the antennas disconnected during Steps 1–2.
- Once `ZCU208` arrives, run AMD's stock RF Evaluation Tool on `XM650` (and then `XM655` with a
  30 dB SMA attenuator cable from DAC to ADC at 5.785 GHz) to verify `CLK104` lock, 5.000 GSPS
  40× DDC/DUC, NCO tuning, and clean SFDR/noise floor before writing any custom RTL.
- **Done when:** a 100 MHz chirp at 5.785 GHz loops from `XM655` DAC → 30 dB SMA attenuator →
  `XM655` ADC with clean spectrum and expected noise floor.

### 2. Port `radar-processor` to `ZCU208` + `rf_bridge` and verify coax-cable radar loopback

- Build the `ZCU208` Vivado platform (`device/platform/zcu208/`) and write `rf_bridge.sv` +
  `interfaces/registers/rf_bridge.rdl` with a Questa bench (`//device/pl/tb:rf_bridge_smoke`).
- Wire `pulse_gen` → `rf_bridge` → `RFDC` (DAC → coax + 30 dB pad + optional 10–30 m coax delay
  line → ADC) → `rf_bridge` → `combiner` → `mf` → `corner_turn` → `doppler` → `cfar`.
- Calibrate `RF_BRIDGE.RX_DELAY` so a short coax cable lands on range bin 0, then insert a 20 m
  coax spool (~13 m radar range at $v_p \approx 0.66c$) and verify a razor-sharp CFAR peak at the
  exact range bin and Doppler bin 0!
- **Done when:** `host/radar_display.py` shows a live, stable range-Doppler map from real `ZCU208`
  RF-DAC/RF-ADC hardware with 0 `RX_OVERFLOW`, 0 `ADC_CLIP`, and a stationary peak at the exact
  coax delay length.

### 3. Phase 1 over-the-air 1T1R ground demo (range-Doppler + tracking)

- **Connect the two antennas** (TX and RX, side by side with absorber baffle) and assemble the
  connectorized 5.8 GHz TX (BPF only) and RX (BPF → LNA → attenuator) chains on an aluminum plate
  on a tripod; confirm RX thermal noise sits at ~4–8 LSB rms with TX off and does not clip with TX
  on.
- Run indoors/outdoors (automatically inside Part 15.249 with no PA) with a person walking toward/
  away from the tripod (~25–70 m) or cars driving past in a parking lot (~50–150 m) at PRFs 2.0 /
  2.5 / 3.0 kHz.
- Record live telemetry (`radar_display.py --record`) and check SNR, range accuracy, Doppler
  velocity unfolding, and tracker lock on real moving targets.
- **Done when:** the web display tracks a walking person and a moving car live in range and radial
  velocity (unfolded across all 3 PRFs) with clean clutter suppression in the zero-Doppler notch.

### 4. Phase 2: expand to 1T4R 4-channel monopulse (azimuth + elevation angle)

- Build a simple **2×2 quadrant RX array** (four 5.8 GHz patch antennas or small horns on a flat
  backing plate, spaced ~1–2λ apart) feeding **4× identical RX chains** (limiter → BPF → LNA →
  4× matched connectorized SMA baluns on `XM655`'s Carlisle CoreHC2 differential ADC pairs).
- Enable **RFSoC Multi-Tile Sync (MTS)** in PS firmware (`XRFdc_MultiConverter_Sync` using `CLK104`
  SYSREF) so all 4 ADCs are phase-locked to sub-sample accuracy across boots.
- Measure a boresight corner reflector and load the 4 complex calibration weights into
  `COMBINER.W[0..3]` (`CTRL.APPLY`) so Σ peaks and ΔAz, ΔEl null on boresight.
- Verify monopulse bearing and elevation accuracy as a reflector/walker moves across ±15° of
  boresight, and watch real 3-D tracks appear in the browser!
- **Done when:** `combiner` + monopulse plot extraction reports real target azimuth and elevation
  within ~1–2° of ground truth across the antenna beamwidth.

### 5. Phase 3 (later): bridge to 16 GHz Ku-band and RogueBeam's phased-array panel

Once 1T4R monopulse works over the air at 5.8 GHz on `ZCU208`, moving to the real **16 GHz Ku-band**
radar changes **zero digital signal processing**:
- Retune `ZCU208`'s `RFDC` NCO from 5.785 GHz to a **2–4 GHz IF** (e.g., 3.0 GHz).
- Insert a **Ku-band (16 GHz) ↔ 3 GHz IF** up/downconverter module (shared ~13 GHz LO, 1 TX + 4 RX
  mixers + Ku-band BPFs) between `ZCU208` and a Ku-band antenna or RogueBeam's `colony` phased-array
  panel.
- Restore `RADAR_LAMBDA_M = 0.01875` and the 17.25 / 20 / 24 kHz PRFs, and connect `pulse_gen`'s
  beam slot to `daisy_master` (`seeker-radar-two-board-split.md`).

## What is proven, and what isn't

**Measured / verified:**
- `radar-processor` PL resource fit on ZU+ (`142.5k LUT / 278 BRAM36 / 1,032 DSP48E2`, 3-lane
  monopulse; `radar-processor-part-selection.md`) — ~34% LUT / 24% DSP on `ZCU208`.
- `ZCU208` hardware (`XCZU48DR`, 8× 5 GSPS 14-bit ADC, 8× 10 GSPS 14-bit DAC, `CLK104`, `XM650`,
  `XM655` 2-per-band balun split + CoreHC2 breakouts, PS+PL DDR4, `GEM3` RJ45, 4× SFP28) from AMD
  `UG1410` and `XMP462`.
- Existing `host/radar_display.py` and `host/web/` UDP `:5005` telemetry protocol.

**Not proven yet (verify in Steps 1–4):**
1. **`ZCU208` 5.8 GHz DAC output power and ADC SFDR in 3rd Nyquist (5.0 GSPS) vs. 1st Nyquist
   (10.0 GSPS DAC).** Verify on `XM655` in Step 1 before locking the exact PA driver gain.
2. **Bistatic antenna isolation & TX leakage sidelobes.** Actual isolation depends on horn/patch
   geometry and absorber placement; if bin-0 leakage still saturates the LNA/ADC, increase spacing,
   add a faster RX blanking switch after the limiter, or lower TX power.
3. **5.8 GHz ISM Wi-Fi interference outdoors.** 5.725–5.850 GHz carries 5 GHz Wi-Fi (channels
   149–165); pulsed radar's 64-pulse Doppler integration and CFAR tolerate occasional Wi-Fi bursts
   well, but confirm local spectrum occupancy with a quick `ZCU208` RX capture (or shift to a quieter
   sub-band / 3.5 GHz in the lab).
4. **`ZCU208` A53 per-look software time.** Estimated at ~6 ms/core across 2× A53 cores
   (`radar-processor-part-selection.md`); at 2–3 kHz ground-demo PRFs, a 3-CPI look is **~78 ms**
   (8× slower than the 9.58 ms airborne look), so A53 load will be <10% for the ground demo, and
   we can still benchmark full 104 Hz speed in coax loopback.

## Cost

Rough figures before quotes:

| Item | Phase | Qty | Rough cost |
| --- | --- | ---: | ---: |
| **AMD `ZCU208` Evaluation Kit** (`EK-U1-ZCU208-V1-G`, incl. `CLK104`, `XM650`, `XM655`) | Phase 1 | 1 | **$15,995** |
| 5.8 GHz TX chain (no PA): 5.8 GHz BPF + SMA jumper | Phase 1 | 1 set | ~$80–$150 |
| 5.8 GHz RX chain: BPF + LNA(s) + SMA attenuator kit (+ optional limiter) | Phase 1 | 1 set | ~$350–$700 |
| 5.8 GHz antennas (2× 14–15 dBi patches or WR-159 horns) + tripod + absorber + SMA cables | Phase 1 | 1 set | ~$300–$1,100 |
| **Phase 1 total (1T1R over-the-air range-Doppler, no PA)** | | | **~$16.7k–$17.9k** |
| **Phase 2 expansion (+3 RX chains for 4-ch monopulse):** 3× (BPF + LNA) + 4× matched 5.8 GHz SMA baluns + 4× compact 5.8 GHz RX patches/horns | Phase 2 | 1 set | **~$1,600–$2,800** |
| *Optional range extension (500 m+):* +20 to +30 dBm 5.8 GHz PA + fast RF blanking switch + RX PIN limiter(s) | Optional | 1 set | *~$500–$1,200* |
| *Budget alternative (if skipping `ZCU208`):* `ZCU102` (~$3.2k) + `AD9081-FMCA-EBZ` (~$2.8k) | Alt | 1 | *~$6,000 (+3–6 wks JESD bring-up)* |

*(Note: `ZCU208` is not a throwaway demo expense — it directly fulfills the Product board purchase
already planned in `seeker-radar-two-board-split.md`.)*

## Decisions for you

1. **Approve `ZCU208` (`$15,995`) as the real-RF demo board** (recommended — zero JESD204B, doubles
   as our HIL Product board), or evaluate the cheaper `ZCU102 + AD9081-FMCA-EBZ` (~$6k) path at the
   cost of 3–6 weeks of JESD204B/driver bring-up?
2. **Confirm 5.8 GHz ISM (5.725–5.850 GHz) as the Phase 1 band** (recommended — fits our full
   100 MHz chirp with zero matched-filter changes) and bistatic side-by-side antennas (no T/R
   switch)?
3. **No-PA Phase 1 confirmed** (recommended — ~70 m walker / ~150 m car range, zero ADC-damage
   risk, automatically Part 15.249 compliant), or add a +20/+30 dBm PA + FCC Part 5 experimental
   license up front for 500 m+ drone tests?
4. **Combine `rf_bridge` with `fe_mux` from `seeker-radar-two-board-split.md` from the start**
   (recommended — one `ZCU208` bitstream handles both real RF and two-board HIL via `SIM_MODE`), or
   build a minimal standalone `rf_bridge` first?
