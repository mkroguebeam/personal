# CI, builds and the lab for a team of 50

Proposal, 2026-12-10 (revised 2026-12-11: HIL for every project and board, a fleet of lab
machines, reserving a bench, what is not proven yet, cost; `rb-dev` and the
certificates explained). Once agreed, its steps become rows in the CI plan tracker.

## In one minute

- **Everyone runs the same commands from their own Linux or WSL machine.**
  `bazel test --config=hpc ...` runs simulations, Vivado builds and hardware tests on shared
  machines and brings the results back. Nobody needs Vivado, Questa, a license or a board on
  their desk to build, simulate or test.
- **Three kinds of machines, each grown by its own measure:**
  - *Runners* take GitHub's jobs. They only start the work and write the report, so they are
    small; add one when pull requests wait to start.
  - *Cluster nodes* (`rbe.corp`, today hpc-eda-01) run Questa, Vivado and Genus. Memory runs
    out first; add RAM or a node when the queue says so.
  - *Lab machines* (rb-lab-01, later a fleet) hold the benches of every product. They are small,
    all alike, and only do lab work; add one per shelf of about 4–8 benches.
- **One queue for everything scarce.** Buildbarn's scheduler hands out simulation slots, Vivado
  slots, the Genus slot and benches, fairly per person. CI waits in the same queue as people.
- **A bench is a slot in that queue.** A bench is the boards one test needs, wired up on a lab
  machine. Any project's HIL test asks for a kind of bench (`vck190`, `panel-lab`, ...) and runs
  on whichever one of that kind is free. Someone who wants a bench for an afternoon (hardware
  manager, ILA, UART) leases it, which takes it out of the queue until they hand it back.
- **In the end, one cache that only the cluster writes.** `(cached) PASSED` keeps meaning "the
  server ran it", for builds and hardware tests too.
- **Buy on numbers.** The status site shows how long people wait for each kind of slot. Each
  purchase below names the number that triggers it.

## Today

| Machine                                                                      | Does                                                                                                                                                              | Limit                                                                                                            |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| rb-lab-01.corp (also matt-desktop.corp): 16 cores, 30 GB                     | both GitHub runners (only one may run Vivado), the node-locked Vivado, the bazel-remote cache, the status, docs and artifact sites, the nightly timer; the VCK190 | CI's 20 GB cap has been reached, with 7 processes killed at the cap since 2026-11-19; one Vivado build at a time |
| hpc-eda-01.corp (also rbe.corp): 32 cores, 60 GB, shared with Virtuoso users | Buildbarn: cache, scheduler, Questa pool (3 at once, 16 GB cap), Genus pool (1 at once, 16 GB cap)                                                                | the two pools' caps already add up to 32 GB; 41 GB was free on 2026-12-10                                        |
| desktops                                                                     | `bazel test --config=hpc` for Questa                                                                                                                              | a bitstream that isn't in the cache can only be built on rb-lab-01                                               |

HIL today is by hand, one script per project, and none of it is in CI:

- radar-processor on the VCK190: `bazel run //device:run_jtag`, the display, and `host/sweep.py`.
- colony on the Arty Z7 and ZUBoard: the boards' JTAG loads, then `host/scripts/steer_sweep.py`,
  `schedule_append.py` and `fem_fault.py`, which already exit 1 on a failure.

## The picture

```
 desktops (Linux, WSL)                         GitHub
 bazel test --config=hpc ...                   pull requests, merges, nightly
      |                                              |
      |                                              v
      |                                  +------------------------+
      |                                  | runners                |
      |                                  | start the work, report |
      |                                  +------------------------+
      |                                              |
      v                                              v
 +----------------------------------------------------------------+
 | rbe.corp: one cache, one queue (fair per person; CI is people) |
 +----------------------------------------------------------------+
      |                |                 |                  |
      v                v                 v                  v
   questa           vivado            cadence           hil-<kind>
   cluster nodes    cluster nodes     cluster node      benches on lab machines
   (hpc-eda-01,     (16 GB a job)     (Genus)           (rb-lab-01, ...)
    -02, ...)
```

## Where each kind of work runs

| Work                                        | From your desktop                                                                             | In CI                                 | Runs on                                             |
| ------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------- |
| Software build and tests                    | `bazel test //...`                                                                            | the same                              | your machine or the runner, reusing the cache       |
| Questa simulation                           | `bazel test --config=hpc //device/pl/tb:quick`                                                | the same                              | questa pool                                         |
| Waves                                       | `--config=waves`, then Visualizer on your machine                                             | kept for failures                     | your machine (needs the `/cluster/tools` mount)     |
| Vivado build: bitstream, link, OOC, IP libs | `bazel build --config=hpc //device:boot_bin` (from step 1)                                    | the same (from step 2)                | vivado pool                                         |
| Vivado GUI: IP settings, a routed design    | decision 2 below                                                                              | none                                  | a cluster node by remote desktop                    |
| Genus                                       | `bazel build --config=hpc //tech:sync_synth`                                                  | the same                              | cadence pool                                        |
| Hardware manager, ILA, UART, JTAG debugging | lease a bench, then connect to its lab machine                                                | none                                  | the lab machine                                     |
| HIL test, any project                       | `bazel test --config=hpc //<package>:<test>`, e.g. radar's `//device/hil:smoke` (from step 6) | nightly and main; pull requests later | the `hil-<kind>` pool, on a free bench of that kind |

