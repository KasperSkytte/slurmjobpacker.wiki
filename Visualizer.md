# Visualizer

sjp comes with a live 3D view of the cluster. It shows what sjp tries to do: fit jobs
into the nodes so that CPUs, memory and time run out together.

- **Every node is a box.** Its width is its CPUs, its height its memory, and its depth
  time: the front face is now, and further back is later, up to two weeks.
- **Every running job is a box inside its node,** as wide as its CPUs, as tall as its
  memory and as deep as the time it has left. The jobs on a node are stacked corner to
  corner, so the node is full when the stack reaches its far corner. The green box at
  the front shows what is still free, and its memory per CPU.
- **Waiting jobs** stand in a column beside the nodes, highest priority first, and move
  into their node when they start.
- **Colour** shows each job's memory per CPU, from blue (little) to orange (a lot).
  Each box is labelled with its job ID and memory per CPU; click it for the details.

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

With the Ansible role, set `sjp_viz_enabled: true` to run it as the `sjp-viz` service.

In the page: drag to turn, scroll to zoom, click a job. **R** turns the view slowly,
**L** hides the job labels and **H** hides the help panels.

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

`--size 1080x1920` makes a vertical video for phones; `--sim` sets how much simulated
time passes per frame, and `--orbit` how far the camera turns.
