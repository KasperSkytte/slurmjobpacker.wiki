# Troubleshooting

A good first step is always to look at the job itself. Its line in the `slurmctld` log
(`grep "sjp:" /var/log/slurm/slurmctld.log`) and its `AdminComment`
(`scontrol show job <id>`) usually tell you what sjp did. For more detail, set
`sjp.config.verbose = true` in your `job_submit.lua`.

## "sjp didn't place my job"

The log line gives the reason:

- **`no table`**: sjp has no placement table to work from. Is `sjpd` running? Is it in
  `observe` mode? (It doesn't write a table then.) Does `/etc/sjp/disable` exist? Does
  `sjp.config.table_path` match `[general] state_dir`?
- **`stale`**: `sjpd` has stopped updating, for example because `slurmctld` is very slow
  to answer. Check `systemctl status sjpd` and `/var/log/sjp/sjp.log`. You'll also see
  this on a backup controller, which has no `sjpd` of its own.
- **`no room`**: no node that could run the job has enough CPUs and memory free right
  now. That's normal on a full cluster, and your own fallback takes over.
- **`error`**: something went wrong in the Lua code. The error is in the `slurmctld`
  log, just above the sjp line. Please report it!
- Any other reason means the job is one sjp deliberately leaves alone; see
  [[Using sjp in job_submit.lua|Using sjp in job submit.lua]].

## "I upgraded sjp, but nothing changed"

`slurmctld` loads `sjp.lua` only once. Run `scontrol reconfigure`.

## "Jobs aren't pinned to nodes"

With verbose logging, each line says why, for example `several tasks without -N 1`, `no
memory request`, `only one node has room, so Slurm picks it anyway`, `the nodes with
room are about equally good`, or `pinning is off` (which means `sjpd` isn't in `enforce`
mode, or `[pin] enabled = false`).

## "Pins keep being released"

A pinned job that hasn't started after a minute has its pin removed, so that it's not
stuck waiting for one particular node. That mostly happens when jobs with higher
priority grab the node first. The sjp log shows each release, with the job's pending
reason at the time.

## "Jobs held by a QOS cap aren't being helped"

Go through these in order:

1. What are the jobs actually waiting for?
   `squeue -h -t PD -o "%r" | sort | uniq -c`. Only `QOSMaxCpuPerUserLimit` and
   `MaxCpuPerAccount` count.
2. Is `sjpd` in `enforce` mode, with `[limits] mode` set, and no disable file?
3. Is the cluster idle enough? `idle_fraction` in `/run/sjp/status.json` has to reach
   `min_idle_share` (0.25).
4. Would the jobs fit on a single node's free space right now?
5. Have you waited long enough? `global` mode waits about 75 seconds before lifting the
   caps, and 5 minutes between two pulses.
6. In `flex` mode, the sjp log names any users who aren't allowed to use the flex QOS.

## "sjpd can't write its log"

As an ordinary user you can't write to `/var/log/sjp`. Point `--state-dir` (or
`--log-file` and `--text-log`) at a directory of your own.
