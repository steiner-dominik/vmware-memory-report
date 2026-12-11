# 🧠 VMware Memory Report

[![CI](https://github.com/steiner-dominik/vmware-memory-report/actions/workflows/ci.yml/badge.svg)](https://github.com/steiner-dominik/vmware-memory-report/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/steiner-dominik/vmware-memory-report)](https://github.com/steiner-dominik/vmware-memory-report/releases)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/steiner-dominik/vmware-memory-report/badge)](https://scorecard.dev/viewer/?uri=github.com/steiner-dominik/vmware-memory-report)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Container](https://img.shields.io/badge/ghcr.io-container-blue)](https://github.com/steiner-dominik/vmware-memory-report/pkgs/container/vmware-memory-report)

[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%E2%9D%A4-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/steiner-dominik)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-donate-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/dominik_steiner)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dominik.st)

**Find out whether NVMe memory tiering can cut your VMware memory bill, based on weeks of real data instead of a guess.**

![Trend report (mock data)](docs/images/trend-report.png)

<sub>All screenshots and example reports use mock data. Open [`examples/mock-trend-report.html`](examples/mock-trend-report.html) or [`examples/mock-snapshot-report.html`](examples/mock-snapshot-report.html) to click through a report.</sub>

> **Disclaimer:** This is an independent community project. It is not affiliated with, endorsed by or supported by VMware or Broadcom. Use at your own risk.

## 💸 Memory is unacceptably expensive?

* DRAM is often the biggest line item in a new ESXi host, and prices keep rising.
* Most VMs keep a lot of memory they rarely touch.
* You pay DRAM prices for memory that just sits there.

## 🚀 Memory tiering can help

* **NVMe memory tiering** (vSphere 8.0 U3 / VCF 9) moves cold memory pages to fast NVMe drives.
* Hot pages stay in DRAM. With the default 1:1 ratio, a host can offer up to twice its DRAM.
* The catch: it only works if your **active** memory fits into DRAM. Broadcom's guidance is to keep active memory at or below **50% of DRAM**.

## 📐 The one metric that decides it: active vs. consumed

**Consumed** is the memory your hosts really back the VMs with. **Active** is the part of it the guests actually touch. Everything in between is cold — and cold memory is exactly what an NVMe tier moves out of DRAM.

> If active memory is at or below **40% of consumed memory**, the cluster is a tiering candidate.

Active memory as a share of **DRAM** answers a different question. A host at 12% active of DRAM may simply be empty; that says nothing about how much cold memory there is to move. Active/DRAM is the **feasibility** check (does the hot set still fit after you take DRAM away?), active/consumed is the **benefit** check. This report leads with the benefit and keeps the feasibility check next to it.

The two cases where that pays off:

| | Question | What the report gives you |
|---|---|---|
| 🛒 **Buying new hardware** | Can I buy half the DRAM plus an NVMe tier? | *New servers* verdict, `DRAM saved` (conservative and measured) per cluster |
| 🧱 **Extending what you own** | CPU is fine, RAM is full — how much more fits? | *Retrofit* verdict, `Usable extra memory` per cluster, capped by CPU and hot set |

## 🔍 But will it work for *your* clusters?

A single look at vCenter won't tell you. Active memory swings with backups, batch jobs and month-end. This project measures it **every 15, 30 or 60 minutes, for weeks**, and answers:

* **Which clusters are good candidates?** Ranked by active vs. consumed memory.
* **How much would you save?** DRAM you would not buy again, and extra memory a tier would free up.
* **Does the hot set still fit DRAM?** The 50% feasibility check, per host and per cluster.
* **Does it still fit after a failure?** Checked for N+1 and for stretched clusters (a whole site down).
* **What about hosts that already have a tier?** Cold memory sitting on NVMe is *not* counted as a saving again — see the arithmetic below. From vSphere 9 the DRAM/NVMe split is measured rather than derived.
* **Which VMs are oversized?** Worst-day active vs. configured memory per VM.
* **Which hosts need a tier rather than a new host?** Memory full, CPUs idle — that host gains capacity from NVMe instead of from another socket.

## ✨ Features