## Who waits for what

Buildbarn never stops a running job to make room. So the rules decide who goes next:

- **The next free slot goes to whoever has the fewest running**: per person first (from step
  3), then per Bazel run. For example, Alice starts a 60-bench regress and takes all 3 Questa
  slots. Bob then starts one bench. His starts when the first of Alice's finishes, not after
  all 60.
- **CI counts as people.** Each runner has its own identity, so three pull requests share the
  slots like three people.
- **The nightly leaves one slot of each pool free** (Bazel's `--jobs`). Then a pull request
  during the nightly never waits behind a 30-minute matched-filter simulation. This is
  today's open question. With 3 Questa slots it adds about 1.5 hours to the radar nightly, and
  less as the pool grows.
- **The pools never use every seat.** One stays free for people's GUIs, as Questa's pool does
  today.
- **Long benches stay in the nightly** (radar's mf rows, about 30 minutes each).
- **A bench runs one test at a time, or belongs to one person.** A lease takes a bench out of
  the queue, but never stops a running test. Leases have a maximum (proposal: 4 hours) and end
  by 00:00. In working hours, a lease can't take the last free bench of a kind that pull
  requests test on ("Reserving a bench for debugging", below).
- **Projects share a kind fairly.** If colony and atlas_digital both test on `panel-lab`, their
  tests queue for the same benches under the same rules as everyone else.

When to add capacity: when the wait below holds for a week of working hours.

| Shared thing   | Where you see the wait                  | Add when                                                                                                               | What to add                                                                                           |
| -------------- | --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| GitHub runners | the PR check says "Queued"              | 1 PR in 10 waits more than 2 min to start                                                                              | a runner                                                                                              |
| Questa slots   | the queue page (step 3)                 | 1 run in 10 waits more than 10 min                                                                                     | cores, if the seats aren't all in use                                                                 |
| Vivado slots   | the queue page                          | 1 run in 10 waits more than 15 min                                                                                     | a slot, which takes 16 GB of RAM                                                                      |
| Cluster memory | the pools' caps, jobs killed            | any job killed at a cap, or a peak above 85% of a cap                                                                  | RAM, or a node                                                                                        |
| Benches        | the queue page, per kind; `rb-lab list` | a lease of that kind waits half a day; a nightly's HIL waits; or people hold the kind more than half its working hours | a bench of that kind (or a desk bench, if it's people who wait), plus a lab machine every 4–8 benches |

## HIL (hardware in the loop)

HIL spans several projects and several kinds of board, and some tests need more than one board
wired together (a controller driving a panel of FEMs, say). So the unit the queue hands out is a
**bench**, not a board.

### Benches and kinds

- **A bench** is everything one test needs, set up and wired: one or more boards, their JTAG
  and UART cables, their network ports and their power outlets, all on one lab machine.
- **A kind** is what a test asks for. Benches of one kind are interchangeable. Each kind is a
  pool in the queue, `hil-<kind>`, and a test runs on whichever bench of that kind is free.
- **One list of every bench, in infra:** `lab/benches.toml`, like `projects.toml`. Adding a
  bench is a pull request to infra and a rerun of the lab machine's setup script. For example:

```toml
[[bench]]
name = "vck190-1"
kind = "vck190"
lab = "rb-lab-01.corp"
power = "pdu-1:3"                       # outlet on the networked power switch

[[bench.board]]
name = "vck190"
jtag = "622314160492"                   # JTAG cable serial: picks this board on the hw_server
uart = ["if01-port0"]                   # /dev/serial/by-id/usb-Xilinx_VCK190_622314160492-<..>
net = { port = "enp5s0", host = "10.0.0.1/24", board = "10.0.0.2" }
```

The kinds below are a first guess, to correct:

| Kind          | Boards                                                                       | Projects                                      | First tests                                            |
| ------------- | ---------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------ |
| `vck190`      | VCK190                                                                       | radar-processor                               | smoke (load, run 2,000 looks), `pd_vs_velocity` sweep  |
| `arty-z7`     | Arty Z7                                                                      | colony                                        | load, then `debug_client link` reads the bitstream ID  |
| `zuboard-1cg` | ZUBoard 1CG                                                                  | colony                                        | the same                                               |
| `panel-lab`   | colony's controller and the lab panel's FEMs                                 | colony; atlas_digital and multichip-sim later | `steer_sweep.py`, `schedule_append.py`, `fem_fault.py` |
| later         | the custom radar board, the production panel board, atlas's Cmod S7 emulator | their projects                                | as each board arrives                                  |

### What is written once, and what each project writes

Written once, in rtl-lib beside `questa_test` (every product already pins rtl-lib; decision 6):

- **A `hil_test` Bazel rule:** `hil_test(name, kind, image, test, timeout)`. It is tagged `hil`
  (so `//...` skips it unless asked) and sets the exec property `pool=hil-<kind>`. It depends on
  the image target, so the bitstream or BOOT.BIN comes from the cache or the vivado pool, never
  from someone's disk.
- **A harness, a Python library, for the parts every bench needs:**
  - read the bench it was given (the worker passes the bench's `benches.toml` entry);
  - power-cycle it;
  - load an image over JTAG on a given cable. This generalizes radar's `run_jtag.tcl` and
    colony's `load.tcl`, which both already pick a board by its cable;
  - record every UART to a file, and wait for a line, with a time limit;
  - run a host program inside the bench's network (radar's display and `sweep.py`, colony's
    `debug_client`);
  - save logs, recordings and plots, which the status site shows like a simulation's waves.
- **"Bench fault" is not a test failure.** If the harness can't reach the bench (a cable gone, a
  board that doesn't answer after a power cycle), the result says "bench fault", not FAILED.
  That bench is drained, the lab's Slack channel hears, and the test waits for another bench of
  its kind. One broken board doesn't turn every project's CI red.

Each project writes only its tests: what to load, what to run, and what passes. Mostly it wraps
the scripts it already has.

**Cache rule, as for simulations.** On a pull request or main, a pass is reused while the image
and the test are unchanged, so a docs PR never touches a bench. The nightly always reruns them
(it already uses `--nocache_test_results`), so a bench that goes bad shows up the next morning.

### The lab machines

`lab/setup_lab.sh` (infra) sets up every bench `benches.toml` puts on that machine:

- **Fixed device names** for each board's USB devices, from their serials (udev):
  `/dev/rb/<bench>/<board>-uart0`. A test never guesses which `ttyUSB` is which.
- **Its own network namespace** holding the bench's network ports. Boards keep their fixed
  addresses (the radar is always 10.0.0.2), so several benches of one kind can share a machine.
  It also keeps hw_server's discovery broadcasts off the boards' links (radar's NOTES.md: they
  upset the board's lwIP).
- **A Buildbarn worker with one slot** for each bench, in pool `hil-<kind>`.
- **One hw_server for the machine at first**, shared by its benches. A test picks its board by
  cable serial. Later (leases part 2, step 6) it becomes one hw_server per bench, on its own
  port, which can open only that bench's USB devices. That is what keeps a person on one bench
  away from the others ("Reserving a bench", below). Still to check: that hw_server can be
  limited this way.

A lab machine needs the AMD programming tools (hw_server and xsdb, from the free Lab Edition:
programming needs no license), Python, and any other programmer a kind needs. It needs little
memory.

### A fleet of lab machines

With several products, each with its own boards and board revisions, the lab becomes a fleet:
many benches, on many lab machines, in more than one room. The design above already allows for
that. The queue doesn't care which machine a bench is on, and `benches.toml` says where each one
is. What the fleet adds:

**What fills a lab machine.** USB ports are rarely what runs out first:

| Limit                       | Why                                                                                                                                                                | What raises it                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| The USB controller          | hubs add ports, but every device behind them shares one controller, and a controller can only track so many devices. A VCK190's quad JTAG/UART chip counts as four | a PCIe USB card with one controller per port                                                             |
| Network ports               | each bench with Ethernet needs a link of its own                                                                                                                   | a managed switch: one trunk cable to the lab machine, each bench on its own VLAN, one namespace per VLAN |
| Cable reach and room        | boards sit next to what they drive (a panel, RF gear), often in another room                                                                                       | a small lab machine on each shelf or in each room                                                        |
| What one machine takes down | a reboot or a dead machine stops every bench on it                                                                                                                 | benches of one kind spread over two machines                                                             |

Rule of thumb: one lab machine for each shelf of about 4–8 benches.

**Lab machines are all the same, and only do lab work.**
- **Hardware:** a small PC (8 cores, 16 GB), a PCIe USB card, powered hubs that can switch
  each port's power (`uhubctl`), a network port to the bench switch, and outlets on a networked
  power switch.
- **Setup:** `lab/setup_lab.sh` turns any of them into a lab machine. Replacing a dead one means
  setting up a new one and changing `lab =` for its benches.
- **No other work:** no CI runners, no sites, no caches. Today rb-lab-01 is both the build
  machine and the only lab machine (decision 8).

**`benches.toml` is the fleet's inventory.**
- **Each board has a serial, a revision and a location.** A kind names a revision when it
  matters (`radar-board-revb`), so a test never runs on a board it wasn't written for.
- **Moving a bench** is a one-line change and a rerun of `setup_lab.sh` on both machines.
- **Retiring a bench:** delete its entry. Its worker goes away and its tests go to the others of
  its kind.

**A fleet page on the status site**, which shows for every bench:
- its kind, machine and location;
- who holds it;
- its recent passes, failures and bench faults;
- how many benches of each kind are working right now.

A bench that keeps faulting gets fixed or retired. A kind with no working bench tells its
projects' Slack channels.

**The fault ladder.** When a bench stops answering, the harness tries these in order before it
reports a bench fault:
1. reset over JTAG;
2. power-cycle the board's outlet;
3. power-cycle its USB port, which fixes most hung JTAG/UART chips.

### Reserving a bench for debugging

Sometimes a person needs a bench to themselves for hours: the hardware manager and an ILA,
stepping the A72 in xsdb, a debug image, a probe on a pin. A queue that hands a bench to the
next test every few minutes can't allow that on its own. The rules below let reservations and
the queue live side by side.

They are built in two parts (step 6). Part 1 is the lease, the clean-up and the limits. Part 2
adds the private queue of one (`rb-lab test`) and locks other people out of a leased bench. It
waits until people ask for it.

**A bench has one owner at a time: the queue, or one person.** `rb-lab`'s lease service on each
lab machine is the only thing that moves a bench between the two. The fleet page always shows
which owner has it. A test never runs on a bench a person holds, and a person never touches a
bench the queue holds.

```
rb-lab list                              # every bench: kind, owner, until when
rb-lab lease vck190-1 --hours 3          # that bench, as soon as its running test ends
rb-lab lease --kind vck190 --hours 3     # any bench of that kind
rb-lab extend vck190-1 --hours 1         # only while nobody is waiting for that kind
rb-lab release vck190-1
```

**How a lease takes a bench from the queue, and gives it back:**

1. **Start.** The bench's worker stops taking new tests (Buildbarn's drain call, which our
   config already allows). A running test is never stopped: the lease starts when it ends, at
   the latest after the test's time limit. Other tests of that kind go to the kind's other
   benches, or wait.
2. **During.** The bench becomes a private queue of one. Its worker re-registers under the
   bench's own name, so only tests sent to that bench by name land there. The holder can run
   the project's own HIL tests on it, with their own image, through the same harness. For
   example, `rb-lab test vck190-1 //device/hil:smoke` sends the smoke test to vck190-1 alone.
3. **End.** Before the queue sees the bench again, it is cleaned up:
   - the boards are power-cycled;
   - main's last passing image for that kind is loaded;
   - the kind's smoke test runs.

   If the smoke test passes, the bench goes back in the queue. If not, it's a bench fault: the
   bench stays drained, and Slack hears, naming the last holder. A debug image or a moved wire
   never leaks into CI's next result.

**Limits that keep CI and other people moving:**

- **Leases end.** Proposal: at most 4 hours, extendable while nobody is waiting for the kind.
  The holder gets a warning 15 minutes before the end (Slack and the console). At the end their
  access is cut and the clean-up runs.
- **Night belongs to the queue.** Leases end by 00:00, so the nightlies get the benches. An
  overnight lease (a soak test, say) takes `--overnight` and is announced in the channels of
  the projects that test on that kind. That night, the kind's tests run on its other benches,
  or wait.
- **CI keeps a floor.** In working hours, a lease can't take the last free bench of a kind
  that pull requests test on, so merges never stall on a lease. The person waits for the next
  free bench instead. A kind with a single bench can be leased; its tests wait, and they are
  not in pull request checks (two benches first).
- **Nothing is preempted, by tests or by people.** A lease waits for one test at most. A test
  waits for a lease at most the lease's length.

**Only the holder can reach the bench.** Each bench's USB devices belong to a group of their
own, and each bench has its own hw_server, on its own port, that can open only those devices.
During a lease, the holder is in that group and the worker isn't. At the end, the group is
switched back, and anything still connected drops. While you hold a bench:

- **Hardware manager, ILA:** Vivado Lab Edition on your desktop (free, no license): Open
  Target, remote server `rb-lab-01.corp:<port>`. `rb-lab lease` prints the port. Or run it on
  the lab machine over `ssh -X`.
- **UART:** `rb-lab console vck190-1 [board]`. Every UART is also logged to a file the whole
  time, so a crash you weren't watching is in the log.
- **Load an image:** `rb-lab load vck190-1 //device:boot_bin` builds your branch's image on the
  cluster and loads it. A file works too.
- **Power:** `rb-lab power vck190-1 cycle`.
- **Host programs** (the radar display, colony's `debug_client`): `rb-lab shell vck190-1` opens a
  shell on the lab machine, inside the bench's network. A web page, like the radar display,
  opens in your browser.

**Later, when people often want the same kind** (see "Later"):

- **Bookings ahead:** `rb-lab book --kind vck190 --at 14:00 --hours 3`. The bench drains early,
  by the length of the kind's longest test, so it's free at 14:00.
- **A waiting list per kind**, first come first served. Slack tells you when a bench is yours,
  and you have 15 minutes to take it.
- **Desk benches:** a bench of a kind that is never in the queue, for leasing only. It needs no
  clean-up for CI.

### HIL in CI

Each project's `ci.toml` gets a `hil` phase for its tests tagged `hil`:

- **Nightly:** after the phase that builds its images, so it tests what that nightly built.
  Projects on different kinds run at the same time.
- **main:** the same tests, reused from the cache unless the image or the test changed.
- **Pull requests:** per kind, once there are two benches of that kind, so one broken bench
  can't block every merge.

## Machines and memory

### What the big jobs use (measured)

| Job                                       | Peak memory                     | Time                   | Measured                      |
| ----------------------------------------- | ------------------------------- | ---------------------- | ----------------------------- |
| radar VCK190 link (v++, 4 synthesis jobs) | 14.0–14.3 GB                    | 18–19 min              | rb-lab-01, 2026-11-16, 3 runs |
| radar OOC, 7 kernels                      | 15.2 GB                         | 11 min                 | rb-lab-01, 2026-11-16         |
| colony Arty / ZU1CG bitstream             | not measured                    | about 3 min            | rb-lab-01                     |
| radar AMD IP simulation libraries (all 4) | small                           | about 20 s             | rb-lab-01, 2026-12-10         |
| Questa bench                              | most under 1 GB; at most 4.9 GB | seconds to 30 min (mf) | hpc-eda-01                    |
| idle Bazel servers                        | 5.5 GB together                 |                        | the 2026-11-16 crash          |

The uncapped v++ link once started 26 Vivado processes and took the whole machine down. Every
Vivado job must have job caps and a memory cap, wherever it runs.

### Do we need more RAM?

- **rb-lab-01 (30 GB): not if steps 1 and 2 happen soon.** Today it is the limit: CI's 20 GB cap
  is reached and processes get killed. But steps 1 and 2 move its biggest jobs to the cluster,
  and the runners left behind are small. If step 2 slips past January, 64 GB is a cheap
  stopgap: the cap goes to about 48 GB.
- **hpc-eda-01 (60 GB, shared): yes, before the vivado pool runs more than one job at a time.**
  The Questa and Genus caps add up to 32 GB, and a Vivado slot adds 16–20 GB. That is more than
  is free next to the Virtuoso users (41 GB on 2026-12-10). Either add RAM there (check the free
  slots with `sudo dmidecode -t memory`), or add a node for the pools (decision 1).
- **Buy memory, not cores.** Per slot: 16 GB for a large Vivado job, 5 GB for a Questa slot,
  16 GB for Genus, plus room for the operating system and file cache.

### Sizing for 50

Assumption, to correct: about 20 people on RTL and FPGA, 5 on chips, and the rest on software.

- **Runners:** about 100–150 pull request runs a day. Most take a few minutes once the heavy
  work is remote. Four runners keep the wait to start near zero. They fit on rb-lab-01 after
  step 2 at about 5 GB each (to be measured).
- **Cluster:** a busy hour might be 6 link-sized Vivado builds, 10 simulations and 1 Genus run:
  6 × 16 + 10 × 5 + 16 = 162 GB and about 50 cores. One node with 64 cores and 256 GB covers
  that. A second node comes later, for growth and so one failure doesn't stop all
  simulation. The number of seats bounds how many run at once anyway.
- **Lab, per kind:** two benches of a kind that pull requests test on (so one can be broken),
  one of any other kind, plus one for every three people who work on that kind daily. One lab
  machine for each shelf of about 4–8 benches, with each kind spread over at least two machines
  once it has two benches.

## Steps

Each step stands alone and has a short test. Steps 3 and 4 can run alongside 1 and 2.

### 1. Vivado on the cluster (this week, once the license works there)

- **Memory first:** start the pool at 1 job, capped at 20 GB and 8 cores, at the same low CPU
  priority as the other pools. Grow it only after decision 1.
- **No path changes in the repos:** on hpc-eda-01, `/opt/Xilinx/2026.1` becomes a link to
  `/cluster/tools/xilinx/2026.1`, and `/opt/Xilinx/Xilinx.lic` names the license server. Then
  rtl-lib's `vivado_build.sh` and radar's `vitis_step.sh` find Vivado where they look today.
  colony and radar both use 2026.1, which the cluster has.
- **setup_hpc.sh:** a `colony-rbe-runner-vivado` service and a `vivado` pool in
  `worker.jsonnet`, as for `cadence`.
- **Repos:** drop `no-remote-exec` from radar's `amd_ip.bzl` and `vitis.bzl` and from rtl-lib's
  Vivado rules. Set `pool=vivado` on those actions, and add `build:hpc --strategy=...=remote`
  lines as Genus has.
- **Expect a day of sandbox fixes.** The runner is fenced: no home directories, a read-only
  system, its own `/tmp`. Moving Vivado into Bazel's sandbox took several fixes (`USER` unset,
  Vitis ignoring `HOME`, `settings64.sh` pointing into `/home/matt`), and this fence is tighter.
- **Done when:** on a desktop without Vivado, `bazel build --config=hpc //device:boot_bin`
  (radar) returns BOOT.BIN, with the same utilization and WNS as rb-lab-01's build. With the
  same inputs Vivado gave identical results three times.
- **Smallest test:** radar's IP simulation libraries (about 20 s), then colony's Arty bitstream
  (about 3 min), with the same timing as its build on rb-lab-01.

### 2. CI builds on the cluster; every runner is the same

- **Repos:** the phases that run Vivado use `--config=hpc`. The kit drops the `vivado` runner
  label (kit 2.3). The vivado pool makes the IP libraries, not the software phase (as decided on
  2026-12-10).
- **rb-lab-01:** the cap is resized for small jobs, and a third runner is added (a fourth after
  measuring).
- **Done when:** colony's and radar's Vivado jobs run at the same time, an RTL pull request to
  radar finishes in under 10 minutes during the nightly, and nothing is killed at the cap on
  rb-lab-01 for two weeks.

### 3. A certificate per person, a fair share per person, and a queue page

A certificate is an ID file on your machine, like an SSH key: Bazel shows it on every connection
to rbe.corp, so the server knows who is asking. The certificate authority (CA) is the one key
that signs them; the server trusts any certificate it signed. People set it up once and never
see it again: no passwords, no logins.

- **The CA (`setup_hpc.sh`, once):** a signing key on hpc-eda-01, and `rb-sign`, which signs a
  certificate in the name of whoever reached it over SSH. Each person's SSH login on hpc-eda-01
  allows only `rb-sign`, no shell. The signing key never leaves hpc-eda-01.
- **On each desktop (`rb-dev cert`, once at onboarding):** makes a key, gets it signed over the
  person's existing SSH login, and writes the two `user.bazelrc` lines. The certificate is valid
  for 2 years. `rb-dev doctor` warns a month before it expires.
- **Runners:** each gets its own certificate, from `setup_host.sh`. Lab machines' workers too.
- **Port 8980** requires a certificate, from the office and the VPN alike.
- **Scheduler:** fair by person (the certificate's name), then by Bazel run.
- **Nightly:** `--jobs` leaves one slot in each pool.
- **Status site:** a queue page listing what runs and what waits, per pool (benches per kind)
  and per person, with the 90th-percentile wait over the last 7 days.
- **Check first:** that our pinned Buildbarn takes client certificates, can use the
  certificate's name for fairness, and can refuse a withdrawn certificate (someone who left).
  If it can't refuse one, use 7-day certificates that `rb-dev` renews quietly.
- **Done when:** a new person runs `rb-dev cert` and their next `--config=hpc` run works with
  nothing else to do; two people starting a regress at once each get half the slots, and the
  queue page shows both names; a request without a certificate is refused.

### 4. Desktop setup for Linux and WSL

`rb-dev` is a command we write, in infra, for people's desktops, as `rb-ci` is for CI. It has
two subcommands: `cert` (step 3) and `doctor`.

- **`rb-dev doctor`** checks each of these and prints the fix:
  - bazelisk is installed;
  - the cache and rbe.corp answer, with your certificate, and it isn't about to expire;
  - `/cluster/tools` is mounted (for waves);
  - on WSL: the checkout is on the Linux disk, not under `/mnt/c` (Bazel is much slower there);
    systemd is on; `.wslconfig` gives WSL at least 16 GB.

  For example:
  ```
  bazelisk ............ ok
  rbe.corp ............ ok (certificate: alice, until 2028-12-11)
  /cluster/tools ...... not mounted: sudo mount /cluster/tools (line for /etc/fstab: ...)
  checkout ............ under /mnt/c: move it to ~/work, Bazel is much slower here
  ```
- **One page, "Run it from your desktop":** the table above, with the commands.
- **The nightly onboarding check** runs `rb-dev doctor` too.
- **Done when:** someone on a fresh WSL install runs a Questa bench, builds a bitstream and
  opens its waves in their first hour, without help.

### 5. The HIL harness, and the first bench by hand

- **First, a one-day spike on rb-lab-01 with the VCK190**, for the three things the design
  assumes but nobody has tried ("What is not proven yet", below):
  - can a bench fault send the test back to the queue?
  - can one worker be drained, and brought back under another name?
  - can an hw_server be limited to one bench's cables?

  Write down what worked. Change steps 5 and 6 to match before building them.
- **rtl-lib (a minor version):** the `hil_test` rule and the harness.
- **infra:** `lab/benches.toml` with `vck190-1`, and `lab/setup_lab.sh` (device names, the
  bench's network namespace).
- **radar-processor:** `//device/hil:smoke` (load, wait for link-up and self-check on the UART,
  run the default scene for 2,000 looks; passes with 0 lost looks, 0 late pulses, the self-check
  within its limits, 104 ± 1 looks a second) and `//device/hil:pd_velocity` (the
  `pd_vs_velocity` sweep; passes with Pd ≥ 0.99 at every scored velocity).
- **Done when**, on rb-lab-01:
  - `bazel test //device/hil:smoke` passes on main's image;
  - it fails with a one-line reason on an image whose self-check fails;
  - it says "bench fault", not FAILED, with the JTAG cable unplugged.
- **Smallest test:** smoke only, about a minute of bench time.

### 6. Benches in the queue, from any desktop and in CI

- **On rb-lab-01:**
  - a Buildbarn worker per bench;
  - a networked power switch;
  - the scheduler's worker port, on localhost today, opens to the lab and cluster machines only.
- **Leases, part 1** (as in "Reserving a bench for debugging"):
  - `rb-lab` list, lease, extend, release, load, console, power and shell;
  - the clean-up before a bench goes back;
  - the time limit, the CI floor and the end-by-midnight rule.
- **The lab's Slack channel** hears about bench faults.
- **CI:** the kit's `hil` phase; radar's nightly and main run it.
- **Done when:**
  - from a desktop, `bazel test --config=hpc //device/hil:smoke` passes, and the nightly's HIL
    result is on the status site;
  - a lease asked for during a test starts when that test ends, and the test passes;
  - while the bench is leased, tests of its kind wait;
  - after release with a broken image left loaded, the clean-up reloads main's image and the
    bench goes back in the queue; with a board unplugged, it stays drained and Slack hears;
  - with the bench powered off, the result is "bench fault", not FAILED.
- **Leases, part 2, when people ask for it** (the lease service is the biggest piece of new
  software in this plan, so it grows only as it's used):
  - the private queue of one, and `rb-lab test`;
  - one hw_server per bench, and device groups so only the holder can reach the bench. Until
    then, the bench's owner is shown on the fleet page and nobody else touches it, by rule;
  - done when: `rb-lab test` runs the holder's test on their bench, someone else's hardware
    manager can't see a leased bench, and at the end the holder's session drops.

### 7. A second project and kind, to prove it is generic

- **colony** on its benches (`arty-z7`, then `panel-lab`), wrapping `steer_sweep.py`,
  `schedule_append.py` and `fem_fault.py` in `hil_test`.
- **Done when:** this takes no change to infra beyond new entries in `benches.toml`; colony's
  tests run from a desktop and in colony's nightly; and colony's and radar's nightly HIL run the
  same night, each on its own kind.

### 8. Grow on the numbers

Use the "Add when" table above. The first purchase is likely the cluster node (decision 1). The
first lab purchase is likely a second bench of whichever kind pull requests need most.

### Any time

- **A nightly copy of the artifact store to the NAS** (unaspro). Today the store sits on one disk
  with no backup.

## Later, when its trigger is met

| Item                                                                                       | Trigger                                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| One cache: CI runs everything through rbe.corp, and bazel-remote is retired                | after step 2, once a node has room for a pool for software tests                                       |
| The status, docs and artifact sites and the cache move off rb-lab-01 to a backed-up server | rb-lab-01 gets a second rack of benches, or releases start depending on the artifact store             |
| A second scheduler and cache                                                               | the cluster being down stops the team more than once a quarter                                         |
| Runners on another machine                                                                 | four runners on rb-lab-01 still leave PRs waiting                                                      |
| A second lab machine, then one per shelf                                                   | rb-lab-01 has about four benches, a kind's second bench arrives, or benches are needed in another room |
| The fleet page, and power-cycling USB ports in the fault ladder                            | about ten benches, or the first week a bench fault needs someone to walk to the lab                    |
| Bench bookings ahead, and a waiting list per kind                                          | two people want the same kind at the same time, most weeks                                             |
| A desk bench for a kind (leasing only, never in the queue)                                 | people hold the kind's benches more than half its working hours, for two weeks                         |
| Port 8980 open beyond the office and the VPN                                               | after step 3, never without its certificates                                                           |

## What is proven, and what isn't

**On solid ground:**
- **Steps 1 and 2.** They copy the Genus pool, which already works. The paths exist on the
  cluster, and the memory figures are measured.
- **The queue rules.** Fairness per Bazel run and the nightly's `--jobs` are settings we already
  use. The wait they fix (a PR's simulation waiting about 10 minutes behind the nightly's
  regress) was measured on 2026-12-10.

**What could go wrong:**

| Risk                                                                                                | What we'd see                                        | What we'd do                                                  |
| --------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------- |
| Vivado fails inside the runner's fence                                                              | step 1's first builds fail on paths or home folders  | fix them one by one, as for Bazel's sandbox (a day, expected) |
| A second Vivado slot doesn't fit next to the Virtuoso users                                         | jobs killed at the cap; slow interactive sessions    | keep one slot until decision 1 is carried out                 |
| hpc-eda-01 goes down: it holds the scheduler, the cache, the license servers and the Virtuoso users | every `--config=hpc` run fails, in CI and for people | today: wait or fix it. Later: the "second scheduler" row      |
| The guesses are wrong: team mix, 100–150 PR runs a day, about 5 GB a runner, the bench kinds        | the waits in "Add when" don't match the sizing       | buy on the measured waits, not on the sizing                  |

**Not proven yet: the step 5 spike tries these first.**
1. **"Bench fault: the test waits for another bench."** Buildbarn doesn't retry an action
   because it failed, and to Bazel a bench fault is a failed test. The test can only go back to
   the queue if the worker reports the fault as its own error, so the scheduler requeues the
   test, or if Bazel retries HIL tests (`--flaky_test_attempts`). If neither works, the fallback
   is weaker: the result says "bench fault", and the run is retried by hand or by the kit.
2. **The private queue of one.** It means restarting the bench's worker under the bench's own
   name. This should work, but nobody has tried it.
3. **One hw_server per bench, seeing only its own cables.** Nobody has checked whether hw_server
   can be limited to some USB devices. If it can't, each bench needs a small container with only
   its devices, which is more work.

**Not designed here:**
- **The Vivado GUI on a cluster node** (decision 2). This document has only the choice, not
  the setup.
- **Production and factory tests.** This plan covers development and CI benches only.

## Cost

Rough figures before quotes, to be replaced by real ones. Boards are per product and not
included.

| Item                                                 | When                                     | How many                   | Rough cost each |
| ---------------------------------------------------- | ---------------------------------------- | -------------------------- | --------------- |
| Cluster node: 64 cores, 256 GB                       | decision 1, before a second Vivado slot  | 1, a second later          | $15k–25k        |
| Or: RAM for hpc-eda-01, instead of the node at first | decision 1                               | depends on its free slots  | to quote        |
| RAM for rb-lab-01, to 64 GB                          | only if step 2 slips past January        | 1                          | $200–400        |
| Lab machine: small PC, 8 cores, 16 GB                | from the second lab machine              | one per 4–8 benches        | $800–1,500      |
| Networked power switch, 8 outlets                    | step 6                                   | one per lab machine        | $500–1,000      |
| PCIe USB card, one controller per port               | from about four benches on a machine     | one per lab machine        | $150–300        |
| USB hubs that switch each port's power               | the fault ladder ("Later")               | one or two per lab machine | about $100      |
| Managed network switch (one VLAN per bench)          | when benches outgrow the machine's ports | one per lab machine        | $300–800        |

Everything else is software we write: the `hil_test` rule and harness, `rb-lab` and its lease
service, `setup_lab.sh`, `rb-dev`, the CA, and the queue and fleet pages.

## Decisions for you

1. **How the cluster grows:** a dedicated node for the pools (recommended: 64 cores, 256 GB,
   with hpc-eda-01 keeping the scheduler, the cache, the license servers and the Virtuoso users),
   or RAM in hpc-eda-01 first?
2. **Vivado GUI for people on WSL and laptops:** a remote desktop on a cluster node
   (recommended: the design's memory stays off laptops), or Vivado run locally from
   `/cluster/tools`? Hardware manager and ILA use Vivado Lab Edition locally either way.
3. **The nightly leaves one slot free in each pool** (recommended: yes, from step 3).
4. **Bench leases:** 4 hours at most, extendable while nobody waits; all end by 00:00 unless
   `--overnight`; in working hours, never the last free bench of a kind that pull requests test
   on?
5. **Team mix:** is about 20 RTL/FPGA, 5 chip and 25 software right?
6. **Where `hil_test` and the harness live:** rtl-lib (recommended: every product already pins
   it, and it holds `questa_test`), or a new small repo of their own?
7. **The kinds of bench:** is the table under "Benches and kinds" right, and which benches exist
   today besides the VCK190?
8. **Names when the second lab machine arrives:** rb-lab-01 is today's build machine and the only
   lab machine. Keep it as the build machine under a build name (`rb-build-01`), and number the
   lab machines from rb-lab-01 again? Or keep its name and start the lab fleet at rb-lab-02?
   (recommended: the first, so `rb-lab-NN` always means a lab machine).
