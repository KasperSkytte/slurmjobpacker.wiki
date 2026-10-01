# Logs and AdminComment

## On the job: AdminComment

Every job sjp places gets a short note in its `AdminComment`, so you can see what sjp
did with `scontrol show job <id>`, without digging through logs:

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
| `qos=` | `normal>flex`: the job was moved from its own QOS to the flex QOS (it stays after the job moves back) |

sjp only writes to an empty `AdminComment`, so it never overwrites something you put
there. `sjpd` relies on these notes too: it only ever releases its own pins, only widens
jobs that sjp placed, and moves flex jobs back to the QOS written there.

## In the slurmctld log

Every call to `sjp.place()` leaves one line in the `slurmctld` log:

```
sjp: uid=101632 name='wrap' -> zen3 (v20 b0,1,1 pin=bio-node01)
sjp: uid=101632 name='big' -> not placed (no room)
```

The first job went to partition `zen3` and was pinned to `bio-node01`; the second
wasn't placed, because no node had room for it. `v20` is the version of the placement
table, and `b0,1,1` is the group the job fell into (memory per CPU, CPUs and time limit,
see [[Decision making]]). If you see `refit`, sjp dropped partitions that were too small
for this particular job.

If you'd like more detail, set `sjp.config.verbose = true`. The line then also shows the
job's size, the partitions the table suggested, and either the chosen node's free space
before and after, or why the job wasn't pinned:

```
sjp: uid=1000 name='wrap' -> fat1,slim1 (v1 b2,2,1): job 4 CPUs x 8192 MB (2048 MB/CPU), 120 min; table fat1,slim1; no pin: several tasks without -N 1
```

## sjpd's own logs

`sjpd` keeps its own records:

- `/var/log/sjp/sjp.log` (`text_log`) is meant for people to read: each new job with where Slurm put it
  and where sjp would have, each change sjp made or would have made with its command
  and reason, and errors.
- `/var/log/sjp/decisions.jsonl` (`log_file`) has the same, as JSON lines, one event per
  line: `start`, `stop`, `preflight`, `placement`, `action`, `policy`, `limits`, `error`.
- `/run/sjp/status.json` shows what `sjpd` sees right now: idle share, pending and capped jobs,
  and the QOS pulse state.

To read the JSON log as text, or get a summary of a longer period:

```sh
python3 -m sjp.report /var/log/sjp/decisions.jsonl --summary
python3 -m sjp.report /var/log/sjp/decisions.jsonl --only different,excluded
```

Each change `sjpd` makes, or would make, appears as an action: `write_policy_table`,
`release_pin`, `widen_partitions`, `set_qos_cpu_limits`, `flex_job` or `unflex_job`.
Each one says whether it actually ran and, if not, why not (for example `mode=observe`,
or the disable file).
