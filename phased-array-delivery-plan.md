# Delivering the phased array: software, updates and calibration

Plan, 2026-11-20 (first draft 2026-10-14; RogueBeam plan of record). Covers how we hand over
the phased array panel and its control software, how we keep both up to date after delivery,
and how our software and calibration stay sealed inside the product.

## In one minute

- **The panel runs on its own.** It boots from its own flash memory, unlocks its own
  calibration, and waits for network commands. Customer computers need no RogueBeam software
  for the panel to operate.
- **One documented interface for everything.** The customer steers now, loads and runs timed
  schedules, reads status, and triggers updates over UDP (FlatBuffers). We supply a software kit
  (library, CLI tool, examples).
- **Signed and encrypted in hardware.** The controller chip is an AMD Zynq UltraScale+ ZU1CG
  with a dedicated security block. Every release is signed and encrypted; the chip verifies
  and decrypts each stage in hardware using keys burned into eFUSEs at our factory.
- **Calibration is sealed per panel.** Measured in our chamber, delivered signed and
  encrypted, and re-sealed by the panel using its own silicon-derived key (PUF). No shipped
  command can read it back.
- **Customer-pulled A/B updates with automatic rollback.** The customer stages release files on
  their own TFTP server and tells the panel to fetch them. The panel writes to the spare copy,
  reboots on trial, and rolls back automatically if self-test fails.
- **Unbrickable over the network.** A small, write-protected recovery program sits in the
  bottom 4 MB of flash and can always fetch and install a signed release.

## Context and what changed since October

Today's development board is loaded over a debug cable at every power-up, with nothing stored
on the board. A PC sends setup and calibration after every power-up using engineering
commands, the network address is hardcoded in firmware, and calibration is a placeholder with
ideal values.

Changes since the 2026-10-14 draft:

- **Controller chip decided:** AMD Zynq UltraScale+ ZU1CG (processor + FPGA + hardware security
  block).
- **Update transport:** Panel fetches releases from the customer's own TFTP file server.
- **Security model added:** Signing, encryption, and key ownership are specified.
- **Flash layout sized:** Production board carries 64 MB of flash (`Micron MT25QU512ABB8E12-0AAT`).
- **Bare-metal stays:** Panel firmware remains OS-free; Linux remains a future option outside
  this plan.

## The picture

```
 Customer site
 +-------------------------------------------------------------------+
 | Customer application   RogueBeam software kit   Update server     |
 | (decides where/when)   (library + CLI)          (TFTP)            |
 +-------------------------------------------------------------------+
             |                                         ^
             | steer · schedules · status · install    | panel fetches
             v                                         | release files
 +-------------------------------------------------------------------+
 | Phased array panel                                                |
 |                                                                   |
 |  Controller chip (AMD Zynq UltraScale+ ZU1CG)                     |
 |  +-------------------------------------------------------------+  |
 |  | Processor (bare-metal firmware)  |  FPGA (beam-steering)    |  |
 |  | network, PTP time, schedules,    |  phase/amp + cal tables  |  |
 |  | self-test, updates               |  (internal memory,       |  |
 |  |                                  |   sealed)                |  |
 |  +-------------------------------------------------------------+  |
 |  | Hardware security block (RSA-4096, AES-256-GCM, PUF, eFUSE) |  |
 |  +-------------------------------------------------------------+  |
 |          ^ load at power-on                   | settings out      |
 |          |                                    v                   |
 |  +------------------+               +--------------------------+  |
 |  | Flash (64 MB)    |               | Front-end chips          |  |
 |  | sealed SW & cal  |               | 4 elements each; current |  |
 |  +------------------+               | + next beam              |  |
 |                                     +--------------------------+  |
 +-------------------------------------------------------------------+
             ^
             | shared time (PTP grandmaster)
             |
     Customer time source
```

In our repositories, the panel firmware, FPGA design (`device/pl/daisy_master`), and software
kit all live in `colony`. The processor runs bare-metal firmware with no operating system to
keep start-up fast and timing predictable. Front-end chips and the FPGA lose state on power-off,
so anything that survives power cycles lives in flash.

## How the customer steers it

The customer sends short commands over the network. A schedule is a list of times (real clock
times or offsets from schedule start) and directions, with up to two beams per entry. The panel
holds 1,024 entries at a time and accepts appended entries while running, so a schedule can be
any length.

Example test schedule:

