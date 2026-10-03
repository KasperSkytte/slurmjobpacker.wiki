# Visualizer

sjp comes with a live 3D view of the cluster. It shows what sjp tries to do: fit jobs
into the nodes so that CPUs, memory and time run out together.

![The 3D view of a demo cluster: three slim and three fat nodes, the jobs in them, and the waiting jobs on the left](images/visualizer-3d.png)

- **Every node is a box.** Its width is its CPUs, its height its memory, and its depth
  time: the front face is now, and further back is later, up to two weeks. The axes
  are marked in CPUs, GB and hours or days. Nodes stand in rows, one row per partition,
  named at the end of the row. A node running nothing is tinted green and says "idle".
- **Every running job is a box inside its node,** as wide as its CPUs, as tall as its
  memory and as deep as the time it has left. The jobs on a node are stacked corner to
  corner, so the node is full when the stack reaches its far corner. A dashed diagonal
  on the front of each node marks its own memory per CPU: a stack that follows it uses
  CPUs and memory at the rate the node has them, and one that runs above or below it
  will run out of memory or CPUs first. The green box at
  the front shows what is still free, and its memory per CPU.
- **Waiting jobs** stand in a column beside the nodes, highest priority first, and move
  into their node when they start.
- **Colour** shows each job's memory per CPU, from blue (little) to orange (a lot).
  Each box is labelled with its job ID and its memory per CPU in GB (GB/C); click it
  for the details.

## The 2D view

![The 2D view of the same demo cluster: a pair of bars per node, CPUs above and memory below](images/visualizer-2d.png)

At `/2d` (or the "2D view" link) the same cluster is drawn flat, with CPUs and memory
only. Every node is a pair of bars, CPUs above and memory below, each as long as that
node has. Every job takes its share of both, and a band joins the two:

- a straight band: the job's memory per CPU matches the node's;
- a band that widens downwards: the job needs more memory per CPU than the node has;
- a band that narrows: it needs less.

What is left is shown in green at the end of each bar. When one bar is full and the
other is not, the rest is stranded, and the node says so (for example "CPUs full · 60 GB
memory left over"). Waiting jobs are chips above or beside the nodes, as wide as their
CPUs; when one starts, it flies into its node and splits into its two segments. The 2D
view needs no three.js, so it also works without internet access.

## Running it

On the controller where sjp is installed:

```sh
cd /opt/slurmjobpacker
python3 -m sjp.viz -c /etc/sjp/sjp.toml
```

It serves the page on `http://127.0.0.1:8650` and reads the cluster every 5 seconds
(`--interval`). It only runs read-only commands (`scontrol show`, `squeue`), like a dry
run of `sjpd`, and it shows the same nodes sjp places jobs on (see `[topology]`).

By default it answers only on the machine itself, because the page shows users and job
names. To see it from your own computer, open an SSH tunnel and browse to
`http://localhost:8650`:

```sh
ssh -L 8650:localhost:8650 <controller>
```

Use `--bind 0.0.0.0` only if your network is trusted. The page loads three.js from a
CDN, so the browser (not the controller) needs internet access.

To keep it running, install it as a service next to `sjpd`:

```sh
sudo cp systemd/sjp-viz.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now sjp-viz
```

With the Ansible role, set `sjp_viz_enabled: true` instead.

In the page: drag to turn, right-drag (or Ctrl+drag) to move the view, scroll to zoom,
and click a job. **R** turns the view slowly, **L** hides the job labels and **H** hides
all panels, in both views.

## Demo mode

```sh
python3 -m sjp.viz --demo
```

shows a simulated cluster of three slim and three fat nodes instead, sped up 900 times
(`--speed`). Jobs arrive with typical shapes (`--load` sets how many) and are placed the
way sjp places them: partitions from the placement table, then the node where the job
fits best. It needs no Slurm at all.

## Recording a video

`tools/record_demo.py` records the demo as a video, frame by frame, so it's smooth
however slowly the browser renders:

```sh
python3 -m venv ~/sjp-rec && ~/sjp-rec/bin/pip install playwright imageio-ffmpeg
~/sjp-rec/bin/python -m playwright install chromium
python3 -m sjp.viz --demo --port 8651 &
~/sjp-rec/bin/python tools/record_demo.py demo.mp4 --seconds 10
```

`--view 2d` records the 2D view instead (much faster). For phones, try a vertical video
with two nodes and bigger text:

```sh
~/sjp-rec/bin/python tools/record_demo.py demo-phone.mp4 --size 1080x1920 --ui 2 \
    --slim 1 --fat 1 --load 2.2 --orbit -0.2
```

`--sim` sets how much simulated time passes per frame, `--orbit` how far the camera turns
(3D only), and `--slim`/`--fat` the number of nodes in the demo cluster. In the browser,
`?ui=2` makes the text panels bigger.
