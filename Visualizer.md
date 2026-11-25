# Visualizer

Live view of the cluster: `python3 -m sjp.viz`.

![3D view of a demo cluster: three slim and three fat nodes, and waiting jobs on the left](images/visualizer-3d.webp)

## 3D

Each node is a box of CPUs × memory × time; each running job a box inside it, as deep as
its time limit and filled up to its run time (white line). On the front, red is what the
jobs use (CPUs × memory), green what is free. The dashed diagonal is the node's memory per
CPU. Drag to turn, right-drag to move, click a job.

## 2D (`/2d`)

![2D view of the same cluster: CPU and memory bars per node](images/visualizer-2d.webp)

The same in CPUs and memory only, as a pair of bars per node: free on the left, used /
total on the right, the free memory per CPU in between.

Running jobs on a node are in the order they started, the oldest first. Waiting jobs are in
`squeue`'s order (priority, then job ID), the top 50 of them. Jobs
waiting for one node (sjp's pins, or `--nodelist`) are drawn at that node: in 2D in a column
right of its card, in 3D as tiles in front of it (the top 10 per node). A job's details (click
it) include its reservation and sjp's `AdminComment` marks ([[Logs and AdminComment]]).

A running job is drawn with the CPUs and memory it was allocated on each node
(`scontrol show jobs -d`), as no other job can use them. That can be more than it asked
for: Slurm allocates whole cores, so with `CR_CPU` or `CR_CPU_Memory` on nodes whose CPUs
are threads, two per core, a 1-CPU job is allocated 2. Its details then say *allocated as
whole cores* and what it asked for, and its CPU use is a share of what it was allocated.

## Job utilization

<img src="images/job-details.png" width="290" alt="A running job's details with its utilization graph">

A running job's details show its **Job utilization**: CPU and memory over time as
shares of what the job was given (dashed: 100%), then its CPU use on average and now, and
its memory in use and peak, each with a rough verdict:

| | |
|---|---|
| CPU | average under 25%: mostly idle; under 60%: partly utilized; else well utilized. Coloured from red (little of it utilized) through yellow to green (nearly all) |
| Memory | peak under 25%: far less than allocated; under 70%: less than allocated; up to 95%: fits well; above: near its limit. Coloured from red (25% or less) through yellow to green (90% or more) |
| GPU | where Slurm measures GPUs (below): a second graph, *GPU utilization*: how busy its GPUs are and their memory in use, as shares of the GPUs it was given. Below it, GPU use on average and now, with the same verdict as CPU, and GPU memory in use and peak. Slurm does not report how much memory a GPU has; sjp-viz works it out from the GPU type in the node's `Gres` (`gpu:a10:2`, as `AutoDetect` names it): a size in the name (`a100_80gb`), else the model, for most models made in one size. With no type (`Gres=gpu:2`), or a model it does not know, GPU memory is shown in GB on a scale of its own; set the size in `sjp.toml`, `[viz] gpu_memory = { a100 = 80 }` |

The top panel's CPU and memory bars show the same for all running jobs together: of what
is allocated, the part utilized is green and the part unused red; the row *Utilization*
gives the numbers. The panel always counts the whole cluster, whatever is shown or picked.
On a cluster with GPUs it has a GPUs row too: GPUs allocated and, where Slurm measures them,
how busy. Its first row names the cluster (`ClusterName`).

