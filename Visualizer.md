# Visualizer

Live view of the cluster: `python3 -m sjp.viz`.

![3D view of a demo cluster: three slim and three fat nodes, and waiting jobs on the left](images/visualizer-3d.png)

## 3D

- Node = box: CPUs × memory × time (front is now, back is two weeks ahead). One row per
  partition. Idle nodes are tinted green.
- Job = box inside its node: CPUs × memory × time left. Jobs are stacked corner to corner,
  so a node is full when the stack reaches its far corner.
- Dashed diagonal: the node's own memory per CPU. A stack above it runs out of memory
  first, below it of CPUs.
- Green box: free space and its memory per CPU.
- Colour and label: memory per CPU (GB/C). Click a job for details.
- Waiting jobs stand beside the nodes and move in when they start.

Controls: drag to turn, right-drag or Ctrl+drag to move, scroll to zoom. **R** rotate,
**L** labels, **H** hide panels.

## 2D (`/2d`)

![2D view of the same cluster: CPU and memory bars per node](images/visualizer-2d.png)

Per node: a CPU bar and a memory bar. Each job takes its share of both, joined by a band;
a slanted band means its memory per CPU differs from the node's. Stranded capacity is
named (e.g. "CPUs full · 60 GB memory left over"). Needs no internet access (3D loads
three.js from a CDN).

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
900× speed (`--speed`), jobs placed as sjp would. No Slurm needed.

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
