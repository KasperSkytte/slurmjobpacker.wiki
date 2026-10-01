# slurmjobpacker

slurmjobpacker (sjp) places batch jobs on Slurm clusters whose nodes are shared by many
jobs at once. It matches the memory per CPU each job asks for to the free CPUs and
memory on the nodes, so that nodes run out of CPUs and memory together instead of
leaving one of them idle.

It has two parts:

- **`sjpd`**, a daemon on one controller. It reads the cluster every second and keeps a
  small placement table in `/run/sjp`.
- **`sjp.lua`**, a Lua module your `job_submit.lua` calls. `sjp.place()` sets a batch
  job's partitions, and its node if it can start at once, or returns `false` and a
  reason so your own rules decide.

Slurm still schedules: priorities, fair-share, backfill and limits work as before.

The [README](https://github.com/KasperSkytte/slurmjobpacker#readme) covers installation
and the basics. This wiki has the details:

- [[How sjp decides]]: the placement table, node pins, time-aware pins, long waits
- [[Using sjp in job_submit|Using sjp in job submit]]: `sjp.place()`, its return values, and settings
- [[Configuration reference]]: every setting in `sjp.toml`
- [[QOS limits and flex]]: helping jobs held by per-user or per-account CPU caps
- [[Logs and AdminComment]]: what sjp records, and where
- [[Dry run and going live]]: from `observe` to `enforce`, and backing out
- [[Troubleshooting]]: why a job was not placed, pinned or moved
- [[Upgrading]]