* 📊 **One HTML report**, self-contained, works offline, light and dark mode.
* 🔄 **Always up to date:** the report is rebuilt after every run and overwrites the previous one. No history is lost, the raw data stays in CSV files.
* 🎯 **Real numbers:** every 20-second sample of each window is read and reduced to average, P95 and max. No single-sample guesswork.
* ⏱️ **Your cadence:** collect every 60, 30 or 15 minutes. Shorter intervals give a finer time resolution and lose less data when a run fails.
* 🏢 **Stretched cluster aware:** site failover (50% capacity) next to classic N+1.
* 🔒 **Read-only:** a read-only vCenter account is all it needs. Nothing is changed in vCenter.
* 🧰 **Two editions, same result:** PowerShell (PowerCLI) or Python (no extra packages). Both write the same CSV files and build the same report.
* 🏠 **Easy install for the homelab:** a Home Assistant app or a Docker container runs the Python edition on schedule and serves the report, no cron or scheduled task needed.
* 🌍 **English and German**, switchable in the report and in the panel.
* 🎚️ **Three views:** *Summary* for the customer (two verdicts, one picture), *Simple* for the decision board, *Expert* for every chart, table and data-quality check.
* 🧪 **Simulate the tier size:** 50%, 100% (1:1), 200% or 400% of DRAM, and watch the sizing move.
* ⚡ **Quick snapshot:** want a first impression right now? The snapshot script looks at the last hour, no scheduling needed.

## ✅ Supported environments

| | Supported | Tested |
|---|---|---|
| **vCenter** | 8.0 U1 or later (Python edition needs the VI/JSON API from 8.0 U1) | 8.0 U3, 9.1 |
| **ESXi / memory tiering** | NVMe tier sizes are read on 8.0 U3 or later; older hosts are reported with DRAM only. How much each tier actually holds needs vSphere 9 (`mem.tier.consumed.latest`); on 8.0 U3 it is derived from consumed memory | 8.0 U3, 9.1 |
| **PowerShell** | Windows PowerShell 5.1 or PowerShell 7.x, with PowerCLI 13.x or later (VCF.PowerCLI) | PowerShell 7.x |
| **Python** | 3.6 or later, standard library only | Python shipped with vCenter 8.0 U3 / 9.1, Python 3.14 |
| **Operating system** | Windows (scheduled task installer), Linux (cron setup), macOS for manual runs | Linux (Photon OS), macOS |

Not tested yet: Windows PowerShell 5.1, the Windows scheduled task installer, and hosts that already have memory tiering enabled (mock data only). Sub-hourly collection is implemented and unit-tested but has not run against a production vCenter yet.

## 🖥️ Where should it run?

