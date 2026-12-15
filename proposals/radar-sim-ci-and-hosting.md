# Bringing radar-sim into the CI fold and hosting it cleanly

Proposal, 2026-12-15. Companion to `proposals/ci-infra-team-of-50.md`; once agreed, its steps become work in `infra` and `radar-sim`.

## In one minute

- **Move `radar-sim` CI off GitHub's machines onto our `rb.build` runners.** Today every pull request and push to `main` builds Docker on GitHub-hosted `ubuntu-24.04` runners, burning Actions minutes while skipping `make gate`, the real-DEM bench, API goldens, the status site (`:8090`), Slack alerts, and the nightly.
- **Teach `rb-ci` to run non-Bazel `command` phases.** Rather than wrapping `radar-sim` in Bazel or maintaining a separate CI/alerting stack, add a small `command = "..."` phase type to `rb-ci` so `radar-sim` gets `:8090`, `#radar-sim-ci` Slack alerts, the 15-minute timeout guard, and the `01:00` nightly (`make gate` on PRs, `make gate-milestone` on `main`, `make nightly` at `01:00`).
- **Keep serving `radar-sim` on `rb-lab-01` for now (with a 64 GB RAM stopgap), not `hpc-eda-01`.** `hpc-eda-01` has only 60 GiB RAM shared with Virtuoso/Innovus and the Buildbarn pools, no Docker, no Compose, and Rocky 8.10's cgroups v1 silently ignores memory limits in rootless Podman. Upgrading `rb-lab-01` from 30 GB to 64 GB ($200–400) buys immediate headroom until the dedicated cluster node (`64 cores, 256 GB` in `ci-infra-team-of-50.md`) arrives.
- **GPUs are not a factor.** `radar-sim`'s backend is 100% CPU (`ThreadPoolExecutor` + NumPy/SciPy); `deck.gl` runs WebGL in the user's browser; and `rb-lab-01` already has an idle RTX 5070 (12 GB) while `hpc-eda-01` has only an AMD Radeon GPU.
- **Keep deploys pull-based, never pushed from GitHub Actions.** Keep `deploy/deploy.sh` pulling `origin/main` on the host (zero inbound ports, zero workflow secrets), and switch its timer from midnight-only to a 5-minute `git ls-remote` poll so merges to `main` go live within minutes.
- **Add `radar-sim.corp` to the office DNS** alongside `status.corp`, `docs.corp`, `cache.corp`, `build.corp`, `artifacts.corp` and `rbe.corp`, so moving `radar-sim` later never breaks links.

## Today

`radar-sim` is listed in `infra/projects.toml` (`forge = "github"`, `kind = "tool"`) with no `ci` block and is absent from `[nightly]`. Its workflow (`.github/workflows/ci.yml` on `main` @ `21459f0`, deployed in `~/hosting/radar-sim-docker`) runs on GitHub's `ubuntu-24.04` runners and executes `docker build --target test .` (frontend `npm test` + backend `pytest -q`, without the DEM or `scripts/gate.sh`). On `main`, `RADAR_SIM_IMAGE` is unset, so no image is pushed.

Meanwhile, `~/hosting/radar-sim-docker` serves `:8000` on `rb-lab-01` via Docker Compose (`RADAR_SIM_MEM=16g`, `RADAR_SIM_CPUS=8`, `RADAR_SIM_WORKERS=8`), updated at `00:00` by `radar-sim-deploy.timer` running `deploy/deploy.sh` in local build mode.

| Machine | Specs & GPU (measured) | Running today | Why it matters for `radar-sim` |
|---|---|---|---|
| `rb-lab-01.corp` (`matt-desktop.corp`, `192.168.1.12`) | Ryzen 7 9800X3D (16 threads / 8 cores), 30 GiB RAM (28 GiB avail), 1.2 TB disk free, NVIDIA RTX 5070 (12 GB, idle) | `rb-cache`, 2 GitHub runners (`rb-ci.slice` `MemoryMax=20G`, 7 OOM kills since 2026-11-19), status/docs/artifacts/splash sites, `radar-sim` (`:8000`, 16 GB limit) | Fast CPU for viewsheds, Docker + Compose already running; 30 GiB RAM is tight until Vivado moves off or RAM goes to 64 GB |
| `hpc-eda-01.corp` (`rbe.corp`, `192.168.1.10`) | Rocky 8.10, kernel `7.0.3`, Ryzen 9 9950X3D (32 threads / 16 cores), 60 GiB RAM (37 GiB free / 48 GiB avail with 1 `innovus` job), 1.6 TB disk free, AMD Radeon (`Device 7550`) | Virtuoso/Innovus (`etxsvr` Java `-Xmx30967m`), Exceed TurboX (`:8080`), Buildbarn (`questa` 16 GB cap, `cadence` 16 GB cap; `vivado` 20 GB cap planned) | No Docker (`docker` missing), no Compose, Podman 4.9.4 on cgroups v1 ignores `--memory` in rootless mode, `:8080` taken, and 60 GiB is already oversubscribed once Vivado joins |
| Planned cluster node (`ci-infra-team-of-50.md` Decision 1) | 64 cores, 256 GB RAM (proposed) | Not purchased yet | Long-term home for heavy CI, sites, and hosted services (`radar-sim` included) once `rb-lab-01` becomes a pure HIL lab host |

