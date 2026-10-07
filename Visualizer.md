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

Waiting jobs: the top 50, in `squeue`'s order (priority, then job ID). Jobs waiting for one
node (sjp's pins, or `--nodelist`) are drawn at that node instead: in 2D in a column right
of its card, in 3D as tiles in front of it. **P** puts them back in the queue
(`?pinned=queue` to start so); the choice is remembered in the browser. A job's details (click it) include
its reservation and sjp's `AdminComment` marks ([[Logs and AdminComment]]).

A node that takes no jobs is red, with its state (`DOWN`, `DRAIN`, `NOT_RESPONDING`,
`MAINTENANCE`, `INVALID_REG`, `REBOOT_ISSUED`, `FAIL`, ...). sjp places no jobs there.
Power saving, `RESERVED` and `REBOOT_REQUESTED` don't count.

Reservations are purple, listed per node with start, end and length. In 2D a reservation is
one outlined block on the CPU bar: its own jobs, then its unused cores striped (for a whole
node, its free memory too); click it for its details. In 3D only a whole-node reservation
colours the node, since memory cannot be reserved on its own.

Jobs are coloured by how their memory per CPU fits their node; **C** (or a click on the
legend) switches to memory per CPU (`?color=mpc` to start so).

## Running it

```sh
cd /opt/slurmjobpacker && python3 -m sjp.viz -c /etc/sjp/sjp.toml
```

Serves `http://127.0.0.1:8650`, reads Slurm every 5 s (`--interval`), read-only. Shows the
nodes sjp places jobs on (`[topology]`). Localhost only by default, since the page shows
users and job names:

```sh
ssh -L 8650:localhost:8650 <controller>      # then open http://localhost:8650
```

As a service:

```sh
sudo cp systemd/sjp-viz.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now sjp-viz
```

Ansible: `sjp_viz_enabled: true`.

## Demo and videos

`python3 -m sjp.viz --demo`: simulated cluster (3 slim + 3 fat nodes, `--slim`/`--fat`),
900× speed (`--speed`), jobs placed as sjp would, half of those waiting pinned to the node
expected to have room first (`--pinned`). No Slurm needed.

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
