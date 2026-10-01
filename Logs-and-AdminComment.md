# Logs and AdminComment

## On the job: AdminComment

`sjp.place()` notes what it did in the job's `AdminComment`, so
`scontrol show job <id>` shows it:

```
AdminComment=sjp:placed=zen3,zen5;job=4c,16G,4.0G/c;v=20
AdminComment=sjp:pin=bio-node01;from=zen3,zen5;job=4c,16G,4.0G/c;free=60c,293G,4.9G/c;v=20
```

| field | meaning |
|---|---|
| `placed=` | the partitions sjp set |
| `pin=`, `from=` | the node it pinned, and the partitions it chose before narrowing to that node |
| `job=` | the job's CPUs, memory and memory per CPU, in GB (512 MB if it asked for none) |
| `free=` | for a pin: the node's free CPUs, memory and memory per CPU at that moment |
| `v=` | the version of the placement table |
| `time=`, `busy=` | with `[pin] time_aware`: the job's time limit, and how long the node's jobs still ran |
| `released=` | replaces `pin=` once `sjpd` removed a pin that did not start |
| `flex=` | the job's own QOS, when it was moved to the flex QOS |

sjp only writes an empty `AdminComment`; it never overwrites one. `sjpd` uses these
marks: it releases only its own pins, widens only jobs it placed, and moves flex jobs
back to the QOS recorded there.

## In the slurmctld log

Every call to `sjp.place()` logs one line:

```
sjp: uid=101632 name='wrap' -> zen3 (v20 b0,1,1 pin=bio-node01)
sjp: uid=101632 name='big' -> not placed (no room)
```

`v20` is the table version; `b0,1,1` the job's bucket (memory per CPU, CPUs, time limit,
see [[How sjp decides]]); `refit` after it means partitions too small for the job were
dropped. With `sjp.config.verbose = true`, the line also has the job's shape, the
partitions from the table, the node's free space before and after, or why it was not
pinned:

```
sjp: uid=1000 name='wrap' -> fat1,slim1 (v1 b2,2,1): job 4 CPUs x 8192 MB (2048 MB/CPU), 120 min; table fat1,slim1; no pin: several tasks without -N 1
```

## sjpd's own logs

- `/var/log/sjp/sjp.log` (`text_log`), for people: each new job with where Slurm put it
  and where sjp would have, each change sjp made or would have made with its command
  and reason, and errors.
- `/var/log/sjp/decisions.jsonl` (`log_file`): the same as JSON lines, one event per
  line: `start`, `stop`, `preflight`, `placement`, `action`, `policy`, `limits`, `error`.
- `/run/sjp/status.json`: what `sjpd` sees now: idle share, pending and capped jobs,
  and the QOS pulse state.

To read the JSON log as text, or summarise it:

```sh
python3 -m sjp.report /var/log/sjp/decisions.jsonl --summary
python3 -m sjp.report /var/log/sjp/decisions.jsonl --only different,excluded
```

Actions in the log: `write_policy_table`, `release_pin`, `widen_partitions`,
`set_qos_cpu_limits`, `flex_job`, `unflex_job`. Each says whether it ran or, if not,
why (`mode=observe`, the disable file, ...).