sjp-viz reads all running jobs with one `sstat` call every `--usage-interval` seconds (60;
0: off). It keeps every sample of a job while the job runs, in `--usage-file`
(`/var/lib/sjp-viz/usage.jsonl`, the service's `StateDirectory`), so the history outlives a
restart; once a day the jobs that ended are dropped from it. If that file can't be written,
the history is kept in memory only. It needs job accounting
(`JobAcctGatherType` other than `jobacct_gather/none`) and must be allowed to read other
users' jobs: run it as `SlurmUser` (as the service does), root or a Slurm operator. With
`ConstrainCores=yes`, a job's CPU use stays at or below 100% however many threads it runs.

GPU use is read with the same `sstat` call, where Slurm measures it: `gres/gpu` in
`AccountingStorageTRES` (which adds `gres/gpuutil` and `gres/gpumem`), and on the GPU nodes a
GPU plugin that reads them, such as `AutoDetect=nvml` in `gres.conf` (NVIDIA; `rsmi` for
AMD). Check with `sstat -a -j <gpu job> -o TRESUsageInTot`: it lists `gres/gpuutil=`. GPU use
is a reading at each sample, so short bursts between samples are missed.

## Other partitions and GPUs

Partitions sjp does not place jobs in (an interactive partition, GPU nodes, anything left
out by `[topology]`) are shown after sjp's own, with a dashed outline and marked *not
managed by slurmjobpacker*, with their running and waiting jobs. sjp still places nothing
there. Press **o** to hide them.

A node with GPUs has a **GPU lane** next to its CPUs and memory: in 2D a third bar under
the memory bar, one cell per GPU, joined to each job by the same bands; in 3D a flat strip
beside the node, one lane per GPU, where a job's GPUs run as deep as its time limit. GPUs
are counted from the node's `CfgTRES` (or `Gres`) and a job's `gres/gpu`; which GPU a job
holds is not known from `squeue`, so they are filled in job order. A GPU node is as busy
as the scarcer of its CPUs and its GPUs. A waiting job's GPUs are listed in its details.

## Nodes, reservations and filters

A node that takes no jobs is red, with what keeps jobs off it in the middle (`DOWN`,
`DRAIN`, `NOT_RESPONDING`, `MAINTENANCE`, `INVALID_REG`, `REBOOT_ISSUED`, `FAIL`, ...) and
the reason an admin gave. sjp places no jobs there.
Power saving, `RESERVED` and `REBOOT_REQUESTED` don't count.

Reservations are purple, listed per node with start, end and length. In 2D a reservation is
one outlined block on the CPU bar: its own jobs, then its unused cores striped (for a whole
node, its free memory too); click it for its details. In 3D only a whole-node reservation
colours the node, since memory cannot be reserved on its own.

**Show** (top panel) picks one user (any with a job running or waiting) or one account (any
in the Slurm database): the others' running jobs fade, and only theirs wait in the queue
and at the nodes. It goes into the URL (`?user=`, `?account=`), so a link shows the same.

## Options

The options panel (click "options", or press **?**) has a switch for each setting; the
key beside it does the same. Settings are remembered in the browser; the URL parameter
starts with one set.

| key | | URL |
|---|---|---|
| **b** | nodes by how busy they are: blue when idle, yellow at half, red when every CPU is allocated. In 2D the used / total figures are always coloured so | `?busy=1` |
| **c** | job colours by memory per CPU, instead of fit to the node | `?color=mpc` |
| **e** | job colours by CPU efficiency: red when a job's CPUs are idle, green when busy (on average); grey until measured, and while waiting | `?color=cpu` |
| **p** | show job node pins at each node (on): jobs waiting for one node beside it, instead of in the queue | `?pinned=queue` |
| **a** | all waiting jobs, instead of the top 50 in the queue and 10 per node | `?waiting=all` |
| **q** | queue on the right of the nodes, jobs moving left into them (2D, wide screens) | `?queue=right` |
| **o** | partitions not managed by slurmjobpacker (on) | `?others=0` |
| **l** | job labels (on) | `?labels=0` |
| **r** | rotate (3D) | |
| **h** | hide the panels | |

## Running it

```sh
cd /opt/slurmjobpacker && python3 -m sjp.viz -c /etc/sjp/sjp.toml
```

Serves `http://127.0.0.1:8650`, reads Slurm every 5 s (`--interval`) and jobs' usage every
60 s (`--usage-interval`), read-only. Shows every node, those sjp places jobs on
(`[topology]`) first. Localhost only by default, since the page shows
users and job names:

```sh
ssh -L 8650:localhost:8650 <controller>      # then open http://localhost:8650
```

As a service:

```sh
sudo python3 -m sjp.install           # with sjpd; --viz-bind, --viz-port to change 127.0.0.1:8650
```

Ansible: on by default (`sjp_viz_enabled: false` leaves it out; `sjp_viz_usage_interval: 60`).

### Without the packer

sjp-viz needs nothing of slurmjobpacker but the checkout: not `sjpd`, `job_submit.lua` or
`sjp.toml` (without one it uses the defaults). It needs the Slurm commands (`scontrol`,
`squeue`, `sstat`) on the host it runs on, and, for jobs' utilization, to read every user's
jobs: run it as `SlurmUser`, root or a Slurm operator. Start it with `--no-packer`: every
partition is then shown alike, none set apart as not managed by slurmjobpacker, the **o**
option goes, and it skips reading jobs' `AdminComment` (where only sjp's marks are).

```sh
git clone https://github.com/KasperSkytte/slurmjobpacker /opt/slurmjobpacker
cd /opt/slurmjobpacker && python3 -m sjp.viz --no-packer
```

As a service: `sudo python3 -m sjp.install --no-packer` (it also stops and removes an
`sjpd` from before). Ansible: `sjp_packer_enabled: false` installs only
the checkout, `sjp.toml` and sjp-viz, and stops an `sjpd` from before.

## Demo and videos

`python3 -m sjp.viz --demo`: simulated cluster (3 slim + 3 fat nodes, `--slim`/`--fat`;
`--interactive 1` and `--gpu 1` add an interactive node and a node with 4 GPUs, which sjp
does not manage and whose jobs fill them first come, first served),
900× speed (`--speed`), jobs placed as sjp would, half of those waiting pinned to the node
expected to have room first (`--pinned`), with made-up job utilization. No Slurm needed.

`tools/record_demo.py` records it frame by frame:

```sh
python3 -m venv ~/sjp-rec && ~/sjp-rec/bin/pip install playwright imageio-ffmpeg
~/sjp-rec/bin/python -m playwright install chromium
python3 -m sjp.viz --demo --port 8651 &
~/sjp-rec/bin/python tools/record_demo.py demo.mp4 --seconds 10
~/sjp-rec/bin/python tools/record_demo.py phone.mp4 --size 1080x1920 --ui 2 \
    --slim 1 --fat 1 --load 2.2 --orbit -0.2          # vertical, for phones
```

`--view 2d` records the 2D view. `?ui=2` enlarges the panels in the browser.