```csv
# seconds from start, beam 1 (θ, φ), beam 2 (θ, φ) in degrees
offset_s,theta1,phi1,theta2,phi2
0,0,0
0.2,0,120
0.4,0,240
0.6,15,0
…
1.8,-30,0,0,0
1.9,-27,0,0,0
```

What the customer can do:

- **Steer now:** Point one or two beams immediately, optionally holding for a set time before
  returning to the schedule.
- **Run schedules:** Load, start, append to, and stop a schedule.
- **Read status:** Check if a schedule is running, how many points fired or were late, and
  whether the clock is locked.
- **Read panel info:** Serial number, software versions, calibration ID and date, and self-test
  results.
- **Install updates:** Point the panel at a signed release file on their own TFTP server.

What the shipped panel blocks (engineering commands used in development are compiled out):

- Reading or writing FPGA internal memory or registers.
- Reading or writing front-end chip registers.
- Reading calibration in any form.
- Running unsigned software.

*Engineering note:* Commands are FlatBuffers binary messages over UDP. We publish the message
definitions so customers can write clients in any language; our Python kit is the reference
client. Every reply carries a protocol version, and a client stops on a version mismatch. On the
bench with ordinary NICs, point firing precision is ±10–20 µs; hardware-timestamping NICs
should bring this under 1 µs.

## Where each program lives

Visibility levels: **Customer** (owned by or visible to customer), **Supplied** (RogueBeam
binary; customer sees version and behavior), **Sealed** (encrypted; customer cannot read),
**Locked** (factory-set; immutable in field).

| Piece | What it does | Lives on | Visibility | How it changes |
| --- | --- | --- | --- | --- |
| **Boot ROM** | Built into silicon by AMD; starts chip and verifies Boot selector against eFUSE key fingerprint | Controller chip | Locked | Never |
| **Boot selector** | Reads boot record and picks Copy A, Copy B, or Recovery; falls back on failure | Flash, locked area | Locked | Factory only |
| **Boot record** (×2) | Tracks active copy, trial state, and remaining tries | Flash, own area | Supplied | Written by panel during updates |
| **Recovery program** | Minimal firmware with networking and updater (no steering); runs only if A and B fail | Flash, locked area | Locked | Factory only |
| **Panel software** (boot loader + FPGA design + firmware) | Day-to-day operation: networking, timing, schedules, steering, self-test, updates | Flash, two copies (A and B) | Supplied / Sealed | Release file fetched from customer TFTP server |
| **Calibration** (one per panel) | Per-element phase/amp corrections, front-end chip response, bias trims | Flash, own area; FPGA internal memory when running | Sealed (ID & date visible) | Calibration file from us after re-calibration |
| **Settings and fault log** | Network address, PTP settings, fault and restart history | Flash, own area | Customer | Through commands |
| **Panel identity** | Serial number and MAC address | Panel ID chip + ZU1CG unique ID | Locked (readable) | Factory only |
| **Software kit** | Library, CLI (`rb-update`), examples, interface docs | Customer computers | Customer | Versioned software release |
| **Update file server** | TFTP server holding customer-approved release and calibration files | Customer network | Customer (files sealed) | Customer-managed |
| **Time source** | Shared PTP clock for timed schedules | Customer network | Customer | Customer's choice |
| **Build & signing system** | Builds/tests releases; separate gated step signs and encrypts | RogueBeam (keys in HSM) | — | — |
| **Calibration station & archive** | Measures panels in chamber; stores calibration by serial number | RogueBeam | — | — |
| **Factory & service firmware** | Firmware with engineering commands for calibration and repair | RogueBeam | — | Pre-lockdown only, or signed time-limited service release |

*Engineering note:* Firmware checks the FPGA's register-layout fingerprint at start-up and
refuses to run against a mismatch. Bundling them in one release guarantees they always match.

## What happens at power-on

Each stage verifies the next before running it, starting in immutable AMD Boot ROM silicon:

```
power on
  Boot ROM (in silicon)    checks ──▶ boot selector
  boot selector            picks  ──▶ copy A, copy B, or recovery
  Boot ROM + security      checks and decrypts ──▶ boot loader, FPGA design, firmware
  firmware                 unlocks ──▶ calibration (this chip's own PUF key)
ready
```

1. **Boot ROM checks the boot selector:** Verifies signature against the eFUSE key fingerprint.
2. **Boot selector picks a copy:** Reads the boot record to pick Copy A or Copy B and check
   whether it is on trial.
