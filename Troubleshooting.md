# Troubleshooting

Start with the job's line in the `slurmctld` log (`grep "sjp:" slurmctld.log`) and its
`AdminComment` (`scontrol show job <id>`). Turn on `sjp.config.verbose` for details.

## sjp.place() returns false

- **`no table`:** `sjpd` is not running; or it runs in `observe` (it writes no table
  then); or `/etc/sjp/disable` exists; or `sjp.config.table_path` does not match
  `[general] state_dir`.
- **`stale`:** `sjpd` is not updating, e.g. it hangs on a slow `slurmctld`. Check
  `systemctl status sjpd` and `/var/log/sjp/sjp.log`. Also on a backup controller, which
  has no `sjpd`.
- **`no room`:** no node that could hold the job has its CPUs and memory free now.
  Expected on a full cluster; your fallback places the job.
- **`error`:** the Lua error is in the `slurmctld` log, just before the sjp line.
- Other reasons are jobs sjp does not handle; see
  [[Using sjp in job_submit|Using sjp in job submit]].

## A change to sjp.lua has no effect

`slurmctld` loads `sjp.lua` once. Run `scontrol reconfigure`.

## Jobs are not pinned

The verbose log line says why, e.g. `no pin: several tasks without -N 1`, `no memory
request`, `only one node has room, so Slurm picks it anyway`, `the nodes with room are
about equally good`, or `pinning is off` (not `enforce`, or `[pin] enabled = false`).

## Pins are often released

A pinned job that has not started within 60 s has its pin removed. That happens when
jobs with higher priority start first on that node. The log shows each release with the
job's pending reason.

## Jobs held by QOS caps are not helped

Check, in order:

1. `squeue -h -t PD -o "%r" | sort | uniq -c`: only `QOSMaxCpuPerUserLimit` and
   `MaxCpuPerAccount` count.
2. `mode = "enforce"` and `[limits] mode` set in `sjp.toml`; no disable file.
3. `/run/sjp/status.json`: `idle_fraction` must reach `raise_above` (0.25).
4. The jobs must fit on one node's free space now.
5. `global` waits about 75 s before a pulse, and 5 minutes between pulses. Give it time.
6. `flex`: the log names users who may not use the flex QOS.

## The text log is not written

As an ordinary user, `/var/log/sjp` is not writable. Give `--state-dir` (or
`--log-file`/`--text-log`) a directory you can write to.