## Why not `hpc-eda-01`, and why GPUs aren't a factor

Checked directly on `hpc-eda-01.corp` (2026-12-15):

- **Rootless Podman cannot enforce memory limits on `hpc-eda-01`.** Rocky Linux 8.10 runs cgroups v1 (`tmpfs` at `/sys/fs/cgroup`, `cgroupManager: cgroupfs`, `cgroupControllers: []`), `podman.service` is disabled, and `matt` has `Linger=no`. Running `podman run --rm --memory=1g alpine:3.20 echo ok` prints:
  `Resource limits are not supported and ignored on cgroups V1 rootless systems`.
  `deploy/compose.yaml`'s `mem_limit: 16g` and `cpus: 8` would be silently ignored, letting a large US border or 1 km run compete unbounded against Virtuoso/Innovus users. Enforcing caps on `hpc-eda-01` would require a root-owned systemd unit (`MemoryLimit=16G`, `CPUQuota=800%`) instead of Compose.
- **No Docker or Compose.** Neither `docker`, `podman-compose`, nor `docker-compose` is installed, and `firewalld` restricts ports (`:8080` is already bound by Exceed TurboX).
- **60 GiB RAM is already spoken for.** `questa` (16 GB) + `cadence` (16 GB) + planned `vivado` (20 GB) + interactive EDA (`innovus` ~6.7 GB during a quiet check, `etxsvr` configured up to ~30 GB) leaves no safe 9–16 GB budget for `radar-sim` (`compose.yaml` sets `mem_limit: 16g`; US border at 5 km peaks ~9 GB; Taiwan at 1 km peaks 5.0 GB).
- **GPUs are not used by `radar-sim`'s server.** `backend/requirements.txt` has only CPU libraries (`fastapi`, `uvicorn`, `pydantic`, `shapely`, `pyproj`, `numpy`, `scipy`). Viewshed and LOS sweeps run on `ThreadPoolExecutor` (`backend/app/workers.py`), tuned for ~250k-element L2/L3-cache tiles. `deck.gl` renders via WebGL in the user's browser. Even if GPU acceleration (`future_enhancements.txt`) is prototyped later, `rb-lab-01` already has an RTX 5070 (12 GB) with 15 MiB in use, whereas `hpc-eda-01` has no NVIDIA GPU.

## The picture

```
  GitHub (roguebeam/radar-sim)
  PR / push to main / 01:00 nightly (workflow_dispatch)
         |                                      ^
         | (1) runner polls GitHub              | (5) PR check (`tests`)
         v                                      |
  +------------------------------------------------------------+
  | rb.build runner (rb-lab-01, later build/cluster node)      |
  |   rb-ci run (command phases) + shared /srv/rb-ci/dem (ro)  |
  |   -> writes :8090 status site & alerts #radar-sim-ci       |
  +------------------------------------------------------------+

  --- separate pull boundary (no inbound SSH, no GitHub secrets) ---

  Hosting node (rb-lab-01 today; cluster node later)
  http://radar-sim.corp:8000
    - 5-min systemd timer: `git ls-remote origin main` vs `.deployed`
    - when main moved: deploy/deploy.sh builds image (runs tests),
      checks DEM & /api/health, swaps container, rolls back on fail
```

## CI: extending `rb-ci` instead of maintaining a parallel stack

### Why extend `rb-ci`

Running `.github/workflows/ci.yml` directly on `[self-hosted, rb.build]` would stop GitHub Actions billing immediately, but `radar-sim` would stay invisible on `:8090`, lack Slack alerts on `main`/nightly failures, miss `rb-ci`'s 15-minute timeout guard, and sit outside `rb-ci-nightly`'s `01:00` schedule. Wrapping `radar-sim` in Bazel (`rules_python` + `rules_js`) just to satisfy `rb-ci` would fight its existing `requirements*.lock`, `package-lock.json`, `Dockerfile`, and `scripts/gate.sh`.

Adding simple non-Bazel `command` phases to `rb-ci` (~100 lines in `infra/ci/kit/rb_ci.py` + tests in `ci/rb_ci_test.py`) keeps one CI system for every repo and works for future Python/web/tool repos too:

- **`ci.toml` schema:** Allow `[[phase]]` to set `command = "..."` (mutually exclusive with `targets` and `query`), plus `tiers` and `runner`. Example for `radar-sim`:
  - `pr` tier: `make gate` (`GOLDENS_BASE=origin/main`) + `docker build --target test .`
  - `main` tier: `make gate-milestone` (`GOLDENS_BASE=HEAD~1`) + `docker build --target test .`
  - `nightly` tier: `make nightly`
- **Lazy Bazel initialization:** `Run.__init__` in `rb_ci.py` currently calls `bazel info output_path` unconditionally (`rb_ci.py:372`). Make that run only when a repo has at least one Bazel phase (`targets` or `query`).
- **Reporting without fragile log parsers:** Let `scripts/gate.sh` format its own per-step lines and logs. A `command` phase writes one phase JSON (`phases/<tag>.json`) with exit status, elapsed time, and the console tail on failure, so `report.py finish` generates the `:8090` run page, GitHub step summary, and `#radar-sim-ci` Slack alert identically. (Optional later: ingest pytest `--junitxml` if per-test history grids on `:8090` are wanted.)

### Three `radar-sim` details to handle explicitly

1. **`GOLDENS_BASE` on PRs:** `scripts/gate.sh` defaults to `GOLDENS_BASE=HEAD`. On a GitHub `pull_request` job, `HEAD` is the merge commit, so `against HEAD` compares the merge commit to itself (a no-op). PR CI must fetch `origin/main` and run `GOLDENS_BASE=origin/main make gate`.
2. **Shared DEM directory:** `scripts/gate.sh` requires the Copernicus DEM (~300 MB–1 GB). Instead of downloading it into every runner workdir, keep a shared read-only DEM at `/srv/rb-ci/dem` on the build host (populated via `backend/scripts/fetch_dem.py`) and pass `RADAR_SIM_DEM_DIR=/srv/rb-ci/dem` in CI.
3. **Python `.venv` and `node_modules`:** `scripts/gate.sh` runs `backend/.venv/bin/python` and `frontend/node_modules/.bin/tsc`. CI should maintain a cached `.venv` and `node_modules` (keyed by `backend/requirements-dev.lock` and `frontend/package-lock.json`) or run `gate.sh` inside a dev-deps container with `/srv/rb-ci/dem:/data/dem:ro`, while still running `docker build --target test .` so `Dockerfile` regressions cannot reach `main`.

## Deploys and DNS: pull-based, 5-minute poll, `radar-sim.corp`

- **Why not push from GitHub Actions:** `infra/CI_OVERVIEW.md` keeps zero inbound ports from GitHub into the office and zero secrets in workflows (`roguebeam-ci` App tokens are read-only and stay on the build host). Giving CI runners SSH keys to production/hosting hosts is unnecessary when `deploy/deploy.sh` already pulls safely.
- **5-minute pull check (`radar-sim-deploy.timer`):** Update `deploy/deploy.sh` (or a small pre-check in its service) to run `git ls-remote origin refs/heads/main` against `deploy/.deployed` first, exiting in under a second when `main` hasn't moved. Change `radar-sim-deploy.timer` from `OnCalendar=*-*-* 00:00:00` to `OnUnitActiveSec=5min` (with `flock` already guarding against overlapping runs). When `main` advances, `deploy.sh` builds, verifies DEM coverage and `/api/health` (`"terrain":true`), swaps the container, and rolls back to `.deployed` on failure.
- **DNS (`radar-sim.corp`):** Today `hpc-eda-01.corp`, `rbe.corp`, `rb-lab-01.corp`, and `matt-desktop.corp` resolve, while `status.corp`, `docs.corp`, `cache.corp`, `build.corp`, `artifacts.corp`, and `radar-sim.corp` do not. Add `radar-sim.corp -> 192.168.1.12` (`rb-lab-01`) in the office DNS (`192.168.1.1`) along with the pending `infra` names, and update `~/hosting/splash/index.html` to link `http://radar-sim.corp:8000` (port `8000` stays consistent whether served from `rb-lab-01` or moved to a cluster node later).

## Steps

### 1. Memory headroom and DNS (`rb-lab-01` + `192.168.1.1`)
- Add `radar-sim.corp` (`192.168.1.12`) in the office DNS alongside `status.corp`, `docs.corp`, `cache.corp`, `build.corp`, `artifacts.corp`, and `rbe.corp`.
- If `ci-infra-team-of-50.md` step 2 (moving Vivado builds off `rb-lab-01`) is not complete this month, upgrade `rb-lab-01` from 30 GB to 64 GB RAM ($200–400) so `radar-sim` (`16g`) and `rb-ci.slice` (`20G`) never contend.
- **Done when:** `getent hosts radar-sim.corp` resolves, `http://radar-sim.corp:8000/api/health` returns `{"ok":true,...,"terrain":true}`, and `rb-ci.slice` records zero OOM kills across two weeks.