3. **Chip loads, checks, and decrypts the copy:** Security block verifies signatures and
   decrypts boot loader, FPGA design, and firmware. On failure, falls back to the other copy,
   then Recovery.
4. **Firmware unlocks calibration:** Decrypts calibration using this chip's PUF key and checks
   that the embedded serial number matches this panel.
5. **Firmware configures hardware:** Loads calibration into FPGA internal memory, verifies
   checksums, configures front-end chips, and checks every chip chain responds.
6. **Panel joins network and PTP clock:** Status reports ready once self-test passes (marking a
   trial copy as good). Immediate steering works right away; timed schedules start once PTP
   locks.

*Engineering note:* Loading the ~10,500 calibration words into the FPGA takes under 1 ms.
Start-up time (expected to be a few seconds, not yet measured) will be dominated by flash reads
and PTP lock. Today a debug cable does steps 1–3 and a PC does steps 4–5 over the network;
moving all of this onto the panel is Phase 1.

## Signing, encryption and keys

- **Signing** proves RogueBeam built the file and prevents tampering (stops unauthorized code on
  our hardware).
- **Encryption** keeps the FPGA design and firmware unreadable on the customer's file server.

At the factory we burn our public root key fingerprint, the fleet encryption key, and two eFUSE
switches ("only run signed software", "only run encrypted software") into the chip.

| Key | Purpose | Where it lives | If lost | If leaked |
| --- | --- | --- | --- | --- |
| **Root key** | Approves signing key; used 1–2× in product life | Offline HSM + safe backup; fingerprint in eFUSE | Switch to spare root key (2 slots total) | Revoke and switch to spare (once only) |
| **Signing key** | Signs every release and calibration file | HSM, used only by release step | Issue new key from root key | Revoke via eFUSE and issue new key |
| **Fleet encryption key** | Encrypts every release | Burned into eFUSE wrapped by chip PUF key; backup in HSM | Cannot build readable releases; must back up | Future releases readable; cannot rotate in shipped panels |
| **Panel key** (1 per chip) | Seals that panel's calibration in flash | Derived inside silicon (PUF); never leaves chip | Reissue calibration from archive if chip fails | Cannot be extracted by software |

Key rules:

- **Build machines never hold keys:** They produce unsigned builds; a separate gated step signs
  and encrypts.
- **Key ceremony:** Keys are generated once in a recorded ceremony with documented backups and
  access controls.
- **Minimum-version eFUSE counter:** Incremented only for security fixes, so customers can
  otherwise roll back to earlier releases.

*Engineering note:* The ZU1CG security block checks RSA-4096 signatures with SHA-3 and decrypts
with AES-256-GCM. The fleet key is stored as an AMD "black key" (wrapped by the PUF). The chip
has two root-key slots with revoke fuses and a revocable signing-key ID. AMD's `bootgen` builds
the signed/encrypted image, and a no-fuse test mode lets us validate the flow before committing
silicon.

## Keeping calibration private

Calibration contains per-element phase/amplitude corrections, measured front-end chip response,
and bias trims. Today's development setup exposes it because a PC sends it over the network on
every boot and engineering commands can read FPGA tables back. The shipped design eliminates
both:

1. **Measured and archived at RogueBeam** by panel serial number.
2. **Delivered sealed:** Signed, encrypted with the fleet key, and bound to the panel's serial
   number.
3. **Re-sealed by the panel:** On install, re-encrypted with that chip's PUF key before writing
   to flash (a flash dump is useless on another board, even with the fleet key).
4. **Unlocked only inside the chip:** Decrypted straight into FPGA internal memory at boot;
   never crosses the network in plaintext.
5. **No read-back commands:** Shipped firmware omits all FPGA memory and front-end register
   read commands.
6. **No unsigned code & JTAG fused off:** Prevents dumping memory via custom firmware or debug
   ports.

Customers see only a calibration ID, date, pass/fail health check, and our factory test report
(beam patterns and pointing accuracy).

*Limits:* Encryption protects files, not physics—anyone can still measure radiated beams in
their own chamber. Extracting secrets directly from a fused ZU1CG would require a specialist
lab and destructive chip analysis.

*Engineering note:* Firmware seals/unseals calibration via AMD's security library using the PUF
key. Front-end bias trims are included in the calibration file because the chips are volatile.

