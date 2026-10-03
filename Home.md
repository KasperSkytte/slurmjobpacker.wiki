# slurmjobpacker

Welcome! slurmjobpacker (sjp for short) helps Slurm clusters where many jobs share the
same nodes. Every job asks for some number of CPUs and some amount of memory, and every
node has a certain amount of each. If a node fills up with jobs that need lots of memory
per CPU, its memory runs out while CPUs sit idle, and the other way around. sjp tries to
avoid that by sending each job to where its mix of CPUs and memory fits best.

It does this in two parts:

- **`sjpd`** is a small daemon that runs on one of your controllers. Every second it
  looks at how much CPU and memory is free on each node, and keeps a placement table up
  to date in `/run/sjp`.
- **`sjp.lua`** is a Lua module that your own `job_submit.lua` calls when a job is
  submitted. Its `sjp.place()` function picks the job's partitions, and its node too if
  the job can start right away. If it can't place the job, it tells you why and leaves
  the job alone, so your own rules can take over.

Slurm stays in charge of scheduling. Priorities, fair-share, backfill and limits all work
just like before; sjp only decides where a job should go.

The [README](https://github.com/KasperSkytte/slurmjobpacker#readme) gets you installed.
This wiki goes into more depth:

- [[Decision making]]: how sjp chooses partitions and nodes
- [[Using sjp in job_submit.lua|Using sjp in job submit.lua]]: calling `sjp.place()` from your script
- [[Configuration reference]]: every setting in `sjp.toml`
- [[QOS limits and flex]]: helping jobs that wait only because of a CPU cap
- [[Logs and AdminComment]]: finding out what sjp did, and why
- [[Dry run and going live]]: trying it safely, switching it on, and backing out
- [[Troubleshooting]]: when things don't go as expected
- [[Visualizer]]: the cluster in 3D, live
- [[Limitations]]: what sjp doesn't do
- [[Upgrading]]