### 2. Move `radar-sim` CI onto `[self-hosted, rb.build]` immediately
- Update `.github/workflows/ci.yml` in `radar-sim` from `ubuntu-24.04` to `runs-on: [self-hosted, rb.build]` and provision `/srv/rb-ci/dem` on `rb-lab-01` (readable by `rb-ci`).
- Run `GOLDENS_BASE=origin/main make gate` + `docker build --target test .` on PRs and `make gate-milestone` + `docker build --target test .` on `main`.
- **Done when:** `radar-sim` PRs and `main` run on `rb-lab-01`, spend zero GitHub-hosted Actions minutes, and catch real-DEM bench and golden diffs before merge.

### 3. Add `command` phases to `rb-ci` and register `radar-sim`
- In `infra`:
  - Release a new `rb-ci` kit (e.g. `2.3`) supporting `command = "..."` phases with lazy `bazel info output_path` and phase-level reporting into `:8090` and Slack (`ci/README.md`, `ci/rb_ci_test.py`).
  - Add `ci = { slack = "#radar-sim-ci" }` to `radar-sim` in `projects.toml`, add `"radar-sim"` to `[nightly] order`, create `#radar-sim-ci` webhook via `sudo ci/setup_host.sh`, and run `rb-ci register radar-sim --kind tool --slack '#radar-sim-ci' --checkout ../radar-sim`.
- In `radar-sim`:
  - Commit the `ci.toml` (`pr`: `make gate` + `docker build --target test .`; `main`: `make gate-milestone` + `docker build --target test .`; `nightly`: `make nightly`) and generated `.github/workflows/ci.yml`.
- **Done when:** `radar-sim` appears on `http://status.corp:8090`, a broken `main`/nightly posts to `#radar-sim-ci`, and the `01:00` nightly runs `make nightly` (~30 min).

### 4. Switch `radar-sim` deploys to a 5-minute pull check
- Add a fast `git ls-remote origin refs/heads/main` check at the top of `deploy/deploy.sh` (before acquiring `.deploy.lock` / invoking Docker) so unchanged checks finish in <1 s.
- Switch `deploy/radar-sim-deploy.timer` to poll every 5 minutes (`OnUnitActiveSec=5min` + `OnBootSec=1min`), keeping `deploy.sh`'s health check and automatic rollback.
- **Done when:** Merging a PR to `radar-sim` `main` updates `http://radar-sim.corp:8000` within ~5 minutes + Docker build time, with zero inbound access from CI.

## Later, when its trigger is met

| Item | Trigger | What changes |
|---|---|---|
| Move `radar-sim` hosting off `rb-lab-01` | The dedicated cluster/app node (`ci-infra-team-of-50.md` Decision 1) is online, or `rb-lab-01` is converted into a pure HIL lab machine | Run `deploy/compose.yaml` + `deploy.sh` on the new node, seed its `dem` volume, and flip `radar-sim.corp` in DNS; zero changes to CI |
| Pull pre-built images instead of building on the hosting box | Hosting moves to a machine without Docker build cache or build-time CPU headroom | Set `RADAR_SIM_IMAGE` to an internal LAN registry populated by `rb-ci` on `main`; `deploy.sh` already supports registry mode |
| Per-test history grid for `radar-sim` on `:8090` | Want individual pytest/vitest/bench history rows on the status site | Have `rb-ci` ingest `pytest --junitxml` / Vitest JUnit alongside the command phase |

## What is proven, and what isn't

- **Proven:**
  - `radar-sim` backend uses CPU threads only (`backend/requirements.txt`, `backend/app/workers.py`), and `rb-lab-01` already hosts `:8000` with 8 workers / 16 GB cap (`deploy/.env`).
  - `hpc-eda-01` runs Rocky 8.10 with cgroups v1, no Docker, no Compose, `:8080` in use, and rootless Podman ignores `--memory`.
  - `deploy/deploy.sh` already handles health checks (`"terrain":true`) and automatic rollback to `.deployed`.
- **Not built yet:**
  - `command = "..."` phase support in `infra/ci/kit/rb_ci.py` (Step 3).
  - Cached `.venv` / `node_modules` (or dev-deps container) + shared `/srv/rb-ci/dem` wiring for `scripts/gate.sh` under the `rb-ci` user (Step 2).
  - The 5-minute `git ls-remote` fast-exit in `deploy/deploy.sh` (Step 4).

## Cost

- **`rb-lab-01` RAM to 64 GB (if Vivado stays past January):** ~$200–400 (same item already budgeted in `ci-infra-team-of-50.md`).
- **DNS (`radar-sim.corp`), `rb-ci` `command` phases, and 5-minute pull timer:** $0 (software/config only).
- **GPUs:** $0 (not needed).