## Updates

A release is a single signed, encrypted `.rbr` file (e.g., `rb-panel-1.4.0.rbr`) containing the
boot loader, FPGA design, panel firmware, and a manifest (version, supported hardware revisions,
expected calibration format, minimum version, release notes). FPGA and firmware are never
updated separately.

### Flash layout (64 MB `Micron MT25QU512`)

| Region | Size | Protection / Notes |
| --- | --- | --- |
| **Boot selector** | 1 MB | Locked (bottom 4 MB hardware write-protected by flash chip) |
| **Recovery** | 3 MB | Locked (bottom 4 MB hardware write-protected by flash chip) |
| **Boot record (×2)** | 128 KB | Active copy, trial flag, retry counter |
| **Calibration** | 1 MB | Sealed (PUF-encrypted); current + previous |
| **Settings & log** | 2.9 MB | Customer-visible config and fault log |
| **Copy A** | 28 MB | Running release (current release is ~4 MB, ~3 MB FPGA) |
| **Copy B** | 28 MB | Spare slot receiving next release |

### Installing a release

1. **Customer stages the file** on their TFTP server (e.g.,
   `tftp://10.0.5.2/rb-panel-1.4.0.rbr`).
2. **Operator triggers install** while panel is idle (no schedule running):
   `rb-update install tftp://10.0.5.2/rb-panel-1.4.0.rbr --panel 10.0.5.20`.
3. **Panel fetches into spare copy:** Running copy stays untouched. TFTP needs no auth because
   trust comes from the file's signature and encryption.
4. **Panel pre-checks the file:** Verifies signature, hardware revision compatibility, and
   minimum version before rebooting.
5. **Panel reboots on trial:** Hardware verifies and decrypts the new copy again at boot.
6. **Self-test decides:**
   - *Passes:* New copy becomes current; old copy stays as manual rollback fallback.
   - *Fails or hangs:* Watchdog reboots; boot selector returns to previous copy and reports the
     failure.

If both Copy A and Copy B ever become unusable, the locked Recovery program boots and provides
networked TFTP recovery.

**Calibration updates** use separate per-panel `.rbc` files (e.g., `cal-RB0042-20261014.rbc`)
installed the same way; the previous calibration is kept until the new one passes checks.

| Party | Responsibility |
| --- | --- |
| **RogueBeam** | Build, test, sign, and encrypt releases; publish release notes and compatibility; generate calibrations; hold keys and calibration archive |
| **Customer** | Run TFTP server; decide what to stage and when to install; keep software kit current |
| **Panel** | Reject unsigned files; never overwrite active copy; auto-rollback on failed trial |

*Engineering note:* Boot selector, boot record, and recovery program are based on AMD's
open-source Kria A/B design. The TFTP client runs in `lwIP` (with a copy in Recovery).

## From our factory to the customer

1. **Build and serialize:** Assemble panel and controller; program serial number and MAC into
   the panel ID chip.
2. **Calibrate:** Load factory firmware over debug cable, measure in chamber, archive
   calibration by serial number.
3. **Program:** Write boot selector, recovery, initial release, and calibration (panel re-seals
   with its PUF key).
4. **Lock:** Burn eFUSEs (key fingerprint, fleet key, signed+encrypted only, debug port off).
   Validate full flow in no-fuse test mode first, then lock a scrap board before production.
5. **Acceptance test:** Run using only the customer interface and kit—standard 20-second
   schedule (raster scan, sweep, 100 Hz split-beam burst, uneven dwells), beam pattern checks,
   and one update + forced rollback. Record in test report.
6. **Ship:** Panel, test report, software kit, interface doc, and release notes.
7. **In service:** Updates via `.rbr` files; re-calibration returns to RogueBeam (later
   potentially via signed, time-limited field service release). Returned units are diagnosed
   from fault logs since JTAG is fused off.

## Steps

### 1. Phase 1 — The panel starts itself

- Boot from flash instead of debug cable as a single boot image (AMD boot loader + PMU firmware +
  FPGA design + panel firmware).
- Move hardware setup and calibration loading from PC into firmware.
- Embed build version numbers in FPGA design and firmware.
- Store network address/settings in flash and give each panel a unique MAC.
- *Result:* Power it on and steer it.

### 2. Phase 2 — Product interface and software kit

- Separate customer commands from engineering commands; exclude engineering commands from
  production firmware.
