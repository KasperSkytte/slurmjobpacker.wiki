# Configuration reference

`sjpd` reads its settings from `/etc/sjp/sjp.toml`, or from the file you give with `-c`
or `$SJP_CONFIG`. You only need to write down what you want to change; everything else
takes the default listed here. Remember to restart `sjpd` after editing it. To see every
setting with its default:

```sh
python3 -m sjp.daemon --print-config
```

You won't find partitions, nodes or QOS caps here: sjp reads those straight from Slurm,
including each partition's `PriorityTier`. Most sites only ever touch `[general] mode`
and perhaps `[limits] mode`.

## [general]

| setting | default | |
|---|---|---|
| `mode` | `"observe"` | `observe`: read and log only. `advise`: also write the placement table, so the plugin chooses partitions. `enforce`: also pin nodes, release pins, widen long waits and change QOS limits. |
| `state_dir` | `"/run/sjp"` | where the placement table (`policy.lua`) and `status.json` go |
| `log_file` | `"/var/log/sjp/decisions.jsonl"` | every decision, as JSON lines |
| `text_log` | `"/var/log/sjp/sjp.log"` | the same, readable; `""` turns it off |
| `disable_file` | `"/etc/sjp/disable"` | while it exists, `sjp.place()` returns `false` |

## [cadence]

| setting | default | |
|---|---|---|
| `score_interval` | `1.0` | seconds between table updates |
| `node_poll_interval` | `1.0` | seconds between reads of the nodes |
| `queue_poll_interval` | `8.0` | seconds between reads of the queue |
| `act_interval` | `15.0` | seconds between checks of the QOS limits |
| `policy_max_age` | `300.0` | the plugin ignores a table older than this |

## [topology]

| setting | default | |
|---|---|---|
| `batch_partitions` | `[]` | empty: every partition; else only these |
| `exclude_partitions` | `[]` | never assign these |
| `exclude_interactive` | `true` | leave out partitions named `interactive` |
| `exclude_gpu_nodes` | `true` | leave out nodes with GPUs, and partitions left empty by that |

## [policy]

| setting | default | |
|---|---|---|
| `demand` | six `[MB per CPU, weight]` pairs | the memory per CPU jobs typically ask for; fit yours with `python3 -m sjp.fit --since <date>` |
| `demand_median` | `4267` | MB per CPU; only for the "stranded CPUs" figure in the log |
| `tolerance` | `0.25` | partitions within this many CPUs of placeable capacity per job CPU of the best are also allowed |
| `buckets.mem_per_cpu` | `[1024, 2048, 4096, 6144, 8192, 12288, 24576]` | MB per CPU bucket edges |
| `buckets.cpus` | `[1, 4, 8, 16, 32, 64, 128]` | CPU bucket edges |
| `buckets.walltime_h` | `[1, 6, 24, 72]` | time limit bucket edges, in hours |

[[Decision making]] explains what these mean in practice.

## [pin]

| setting | default | |
|---|---|---|
| `enabled` | `true` | pin the node of jobs that can start at once (`enforce` only) |
| `min_gain` | `1.0` | nodes within this many CPUs of placeable capacity count as equally good |
| `min_ratio_gain` | `0.1` | pin only if the winner beats the worst node by `min_gain`, or by this much in memory per CPU (\|log ratio\|, 0.1 ≈ 10%) |
| `release_after` | `60.0` | seconds a pinned job may stay pending before its pin is removed |
| `max_age` | `10.0` | the plugin places and pins only from node data this fresh, in seconds |
| `time_aware` | `false` | also weigh time limits when choosing the node |

## [starvation]

| setting | default | |
|---|---|---|
| `enabled` | `true` | widen jobs sjp placed that wait too long (`enforce` only) |
| `budget_hours` | `{fat = 1.0, slim = 4.0}` | how long a job may wait for *Resources* or *Priority* |
| `fat_ratio_threshold` | `6000` | MB per CPU from which a job counts as fat |

## [limits]

| setting | default | |
|---|---|---|
| `mode` | `"off"` | `off`, `global` or `flex`; see [[QOS limits and flex]] |
| `state_file` | `"/var/lib/sjp/limits.json"` | `global`: the base caps while a pulse is on, so a crash mid-pulse is undone |
| `ceiling` | `2.0` | `global`: the raised caps, as a multiple of base |
| `min_idle_share` | `0.25` | act only while at least this share of the placeable capacity is idle (called `raise_above` in v1.8 and older, which still works) |
| `lower_below` | `0.10` | `global`: end a pulse early below this |
| `hysteresis` | `5` | `global`: checks in a row that must call for a pulse |
| `pulse_seconds` | `60.0` | `global`: how long the caps stay raised |
| `cooldown_seconds` | `300.0` | `global`: time at base between pulses; `flex`: before a job is moved again |
| `flex_qos_name` | `"flex"` | `flex`: the QOS jobs are moved to |
| `flex_revert_after` | `60.0` | `flex`: seconds a moved job may stay pending before it goes back |

## Command line

```
python3 -m sjp.daemon [-c FILE] [--mode MODE] [--dry-run] [--state-dir DIR]
                      [--log-file FILE] [--text-log FILE] [--once] [--print-config]
```

`--dry-run` forces `observe` mode, whatever the config says. `--state-dir` also puts the
logs in that directory, unless you give `--log-file` or `--text-log` as well. `--once`
does a single pass, prints it and exits, which is handy for testing.