* ✅ **Recommended:** a Windows jump host, a management server or a small Linux VM that can reach vCenter on port 443.
* 🏠 **Homelab:** your Home Assistant install or any Docker host that can reach vCenter, see [Home Assistant app and Docker](#-home-assistant-app-and-docker).
* ⛔ **Not recommended:** the vCenter Server Appliance itself. It would technically work (Python 3 is on the appliance), but custom scripts and cron jobs on the appliance are not supported by Broadcom, and the data is gone after the next major upgrade.

## ⏱️ Try it in one minute (no vCenter needed)

```bash
python3 examples/generate-mock-data.py examples/mock-data
python3 python/memtier.py report --config examples/mock.ini --output mock-report.html
```

Then open `mock-report.html` in your browser.

## 🪟 Setup on Windows (PowerShell)

1. Copy the `powershell` and `template` folders side by side, e.g. to `D:\MemTier\scripts\`.
2. Open an **elevated** PowerShell **as the account that will run the task**, for example:
   ```powershell
   runas /user:DOMAIN\svc-memtier powershell.exe
   ```
3. Run the installer:
   ```powershell
   .\Install-MemTierTasks.ps1 -VCenterServer vcenter01.example.com -BaseDir D:\MemTier -CompressOldMonths
   ```
   * Saves the vCenter credential encrypted for this account only
   * Tests the connection
   * Registers the scheduled task **MemTier Collector** (hourly; `-IntervalMinutes 30` or `15` for spikier workloads)
4. Start a first run and open the report:
   ```powershell
   Start-ScheduledTask -TaskName 'MemTier Collector'
   ```
   📄 `D:\MemTier\reports\MemTier_Report.html` (rebuilt after every run)

Stretched clusters? Add `-StretchedCluster` (all clusters) or `-StretchedClusterName Metro-A,Metro-B`.

## 🐧 Setup on Linux (Python)

1. Copy `python/memtier.py` and `template/memtier-report.template.html` into one folder, e.g. `/opt/memtier`.
2. Create the config, test the login and install the cron job (as root):
   ```bash
   python3 /opt/memtier/memtier.py setup --config /opt/memtier/memtier.ini --install-cron
   ```
   * Asks for the vCenter FQDN, a read-only user, its password and the collection interval
   * The config file is created with mode 600; leave the password empty to use the `MEMTIER_PASSWORD` environment variable instead
3. Start a first run:
   ```bash
   python3 /opt/memtier/memtier.py collect --config /opt/memtier/memtier.ini
   ```
   📄 `/opt/memtier/reports/MemTier_Report.html` (rebuilt after every run)

All settings (interval, stretched clusters, thresholds, language, retention, TLS) live in `memtier.ini`. For TLS verification, set `ca_file` to the vCenter root certificate ("Download trusted root CA certificates" on the vCenter start page).

## 🏠 Home Assistant app and Docker

The container runs the Python edition on the configured interval, rebuilds the report after every run and serves it together with a small status page (last collection per vCenter, run history, CSV downloads). Collection and report are identical to the scripts, and the CSV files in the data volume can be read by either edition.

**Home Assistant**

[![Open app repo on your Home Assistant instance](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsteiner-dominik%2Fhome-assistant-apps)

1. Add `https://github.com/steiner-dominik/home-assistant-apps` under **Settings → Apps → App Store → ⋮ → Repositories**.
2. Install **VMware Memory Tiering Report**, enter the vCenter FQDN, a read-only user and its password on the **Configuration** tab and start it.
3. Open **Memory Tiering** in the sidebar. The app also creates `sensor.memtier_status`, `sensor.memtier_active_of_consumed`, `sensor.memtier_cold_in_dram` and a few more entities.

**Docker**

```bash
curl -LO https://github.com/steiner-dominik/vmware-memory-report/releases/latest/download/compose.yaml
curl -L -o .env https://github.com/steiner-dominik/vmware-memory-report/releases/latest/download/env.example
docker compose up -d
```

Edit `.env` before starting it: `MEMTIER_SERVERS`, `MEMTIER_USERNAME`, `MEMTIER_PASSWORD` and, if the port is reachable from your network, `MEMTIER_UI_PASSWORD`. Then open `http://<docker-host>:8080`. Every option of `memtier.ini` has a `MEMTIER_*` variable, listed in `env.example`.

The image bundles the scripts too: `docker run --rm ghcr.io/steiner-dominik/vmware-memory-report cli --help`.

📦 The scripts are attached to every [release](https://github.com/steiner-dominik/vmware-memory-report/releases) as a zip, so you never need the container to use them.

## ⚡ Quick snapshot (last hour only)

```powershell
.\Get-MemTierSnapshot.ps1 -VCenterServer vcenter01.example.com
```

* Writes an HTML report plus Excel-ready CSV files for VMs and hosts
* Good for a first impression; for a decision, let the collector run for a few weeks

![Snapshot report (mock data)](docs/images/snapshot-report.png)

## 📖 Reading the report

* **Two verdicts, one per buying decision:** *New servers* (less DRAM plus an NVMe tier) and *Existing hosts* (add an NVMe tier). Each has its headline number and the two figures that decide it.
* **Where the memory goes:** assigned, consumed and active memory against DRAM in one picture, with how many days are collected and whether consumed memory is still rising.
* **Clusters: the three questions:** active ÷ consumed, active P95 ÷ assigned and memory used • CPU per cluster, with both verdicts. Ranked by cold memory, clusters without a powered-on VM last.
* **Which runs out first:** every host by memory used and sustained CPU. Lower right is "add a tier", upper left is "CPU-bound".
* **Memory tiering candidates:** every cluster by active vs. consumed memory, most cold memory first.
  * *Strong candidate* ≤ 20% · *Candidate* ≤ 40% · *Limited benefit* ≤ 60% · *Little benefit* above that
  * A second badge says whether the hot set still fits today's DRAM (*Hot set fits DRAM* / *DRAM-bound today*). That one only limits tiering on hosts you already own.
* **Active ÷ consumed over time, per cluster:** the decision metric per interval, summed over the cluster's hosts, with the 40% candidate line. A vMotion between hosts of the same cluster cancels out here, so this is the line to judge a cluster by.
* **Sizing:** `DRAM needed`, `DRAM saved` (conservative, and measured), `Usable extra memory` per cluster — the two buying decisions, with numbers.
* **Host charts:** active and consumed memory per host over time, with the 50% feasibility line. A host that was added or replaced shows here, not in the cluster chart.
* **Hot set after a failure:** does the working set still fit the DRAM that survives a host or site failure? A cluster sized right at the limit fails that test, and the failure mode is the tier serving hot pages while the cluster is already degraded.
* **Weekday × hour heatmap:** when the working set is hottest — active as a share of *consumed*, so it shows when a tier is under the most pressure rather than when the hosts are merely busy.
* **Hosts and VMs tables:** searchable, sortable, exportable to CSV.
* **Collector runs:** gaps and failed runs are visible, nothing fails silently.
* **Language:** English and German, switchable in the report itself (the choice is remembered per browser).

![Clusters: the three questions, and which runs out first (mock data)](docs/images/decision-board.png)

### Summary, simple or expert

* **Summary** is the page for the customer or the budget owner: the verdict, the two buying
  decisions and where the memory goes. Nothing to configure.
* **Simple** (the default) adds the decision board: the three questions per cluster, which runs
  out first per host, the candidate bars, active ÷ consumed over time per cluster and the sizing
  table.
* **Expert** adds everything an infrastructure engineer wants to check before an order: host
  charts, the weekday × hour heatmap, the host table grouped by the question each
  column answers, per-VM tables, collector runs and a data-quality panel.

The choice is remembered per browser.

### New servers: can I buy half the DRAM?

Active memory over **assigned** memory answers it. Buy DRAM for assigned ÷ (1 + tier ratio) and an
NVMe tier of the rest, and the hot set has to stay under 50% of that smaller DRAM, i.e. under
50% ÷ (1 + tier ratio) of assigned memory — **25% with the 1:1 default**. At or below that line a
cluster gets *Full saving*: the tier alone sets the DRAM. Above it the hot set does, and the saving
is *Partial*.

The headline is **conservative**: it sizes for `max(assigned P95, consumed peak)`, so it still
holds once consumed memory has grown into what the VMs are assigned (ESXi does not take back
memory a guest has touched unless the host is under pressure, so consumed keeps creeping up for
weeks). The **measured** figure, sized on consumed memory alone, is shown next to it as the best
case. Hosts that **already run an NVMe tier** are left out: they have made their DRAM saving.
A cluster whose conservative saving is zero — typically hosts that are heavily overcommitted, so
assigned ÷ (1 + ratio) is already all the DRAM they have — is *Little to gain*, not *Full saving*.

Hosts outside any cluster are sized one by one, each as its own group of one host.

### Existing hosts: does a tier add usable capacity?

Only where memory is the bottleneck and the CPU is not: consumed P95 at or above `ram_bound_pct`
of DRAM (70%) while **sustained CPU** stays at or below `cpu_idle_pct` (50%). Sustained CPU is the
P95 of the per-interval averages; the P95 of the per-interval peaks is dominated by the busiest
minutes and is shown next to it for context only. The extra memory is filled by more of the same
workload, so it brings CPU and hot set along. It is capped twice: at what the CPU can run up to 80%
sustained, and at what keeps the hot set at or below 50% of DRAM — capacity nobody can run VMs in,
or that would push hot pages onto NVMe, is capacity on paper only, and the report shows that figure
separately.

### Simulating the tier size

The **NVMe tier** switch sizes the tier as a percentage of DRAM, the way it is configured on the
host — **100% is the 1:1 default**, and 50%, 200% and 400% are there to compare. It changes the
sizing only. Whether a cluster is a candidate is active over consumed memory, which does not depend
on the ratio at all.

Note that `DRAM saved` stops improving past a point: once the hot-set limit (active P95 ÷ 50%)
becomes the binding constraint, a bigger tier adds capacity but no further DRAM saving.

### DRAM is bought in DIMMs

The sizing rounds up to a population you can actually order — 16, 32, 48, 64, 96, 128 and 256 GB
modules, up to 48 per host — and names one, e.g. `20 × 32 GB`. Rounding costs something: on the
mock fleet it turns 4.29 TB of theoretical saving into 3.92 TB of buildable saving, which is the
number worth quoting. Populating every channel is what gives the bandwidth, so the report prefers
more, smaller modules over fewer, larger ones at the same total.

### Memory full, CPU idle

Host CPU is collected alongside memory for one reason: a host whose memory is full while its CPUs
idle does not need another host, it needs more memory — which is exactly what a tier gives it.
A host that is short of both is not flagged: that one really does need another host.

`cpu.usage.average` is optional — a vCenter that does not publish it still produces the full
memory report, and the retrofit verdict says it cannot be judged.

### What about failover?

Whether *consumed* memory fits after a host failure is ordinary HA admission control, and vCenter
already answers it better than this report could — so that section is gone. What is specific to
tiering is different: after a failure the same hot working set lands on fewer hosts, so it has to
fit **less DRAM**. A cluster sized right at the 50% limit crosses it the moment a host dies, and
the failure mode is the NVMe tier serving hot pages while the cluster is already degraded. That
one check is kept, as a badge and a KPI.

The **Failure to survive** switch decides whether the *sizing* reserves capacity for it. It
defaults to **none** — size for the workload as it runs — because folding a reserve in by default
quietly turns every saving into zero. For a stretched cluster, pick *Stretched*: only half the
cluster is ever available, so everything should be sized against that half.

## 🧮 The arithmetic, on one page

The report carries the same diagram under *How these numbers are calculated*.

```text
ONE HOST, ONE COLLECTION INTERVAL

  configured  |################################################################|  512 GB
              memory assigned to the powered-on VMs - includes memory never touched

  consumed    |##########################################|                        336 GB
              machine memory the host really backs the VMs with

  active      |############|                                                      101 GB
              guest pages recently touched - the hot working set

              |<- active ->|<----------- cold (consumed - active) ---->|
                    30 %                          70 %

              active / consumed = 101 / 336 = 30 %  ->  candidate (at or below 40 %)


BUYING NEW HARDWARE                      the same workload, sized with a 1:1 tier

  DRAM 384 GB                            DRAM 256 GB   +   NVMe 256 GB
  +-----------------------------+        +--------------+--------------+
  |active|        cold          |        |active| cold  |     cold     |
  +-----------------------------+        +--------------+--------------+
  336 GB of memory, all in DRAM          hot set 101 GB <= 50 % of 256 GB DRAM: fits

    conservative (headline): every VM may grow into all of its assigned memory
    DRAM needed = max( active P95 / 50 % , max(assigned P95, consumed peak) / (1 + 1) )
                = max( 101 / 0.5 , max(512, 336) / 2 ) = max( 202 , 256 ) = 256 GB
    DRAM saved  = 384 - 256 = 128 GB

    measured (best case): consumed stays where it is today
    DRAM needed = max( 202 , 336 / 2 ) = 202 GB   ->   DRAM saved = 182 GB

    DRAM is bought in DIMMs, so both are rounded up to a population you can order:
    202 GB becomes 16 x 16 GB = 256 GB, and on this one host both savings are 128 GB.

    active P95 / assigned = 101 / 512 = 20 %  <=  50 % / (1 + 1) = 25 %
    -> the tier alone sets the DRAM: assigned / 2 still holds the hot set (full saving)

    Hosts that already run a tier are left out: their DRAM saving is already made.


EXTENDING HOSTS YOU ALREADY OWN          no new DRAM, add NVMe instead

    only where memory is the bottleneck and the CPU is not:
      consumed P95 >= 70 % of DRAM  and  sustained CPU (P95 of interval averages) <= 50 %

    capacity with a 1:1 tier = DRAM x (1 + 1) = 384 x 2 = 768 GB
    extra on paper           = 768 - 336 (consumed peak) = 432 GB
    the extra memory is filled by more of the same workload, so CPU and hot set grow with it:
    usable extra memory      = min( extra on paper,
                                    consumed x (80 % / CPU - 1),                    CPU up to 80 %
                                    (50 % x DRAM - active P95) x consumed / active ) hot set up to 50 %
                             = min( 432 , 336 x (80 / 40 - 1) , (192 - 101) x 336 / 101 )
                             = min( 432 , 336 , 303 ) = 303 GB


HOSTS THAT ALREADY HAVE A TIER           cold memory must not be counted twice

  DRAM 192 GB  +  NVMe 192 GB            consumed 336 GB, active 101 GB
  +--------------+--------------+
  |active| cold  |     cold     |          on NVMe     = consumed - DRAM        = 144 GB
  +--------------+--------------+          cold in DRAM = min(consumed, DRAM)
     101     91         144                             - active = 192 - 101    =  91 GB

    Only those 91 GB are still in DRAM and still movable. Reporting the full
    235 GB of cold memory would promise the same saving a second time.
```

**Hosts that already have a tier** are the case that is easy to get wrong: their consumed memory
legitimately exceeds their DRAM, and the part above DRAM is already on NVMe. Reporting all of
`consumed − active` as movable cold memory would count that saving twice, so the report caps it at
DRAM and shows what is already on NVMe in its own column.

## 🧩 Good to know

* **How data is collected:** ESXi keeps 20-second samples for about an hour. The collector reads every one of them, so nothing is missed, and no vCenter statistics level changes are needed.
* **Collection interval:** 60 minutes by default, 30 or 15 for a finer time resolution. It does **not** change which peaks are seen — each run already reduces every 20-second sample of its window to average, P95 and max. It does mean a failed run costs 15 minutes of history instead of an hour.
* **Where data goes:** monthly CSV files in `data/` (`host-`, `vm-` and `run-yyyy-MM.csv`). Old months can be compressed and are deleted after 13 months by default.
* **Stretched clusters:** after a site failure only half of the cluster is left, so the report checks against 50% of the cluster instead of "cluster minus one host". The report lets you switch between the models. This affects the failover section only — the tiering decision is made per host on active vs. consumed memory, which a failure does not change.
* **Manual runs:** `Invoke-MemTierCollector.ps1` and `memtier.py collect` rebuild the report after collecting. Use `-NoReport` / `--no-report` to skip that, or `New-MemTierReport.ps1` / `memtier.py report` to only rebuild it.
* **Exit codes:** `0` ok, `1` failed, `2` partial (some hosts or VMs returned no data).

## 🏷️ Versioning & releases

Releases use **calendar versioning** `YYYY.M.N`, e.g. `2026.12.0`: year, month and a
counter within the month. **Actions → Release → Run workflow** cuts the next version
from `main` as a draft, which is published (and from then on immutable) once all images and
assets are attached; the tests run against the
tag, then the multi-arch image is pushed to GHCR as `<version>`, `<year>.<month>` and
`latest`, with SBOM and build provenance (see [release.yml](.github/workflows/release.yml)).
Every release also carries the PowerShell and Python scripts with their templates
(no container needed), and images are built for `linux/amd64`, `linux/arm64` and
`linux/arm/v7`; pushes to `main` publish `:edge`. The Home Assistant app pins the exact
version, so publish the release here before bumping it there. Releases up to `26.11.01`
used `YY.MM.NN`. Changes are listed in the [changelog](CHANGELOG.md) and the GitHub release notes.

## 🔒 Security

- A **read-only** vCenter account is all it needs; nothing is changed in vCenter, and the
  password never appears in the log.
- **Home Assistant app:** only the ingress proxy is let in; the health endpoint stays open
  for the watchdog.
- **Standalone container:** the web interface asks for basic auth (`MEMTIER_UI_PASSWORD`);
  the compose file runs it as a normal user with a read-only root filesystem.
- See [SECURITY.md](SECURITY.md) to report a vulnerability.

## 🛠️ Development

Requires [uv](https://docs.astral.sh/uv/) (Python 3.15, standard library only) and Node.js
26 for the headless report render test.

```bash
uv run python -m unittest discover -s tests -v
uv run ruff check . && uv run ruff format --check .
uv run python examples/generate-mock-data.py examples/mock-data
uv run python python/memtier.py report --config examples/mock.ini --output /tmp/mock-report.html
```

## ❤️ Support the project

If VMware Memory Report is useful to you, you can support its development:

- [GitHub Sponsors](https://github.com/sponsors/steiner-dominik)
- [Ko-fi](https://ko-fi.com/dominik_steiner)
- [Buy Me a Coffee](https://buymeacoffee.com/dominik.st)

## 📄 License

[MIT](LICENSE)

## ⚖️ Disclaimer

**This project is not affiliated with, endorsed by, or supported by VMware or Broadcom.**
VMware, vSphere, vCenter and VCF are trademarks of Broadcom. This software is provided
"as is", without any warranty. Use at your own risk.

---

<sub>Community project by [Dominik Steiner](https://dominik.st/einer) · Not affiliated with VMware or Broadcom · VMware, vSphere, vCenter and VCF are trademarks of Broadcom.</sub>