- Complete panel info and health message (protocol version on replies is already done).
- Package installable software kit, interface doc, and examples.
- *Result:* Customer can begin integration; early units can ship with ideal calibration before
  Phase 4.

### 3. Phase 3 — Safe updates

- Implement boot selector, boot record, and recovery program (from AMD Kria reference).
- Add install command and `lwIP` TFTP fetch to firmware and recovery.
- Implement A/B copies, trial boot with watchdog, and automatic rollback.
- Define `.rbr` release format and manifest.
- *Result:* Delivered panels can be updated without site visits (tested on unlocked boards first).

### 4. Phase 4 — Signing, sealed calibration and lock-down

- Prove signing and encryption (`bootgen`) in ZU1CG no-fuse test mode.
- Run key ceremony, stand up HSM, and wire gated signing step into release pipeline.
- Finalize `.rbc` calibration format (including bias trims and measured front-end response)
  and PUF sealing.
- Stand up chamber calibration station and archive.
- Lock a scrap board and document factory locking procedure.
- *Result:* Calibrated panels ship locked with software and calibration protected.

### 5. Phase 5 — Acceptance and handover

- Run factory acceptance test using only the customer interface.
- Deliver test reports, documentation, and on-site integration support.

### Production controller board: checks before bring-up

The production board arrives in about a month with 64 MB of 1.8 V flash
(`Micron MT25QU512ABB8E12-0AAT`). Verify against schematics before bring-up:

- **32-bit flash boot straps:** Copy B starts at 36 MB; 24-bit mode only reaches 16 MB.
- **Flash reset tied to controller reset:** Prevents watchdog reboot during an erase from
  stalling boot for up to ~1 s (also test on dev board).
- **Flash write-protect pin:** Holds the bottom 4 MB (boot selector + recovery) immutable.
- **Ethernet wired to processor (PS), not FPGA (PL):** Keeps recovery program small and
  FPGA-free.
- **Panel ID chip:** Stores unique serial number and MAC across power-off.
- **Factory debug header:** Accessible before fusing off JTAG.

*Linux later:* Moving panel firmware to Linux is outside this plan and blocks nothing here. All
hardware trust, keys, boot selector, A/B layout, and `.rbr` framing sit below the OS; 28 MB slots
leave room for a lean Linux image later.

## Decisions needed

| Question | Options | Our recommendation |
| --- | --- | --- |
| **Time source** | Customer's PTP grandmaster vs. RogueBeam-supplied unit; required accuracy | Use customer's if hardware-timestamped; publish requirements and offer reference unit |
| **Who installs updates** | Customer self-service vs. RogueBeam remote/on-site | Customer self-service from their TFTP server, with RogueBeam on call |
| **Blocking old releases** | Never, every release, or security fixes only | Security fixes only (eFUSE counter has few steps; rollback is useful) |
| **Re-calibration** | Frequency and location (return to RogueBeam vs. field) | Return to RogueBeam initially; revisit field service once service data exists |
| **Network** | Isolated control network vs. shared network needing authenticated commands | Isolated network for first delivery (updates are signed either way) |
| **Support data** | Remote access vs. customer-exported logs | Customer downloads fault log and sends to us; no remote access needed |

## Glossary

- **FPGA / FPGA design:** Field-programmable gate array and its bitstream; runs beam-steering
  arithmetic and is loaded on every power-on.
- **Firmware:** Program running on the panel's processor.
- **Flash:** Non-volatile memory retaining contents across power-off.
- **Boot ROM:** Immutable AMD silicon code that runs first at power-on.
- **Boot loader:** Early-stage program loaded by Boot ROM that loads the rest of the image.
- **eFUSE:** One-time programmable chip fuses for key fingerprints, black keys, and lock bits.
- **PUF:** Physically unclonable function; silicon-derived key unique to each chip.
- **HSM (Hardware security module):** Dedicated device that holds signing keys and signs files
  without exposing keys.
- **Signed / Encrypted:** Signed = tamper-evident proof of RogueBeam origin; Encrypted =
  unreadable without the fleet/chip key.
- **TFTP:** Trivial File Transfer Protocol; simple unauthenticated network file fetch.
- **PTP:** Precision Time Protocol; network clock synchronization standard.
- **Watchdog:** Hardware timer that resets the processor if software hangs.
- **A/B copies:** Dual firmware/FPGA slots so updates never overwrite the running image.
